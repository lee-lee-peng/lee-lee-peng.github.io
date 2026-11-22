---
date: 2026-10-30
authors:
  - lee
categories:
  - AI
tages:
  - Agents
  - Pi
---
# 个人使用的PI Agent Extensions整理

## 安装&管理方式

### 安装插件

```bash
pi install 在PI官网上找到的名称
```

### 查看已经安装了什么插件

```bash
pi list
```

## 本地跑模型相关

- npm:pi-llama-cpp，设置`LLAMA_SERVER_URL`即可食用，如使用了api-key，输入/login登陆即可
- npm:pi-llama-cpp-stats，用进度条的方式显示llama.cpp返回的进度，比较好看

## Tools相关

- npm:pi-json-tools，**必须安装**的一项，否则模型返回的JSON不认，会导致Tools导用失败

## Vibe Coding

- npm:pi-lens，**重要**，LSP诊断，自动修复文件，注入相关消息至上下文
- npm:pi-web-access，如字面意思，接入MCP服务器，搜索网络上的信息等，部分服务需配置key
- npm:pi-cc-compaction，在 Pi 里复刻 Claude Code 的上下文压缩：摘要请求复用提示缓存，阈值和提示词与 Claude Code 一致，空闲时趁缓存未过期先压缩
- npm:pi-cache-optimizer，**省钱用**，用于提升 Pi 中 provider 侧 KV Cache / Prompt Cache 命中率的扩展

## 杂项

- npm:@misterzhou/pi-status-line，状态栏中统计显示Token使用情况
- npm:pi-error-retry, 独立 Pi 扩展，移植 @local/dsh-error-retry 的规则重试行为，并增加输出长度截断后的自动续写及规则导入／导出命令
