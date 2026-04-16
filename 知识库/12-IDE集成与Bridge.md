# 12 — IDE 集成与 Bridge

## Bridge 是什么？

Bridge 是 Claude Code 与外部客户端（VS Code、JetBrains、claude.ai 网页版）之间的通信桥梁。

## 类比

把 Bridge 想象成一个**翻译官**：
- 你在 VS Code 中操作 → Bridge 把指令翻译给 Claude Code
- Claude Code 返回结果 → Bridge 把结果翻译给 VS Code
- 两边可以实时看到对方的操作

## 工作方式

Bridge 使用**轮询模型**：

```
VS Code / JetBrains / claude.ai
    │
    │ WebSocket 连接
    ▼
Anthropic Bridge API（云端中转）
    │
    │ HTTP 轮询
    ▼
Claude Code CLI（本地）
    │
    ▼
注册为"环境" → 轮询工作项 → 执行 → 返回结果
```

详细流程：

```
1. Claude Code 注册为"环境"
   │  - 报告工作目录、机器名、分支
   │
   ▼
2. 轮询工作项
   │  - "有新任务吗？"
   │
   ▼
3. 收到工作项 → 启动子进程执行
   │  - 每个工作项是一个独立的 claude 子进程
   │  - 提取子进程的活动状态
   │
   ▼
4. 处理权限请求
   │  - 子进程需要权限 → 转发到 Bridge API
   │  - 用户在 IDE/网页中确认 → 结果传回子进程
   │
   ▼
5. 任务完成 → 上报结果
```

## 会话模式

| 模式 | 说明 |
|------|------|
| `single-session` | 一个会话在工作目录中 |
| `worktree` | 隔离的 git 工作树 |
| `same-dir` | 共享工作目录 |

## 关键文件

| 文件 | 说明 |
|------|------|
| `src/bridge/types.ts` | 核心类型定义 |
| `src/bridge/bridgeApi.ts` | HTTP 客户端，与 Bridge API 通信 |
| `src/bridge/bridgeConfig.ts` | 解析 Bridge 认证 token 和 URL |
| `src/bridge/sessionRunner.ts` | 启动子进程，提取活动状态 |
| `src/bridge/bridgeMain.ts` | 主循环：注册 → 轮询 → 执行 |
| `src/bridge/replBridgeTransport.ts` | REPL 到远程控制的传输层 |
| `src/bridge/jwtUtils.ts` | JWT 工具 |
| `src/bridge/trustedDevice.ts` | 可信设备 token 管理 |

## 安全措施

- 所有 ID 使用 `SAFE_ID_PATTERN` 验证，防止路径遍历
- OAuth Bearer 认证
- 自动 401 重试 + token 刷新
- 可信设备 token 机制

## REPL Bridge

`src/bridge/replBridgeTransport.ts` 提供了 REPL 与远程控制之间的桥接：

```
本地 REPL ←→ Bridge Transport ←→ 远程客户端
```

这使得：
- 在 VS Code 扩展中使用 Claude Code
- 在 JetBrains 插件中使用 Claude Code
- 在 claude.ai 网页中使用本地 Claude Code

## IDE 集成 Hooks

Claude Code 通过 hooks 系统与 IDE 集成：

| Hook | 说明 |
|------|------|
| `useIDEIntegration` | IDE 集成主 hook |
| `useIdeSelection` | 跟踪 IDE 中选中的代码 |
| `useDiffInIDE` | 在 IDE 中打开 diff |
| `useIdeConnectionStatus` | IDE 连接状态 |
| `useIdeAtMentioned` | IDE 中 @提及 |

## 会话超时

默认会话超时 24 小时，可配置。
