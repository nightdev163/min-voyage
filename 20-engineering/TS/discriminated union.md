`discriminated union` 中文通常叫 **可辨识联合类型**（也叫判别联合）。

你刚才这个 `Result` 恰好就是一个非常典型的例子。

```
type Result<TData, TCode extends string> =
  | {
      success: true;
      data: TData;
    }
  | {
      success: false;
      code: TCode;
      message: string;
    };
```

这里最关键的是：

```
success: true
success: false
```

这个 `success` 就叫 **discriminant（判别字段）**。

它告诉 TypeScript：

> 当前这个对象到底属于联合类型中的哪一种。

---

### 例如

```
const result = await bindWallet();
```

此时 TypeScript 知道：

```
result
```

可能是：

```
{
  success: true;
  data: Wallet;
}
```

也可能是：

```
{
  success: false;
  code: WalletResultCode;
  message: string;
}
```

你写：

```
if (result.success) {
  result.data;
}
```

TypeScript 会自动知道这里一定是：

```
{
  success: true;
  data: Wallet;
}
```

所以 `result.data` 可以访问。

而：

```
if (!result.success) {
  result.code;
  result.message;
}
```

TypeScript 自动知道这里一定是：

```
{
  success: false;
  code: WalletResultCode;
  message: string;
}
```

所以 `result.code` 和 `result.message` 可以访问。

这就是 **discriminated union**。

---

### 为什么不用普通 boolean？

比如你写成：

```
type Result<TData, TCode extends string> =
  | {
      success: boolean;
      data?: TData;
      code?: TCode;
      message?: string;
    };
```

那么 TypeScript 就很难保证：

```
if (result.success) {
  result.data; // 可能还是 undefined
}
```

因为从类型上看，可能出现：

```
{
  success: true,
  data: undefined
}
```

而你原来的写法：

```
success: true
```

和：

```
success: false
```

是**字面量类型（literal type）**，因此 TypeScript 可以精确判断是哪一种。

---

所以你现在这个设计：

```
type Result<TData, TCode extends string> =
  | {
      success: true;
      data: TData;
    }
  | {
      success: false;
      code: TCode;
      message: string;
    };
```

其实是非常标准的 TypeScript 写法。

你以后看到：

```
type X =
  | { status: "loading" }
  | { status: "success"; data: ... }
  | { status: "error"; error: ... };
```

也可以马上意识到：

> **这是 discriminated union，`status` 是判别字段。**