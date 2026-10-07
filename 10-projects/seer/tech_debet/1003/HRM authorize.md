# 技术债：Next.js HMR 经 Cloudflare Tunnel 的 WebSocket 连接问题

## 1. 问题概述

### 现象

Seer 使用 Next.js 开发服务器：

```
Next.js :3000
    ↓
Cloudflare Quick Tunnel
    ↓
https://xxx.trycloudflare.com
```

通过 Cloudflare Tunnel 访问开发页面时：

- 页面 HTTP/HTTPS：正常
- CSS / JS 静态资源：正常
- 本地 HMR：正常
- 通过 Tunnel 的 HMR WebSocket：失败

表现为：

```
https://xxx.trycloudflare.com/...
        ↓
        ✅

wss://xxx.trycloudflare.com/_next/webpack-hmr
        ↓
        ❌
```

---

# 2. HMR 是什么

HMR：

> **Hot Module Replacement（热模块替换）**

开发时修改代码：

```
修改 React/Next.js 代码
        ↓
Next.js 检测文件变化
        ↓
重新编译变化的模块
        ↓
通过 WebSocket 通知浏览器
        ↓
浏览器更新模块
```

因此 HMR 是**开发体验功能**，不是 Seer 生产业务功能。

Next.js 的开发环境本身提供 Fast Refresh 等开发能力。

---

# 3. 为什么 HMR 使用 WebSocket

普通 HTTP：

```
Browser → Server
         GET /page

Server → Browser
         HTML
```

请求结束后连接通常就结束。

HMR 需要服务器主动通知浏览器：

```
Browser ←────────→ Next.js Dev Server
          WebSocket

Server → Browser
“代码更新了”
```

所以 Next.js Dev Server 会建立：

```
/_next/webpack-hmr
```

这样的 WebSocket 通道。

WebSocket 建立时仍然首先表现为 HTTP 请求：

```
GET /_next/webpack-hmr HTTP/1.1
Connection: Upgrade
Upgrade: websocket
Origin: https://xxx.trycloudflare.com
```

服务器接受后返回：

```
101 Switching Protocols
```

然后连接升级成 WebSocket。

---

# 4. 本次问题的网络拓扑

```
┌──────────┐
│ Browser  │
└────┬─────┘
     │ HTTPS / WSS
     ↓
┌──────────┐
│ V2Ray    │
│ :8001    │
└────┬─────┘
     ↓
┌──────────────┐
│ Cloudflare   │
└────┬─────────┘
     ↓
┌──────────────┐
│ cloudflared  │
└────┬─────────┘
     ↓
┌──────────────┐
│ Next.js      │
│ localhost:3000│
└──────────────┘
```

---

# 5. 调试过程

## 5.1 首先验证 Next.js 本身

本地：

```
ws://localhost:3000/_next/webpack-hmr
```

可以：

```
101 Switching Protocols
```

结论：

> Next.js HMR 本身正常。

---

## 5.2 验证 Cloudflare 普通 HTTP

通过 Tunnel：

```
https://xxx.trycloudflare.com
```

可以正常获取：

```
HTML
CSS
JS
```

例如：

```
200 OK
```

结论：

> Cloudflare Tunnel 的普通 HTTP 转发正常。

---

## 5.3 发现问题只存在于 WebSocket

```
HTTP/HTTPS
    ↓
    ✅

WebSocket/WSS
    ↓
    ❌
```

因此不能简单归类为：

> “Cloudflare Tunnel 不通。”

而应该进一步检查：

> **WebSocket 这条特殊通信链路。**

---

# 6. Host / Origin 的关键知识

浏览器访问 Tunnel 时：

```
Host: xxx.trycloudflare.com

Origin: https://xxx.trycloudflare.com
```

但真正的 Next.js 服务运行在：

```
127.0.0.1:3000
```

于是存在：

```
浏览器认为：
https://xxx.trycloudflare.com

实际服务：
http://127.0.0.1:3000
```

对于普通 HTTP 资源，这种代理关系可以正常工作。

但是开发服务器的 WebSocket/HMR 请求涉及：

```
Host
Origin
Upgrade: websocket
```

因此 dev server 可能对这个额外开发来源进行检查。

---

# 7. 关键验证

直接让 curl 访问 Next.js：

```
curl
 ↓
127.0.0.1:3000
```

