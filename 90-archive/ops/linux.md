nohup cloudflared tunnel --url http://localhost:3000 > cloudflared.log 2>&1 &
这个命令设计了 **Linux 进程、Shell、文件描述符、I/O 重定向、后台任务、网络隧道** 等多个知识点。 有空整理分支知识文档.

# Shell 重定向与文件描述符

## 问题

- `2>&1` 为什么 `1` 前面有 `&`？
- 为什么 `2` 前面没有？
- stdout 和 FD 1 是什么关系？
- `nohup ... > log 2>&1 &` 每个部分分别是什么意思？

## 来源

工作中遇到 cloudflared 命令。

## 状态

待回顾

## 下一步

理解 Linux：
- stdin/stdout/stderr
- file descriptor
- shell redirection
- pipe
- background process
  
  