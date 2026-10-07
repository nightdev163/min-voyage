### Node.js / Next.js / VS Code Debug 日志输出知识地图

**1. Node.js 标准输出**

```
0 → stdin   标准输入
1 → stdout  标准输出
2 → stderr  标准错误
```

例如：

```
process.stdout.write("hello");
process.stderr.write("error");
```

分别直接写 stdout / stderr。

---

**2. `console` 是更高层的输出 API**

```
console.log()
console.warn()
console.error()
```

由 Node.js 的 Console API 负责处理。

因此：

```
console.log()
    ↓
Node.js Console
    ↓
运行环境 / Debugger
    ↓
VS Code Debug Console
```

而：

```
process.stdout.write()
    ↓
stdout
```

两者虽然相关，但**不是完全相同的输出路径**。

---

**3. Pino 在哪里**

```
logger.info()
logger.warn()
logger.error()
        ↓
      Pino
        ↓
   destination / transport
        ↓
 stdout / stderr / file / ...
```

例如：

```
pino.destination(1)
```

表示写：

```
stdout
```

```
pino.destination(2)
```

表示写：

```
stderr
```

所以 Pino 本身不是“Debug Console 输出工具”。

---

**4. VS Code Debug Console ≠ Terminal**

你现在 F5：

```
VS Code
   ↓
Debugger
   ↓
npm run dev
   ↓
next dev --turbo
   ↓
Next.js
```

这里存在多个输出层。

**Terminal**主要是进程的终端输出。

**Debug Console**是 VS Code Debugger 提供的调试输出界面。

因此不能简单认为：

```
stdout → Terminal
stderr → Debug Console
```

实际显示位置取决于 VS Code Debugger、npm、Next.js、Node.js 以及可能存在的 worker/子进程之间如何转发输出。

---

**5. 本次问题已经确认的事实**

```
console.log("test");
```

能够看到。

但是：

```
process.stdout.write("test");
process.stderr.write("test");
```

看不到。

同时：

```
logger.info(...)
logger.warn(...)
logger.error(...)
```

也看不到。

并且：

```
logger.level === "debug"
```

所以可以排除：

- Pino level 过滤
- `logger.error(error)` 中 `error` 对象导致的问题
- `pino.destination(1)` 本身的问题
- `pino.destination(2)` 本身的问题

目前可以把问题归类为：

> **当前 VS Code F5 + npm + Next.js/Turbopack 的运行环境中，底层 stdout/stderr 输出没有进入你看到的 Debug Console，而 `console.log()` 的输出被 Debugger 捕获了。**

---

**6. 当前只需要记住的模型**

```
应用代码
   ↓
console / Pino
   ↓
Node.js 输出机制
   ↓
stdout / stderr / debugger / transport
   ↓
npm / Next.js / worker
   ↓
Terminal / Debug Console / 文件 / 日志系统
```

**7. MVP 阶段暂不深入**

暂时不需要研究：

- VS Code Debug Adapter Protocol
- Node Inspector
- stdout/stderr pipe 实现
- npm 子进程输出转发
- Next.js worker
- Turbopack runtime
- Pino SonicBoom
- Pino transport internals

知道：

> **“Debug Console 能看到 console.log，不代表所有 stdout/stderr 写入都一定能在 Debug Console 看到。”**

就够了。

**技术债标记：了解现象和分层，暂不深入底层实现。**