但是伪造 Tunnel 的 Host：

```
Host: cottage-residents-fairly-edwards.trycloudflare.com
```

结果：

```
HTTP/1.1 400 Bad Request
```

进一步加入：

```
Origin: https://cottage-residents-fairly-edwards.trycloudflare.com
```

请求行为再次发生变化。

这说明：

> **Host / Origin 与本地 HMR 成功、Tunnel HMR 失败之间存在直接关联。**

因此调查方向从：

```
V2Ray
DNS
QUIC
Cloudflare 网络
```

逐渐收敛到：

```
Next.js Dev Server
        ↓
开发来源 / Origin
        ↓
HMR WebSocket
```

---

# 8. Next.js 的相关知识

Next.js 提供：

```
allowedDevOrigins
```

用于开发环境允许额外的开发 origin。

因此可以配置：

```
const nextConfig: NextConfig = {
  productionBrowserSourceMaps: true,

  allowedDevOrigins: [
    "cottage-residents-fairly-edwards.trycloudflare.com",
  ],
};
```

这是一个**开发环境配置问题**，而不是 Seer 业务架构问题。

---

# 9. 知识图谱

这一部分建议你重点保留：

```
                    Next.js 开发环境
                           │
                           ↓
                         HMR
                           │
                           ↓
                      WebSocket
                           │
             ┌─────────────┴─────────────┐
             ↓                           ↓
          HTTP 请求                  WS Upgrade
             │                           │
          普通资源                    HMR 通道
             │                           │
             ↓                           ↓
           200 OK                 Origin / Host
                                         │
                                         ↓
                                  Dev Server 检查
                                         │
                                         ↓
                                allowedDevOrigins
```

再往外扩展：

```
Browser
  │
  ├── HTTP/HTTPS ───────────────┐
  │                             │
  └── WebSocket/WSS             │
         │                      │
         ↓                      ↓
      Cloudflare Tunnel ──→ cloudflared
                                 │
                                 ↓
                              Next.js
                                 │
                                 ↓
                          Dev Server / HMR
```

---

# 10. 本次真正值得记住的知识

### 知识点 1

**HTTP 正常 ≠ WebSocket 正常**

两者虽然 WebSocket 从 HTTP Upgrade 开始，但后续处理路径不同。

---

### 知识点 2

**反向代理不仅转发 IP，还可能改变/保留 Host、Origin 等请求信息。**

所以：

```
localhost:3000
```

和：

```
xxx.trycloudflare.com → localhost:3000
```

对 Next.js 来说不一定完全等价。

---

### 知识点 3

**开发服务器和生产服务器不是一回事。**

HMR 属于：

```
next dev
```

开发能力。

生产环境：

```
next build
next start
```

并不依赖这个 HMR 通道。Next.js 官方也将 `next dev` 和生产构建/启动作为不同的运行阶段。

---

### 知识点 4

**网络问题要按链路逐段定位，而不是一上来研究所有网络协议。**

这次采用的是：

```
Next.js 本地
    ↓
Cloudflare 普通 HTTP
    ↓
Cloudflare WebSocket
    ↓
cloudflared → Next.js
    ↓
Host / Origin
```

每验证成功一层，就排除一类可能性。

这是这次调试里**最值得沉淀的工程方法**。

---

# 11. 技术债处理状态

```
[已定位]

问题：
Cloudflare Tunnel 下 Next.js HMR WebSocket 无法正常建立。

影响：
开发体验。

影响范围：
仅开发环境。

生产影响：
目前没有证据表明会影响 production。

解决方向：
Next.js allowedDevOrigins。

后续：
确认配置后 HMR 是否恢复 101 Switching Protocols。

优先级：
低。

MVP：
不属于业务 MVP 核心功能。
```

### 最后这一条很重要

**不要因为这个问题知识点很多，就把它定义成“必须深入研究的技术债”。**

它的正确定位应该是：

> **一个有一定技术深度的开发环境兼容性问题，但业务优先级低。**

你只需要留下：

**现象 → 定位过程 → 根因方向 → 解决方案 → 影响范围**

就够了。

这份笔记已经足够支撑以后再次遇到类似问题时快速定位。再继续研究 WebSocket 帧、QUIC、Cloudflare 内部转发机制，就属于**这里开始过度学习了**。