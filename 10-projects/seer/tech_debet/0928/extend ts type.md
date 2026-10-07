## TypeScript：declare module / Module Augmentation

### 场景
Vitest 测试环境中，希望给已有的 `TelegramAccountRepository`
增加测试专用的 `deleteAccount()` 方法。

### 当前方案
使用：
- `declare module` 扩展 TypeScript 类型
- `prototype` 在运行时增加方法

示例：

```ts
declare module "@/modules/user/infrastructure/telegram-account.repository" {
    interface TelegramAccountRepository {
        deleteAccount(id: number): Promise<void>;
    }
}

TelegramAccountRepository.prototype.deleteAccount = async function (id: number) {
    // test-only
};
```
