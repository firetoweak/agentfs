# AgentFS（存档）

RED PANDA 的 Agent 文件系统：给 coding agent 用的可审计、可回退工作区。包括原生文件服务（`native/filesystem`）、VFS 库（`native/vfs`，源自 tursodatabase/agentfs → Factory-AI/vfs，MIT）、Windows 命令 hook（`native/execution`）、Python 文件视图与相关测试、CI、文档。

本仓库由 [firetoweak/RED-PANDA](https://github.com/firetoweak/RED-PANDA) 用 `git filter-repo` 拆出，保留了这些路径（含历史旧名 `helperme/sandbox`、`redpanda/sandbox`、`native/sandbox` 等）的完整提交历史。RED PANDA 转向 coding bot 后不再使用它，主仓库标签 `agentfs-final` 是移除前的完整可运行状态。

**这是一份切片，不能单独运行**：它和 RED PANDA 的装配层、工具层接在一起。要运行原样状态，请在主仓库检出 `agentfs-final`；要独立使用，需要另补对外接口（例如 MCP 服务器加 CLI）。

演进过程、为什么移除、以及什么情况下它可能重新有价值，见 `docs/讨论/AgentFS演进回顾1018.md`。
