## DSH Dot MCP 1.0.6

修复 [#5](https://github.com/Tests4gptplay/dsh-dots/issues/5)：DSH 0.3.0-rc.2 已移除旧工具注册接口，1.0.5 在枚举或调用原生工具时报 `nativeTools.resolve is not a function`。本版通过宿主的新接口按当前会话枚举，执行仍由宿主管理，保留工具隔离与审批。旧版宿主继续使用原路径。

已用官方 0.3.0-rc.2 工具运行库通过 HTTP MCP 验证原版报错、修复后会话隔离，以及审批拒绝/允许时的执行行为；0.2.2-rc.3 的枚举和调用通过回归。测试使用本地无副作用工具，未连接真实 SSH 主机。

包名仍为 `dsh-dot-mcp`，可按原安装方式升级到 `dsh-dot-mcp@1.0.6`。Classic Dots 不受影响。

### English

Fixes native-tool listing and invocation on DSH 0.3.0-rc.2 by using the host's current session-scoped tool registry and retaining its execution and approval pipeline. Older hosts keep the previous path. The HTTP MCP regression used the official host runtimes and a local test tool, not a live SSH connection.
