
可以这样写：

```
<main className="flex min-h-screen flex-col items-center justify-center px-4">
    <div className="w-full max-w-md space-y-6 text-center">
        <h2 className="text-xl font-bold sm:text-2xl">
            Please bind your wallet address
        </h2>

        {!walletAddress ? (
            <WalletConnector
                onConnected={setWalletAddress}
            />
        ) : (
            <>
                <p className="break-all text-sm sm:text-base">
                    Wallet: {walletAddress}
                </p>

                <SignBindButton
                    token={token}
                    walletAddress={walletAddress}
                    challenge={challenge}
                />
            </>
        )}
    </div>
</main>
```
 
 `<main>` 这一层：

```
<main className="flex min-h-screen flex-col items-center justify-center px-4">
```

| Tailwind class   | 对应 CSS 属性            | 作用                     | 对手机/PC适配的影响   | 对应的 CSS                                     |
| ---------------- | -------------------- | ---------------------- | ------------- | ------------------------------------------- |
| `flex`           | `display`            | 把 `main` 设置为 Flex 容器   | **基础布局**      | `display: flex;`                            |
| `min-h-screen`   | `min-height`         | `main` 最小高度等于整个浏览器视口高度 | **让内容可以垂直居中** | `min-height: 100vh;`                        |
| `flex-col`       | `flex-direction`     | Flex 主轴改成垂直方向          | **让子元素上下排列**  | `flex-direction: column;`                   |
| `items-center`   | `align-items`        | 子元素在横轴方向居中             | **让内容水平居中**   | `align-items: center;`                      |
| `justify-center` | `justify-content`    | 子元素在主轴方向居中             | **让内容垂直居中**   | `justify-content: center;`                  |
| `px-4`           | `padding-left/right` | 左右增加内边距                | **防止手机内容贴边**  | `padding-left: 1rem;``padding-right: 1rem;` |

`<div>`这一层主要负责的是**控制 Binding 内容区域的宽度、子元素间距和文字对齐**：

```
<div className="w-full max-w-md space-y-6 text-center">
```

| Tailwind class | 对应 CSS                      | 作用          | 对手机 / PC 的意义            | 对应的 CSS                                             |
| -------------- | --------------------------- | ----------- | ----------------------- | --------------------------------------------------- |
| `w-full`       | `width: 100%`               | 宽度占满父元素可用空间 | **手机上充分利用屏幕宽度**         | `width: 100%;`                                      |
| `max-w-md`     | `max-width: 28rem`（约 448px） | 限制最大宽度      | **PC 宽屏时避免内容过宽**        | `max-width: 28rem;`                                 |
| `space-y-6`    | 对直接子元素添加垂直间距                | 子元素之间留出上下空间 | **让标题、钱包控件、地址等不挤在一起**   | `> :not(:last-child) { margin-block-end: 1.5rem; }` |
| `text-center`  | `text-align: center`        | 文字居中        | **让 Binding 页面文字视觉上居中** | `text-align: center;`                               |
