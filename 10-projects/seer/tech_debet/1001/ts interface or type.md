# 技术债：统一 TypeScript 中 interface 与 type 的使用规范

## 背景

项目中存在 `interface` 和 `type` 混用的问题。

TypeScript 中二者都可以描述对象结构，但语义和适用场景不同。如果没有统一规范，长期维护中容易出现：

- 同类代码使用不同方式定义类型
    
- 类型抽象层次不清晰
    
- DI 参数、领域接口、DTO 等概念混淆
    

因此制定以下使用规则。

---

# 一、核心区别

## 1. interface 表达对象契约

`interface` 主要用于描述对象必须具备的能力。

示例：

```ts
interface TelegramService {
  sendMessage(chatId: string, message: string): Promise<void>;
}
```

含义：

> 任何 TelegramService 的实现，都必须提供 sendMessage 方法。

适用于：

- 领域服务接口
    
- Repository 接口
    
- 可替换实现的抽象
    
- class implements 场景
    

例如：

```ts
class TelegramServiceImpl implements TelegramService {
}
```

---

## 2. type 表达类型组合

`type` 更适合描述类型别名、组合类型和数据结构。

示例：

```ts
type TelegramServiceDeps = {
  telegramRepository: TelegramRepository;
  telegramClient: TelegramClient;
};
```

含义：

> 构造这个对象时，需要提供这些字段。

适用于：

- 构造函数依赖参数
    
- 函数参数
    
- DTO
    
- 配置对象
    
- 联合类型
    

---

# 二、主要能力区别

## 1. 扩展方式不同

interface 支持 extends：

```ts
interface Animal {
  name: string;
}

interface Dog extends Animal {
  bark(): void;
}
```

type 使用交叉类型：

```ts
type Animal = {
  name: string;
};

type Dog = Animal & {
  bark(): void;
};
```

---

## 2. interface 支持声明合并

interface：

```ts
interface User {
  name: string;
}

interface User {
  age: number;
}
```

最终：

```ts
{
  name: string;
  age: number;
}
```

type 不支持：

```ts
type User = {
  name: string;
};

// 再次声明会报错
```

因此公开扩展的库类型通常更倾向 interface。

---

## 3. type 支持更多类型表达

type 可以表示：

### Union

```ts
type Result =
  | SuccessResult
  | ErrorResult;
```

### Primitive

```ts
type UserId = string;
```

### Tuple

```ts
type Point = [number, number];
```

interface 无法表达这些。

---

# 三、项目使用规范

## 使用 interface

以下情况使用 interface：

### 1. 业务抽象

```ts
interface UserRepository {
  find(id: string): Promise<User>;
}
```

---

### 2. 可替换实现

例如：

```ts
interface EmailSender {
  send(email: Email): Promise<void>;
}
```

实现：

```ts
class SmtpEmailSender implements EmailSender {
}

class MockEmailSender implements EmailSender {
}
```

---

## 使用 type

以下情况使用 type：

### 1. DI 参数

推荐：

```ts
type UserServiceDeps = {
  userRepository: UserRepository;
  emailSender: EmailSender;
};
```

---

### 2. DTO

例如：

```ts
type CreateUserRequest = {
  name: string;
  email: string;
};
```

---

### 3. 联合类型

例如：

```ts
type Status =
  | "pending"
  | "success"
  | "failed";
```

---

# 四、Awilix 项目推荐模式

推荐：

```ts
interface TelegramAccountRepository {
  findById(id: string): Promise<Account>;
}


interface TelegramServiceClient {
  sendMessage(): Promise<void>;
}


type TelegramApplicationServiceDeps = {
  telegramAccountRepository: TelegramAccountRepository;
  telegramServiceClient: TelegramServiceClient;
};


class TelegramApplicationService {

  constructor(
    private deps: TelegramApplicationServiceDeps
  ) {}
}
```

分层：

- interface：定义依赖能力
    
- type：定义依赖注入组合
    

---

# 五、结论

不要简单认为：

> interface 比 type 高级

或者：

> type 是 interface 的替代品

正确理解：

- interface = 面向对象意义上的契约
    
- type = TypeScript 类型组合工具
    

项目规范：

```
抽象能力 -> interface

数据结构组合 -> type

DI 参数 -> type XxxDeps

Repository / Service Contract -> interface
```

按照这个规则可以减少长期维护成本。