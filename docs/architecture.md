# 项目架构与数据归属

Agent Autoloop 把「调度与状态机」收口在一个零外部依赖的纯函数内核里，通过标准 HTTP 协议连接外部事件源、接单程序（Worker）与通知通道。

## 1. 模块与事件流向

```mermaid
flowchart LR
    S[外部事件 / 定时 Cron / CLI emit] --> H[host 运行外壳<br/>HTTP /v1/* · 时钟 · 插件加载]
    H --> K[kernel 纯内核<br/>规则匹配 · decide · evolve]
    K <--> DB[(hub.db SQLite<br/>facts 日志 + projections 投影)]
    W[worker 接单程序<br/>长轮询领活 · 心跳 · 用量差值] <--> H
    W --> PA[plugins/agent<br/>claude · codex · acp · dsh · command]
    H <--> PC[plugins/channel<br/>feishu · desktop · webhook]
    PC <--> U[用户拍板回答 / 结案]
```

一条任务的闭环路径：
1. **事件入库**：外部 Webhook（经 `plugins/<source>` 验签转换）、内置 Cron 到期或 `agent-autoloop emit` 写入事件，`kernel` 追加 `facts` 并按 `rules.json` 派生待领任务。
2. **领活执行**：本机或远端 `worker` 领走任务，调用对应的 `plugins/<agent>` 启动 CLI 子进程；Agent 跑完一轮即退出，不长期驻留占内存。
3. **回执与拍板**：`worker` 解析最后一条回复末尾的 `agent-autoloop` JSON 代码块（`ask` / `notice` / `resolve` / `later` / `events`）交回中台；有 `ask` 时经 `plugins/<channel>` 推卡片，等待期间零进程、零 Token，用户回答后按原会话 ID 唤醒续接。

## 2. 目录与模块职责

| 目录 | 负责什么 | 架构边界（由 `tests/purity.test.ts` 自动检查） |
| :--- | :--- | :--- |
| `kernel/` | 规则匹配（`rules.ts`）、状态决策（`decide.ts`）、事实追加（`store.ts`）、状态投影（`evolve.ts`）、Cron 与到期计算 | 纯计算与传入的 SQLite 句柄；不发请求、不调子进程、不读系统时间、不含任何具体厂商或工具名 |
| `protocol/` | 通信数据格式、JSON Schema（`schema.json`）、`rules.json` 输入校验、HTTP 客户端与插件一致性套件 | 不依赖具体插件，定义内核与外部交互的唯一契约（详见 [通信协议](protocol.md)） |
| `host/` | Node HTTP 适配（`http.ts`）、数据目录与配置加载、SQLite 读视图重建（`state.ts`）、后台服务管理与插件装配 | 把操作系统时钟、随机数、网络和文件系统注入内核；`host/http.ts` 只做请求转换，不直碰 SQLite |
| `worker/` | 领任务、拉起 Agent 子进程（含 Windows Job Object 进程树管控 `turn-job.cs`）、心跳续租、限流恢复与增量用量统计 | 隔离宿主会话环境变量（清理继承的 `CLAUDE_CODE_*` / `CODEX_*`），不硬编码厂商名 |
| `plugins/` | 内置事件源（`github`、`gitlab`）、Agent（`claude`、`codex`、`acp`、`dsh`、`zcode`、`command`、`delivery`）、通道（`feishu`、`desktop`、`webhook`） | 唯一允许认识具体外部产品的层；除 `host/plugins.ts` 加载器外，其他层不得直接 `import` 插件（扩展写法见 [插件开发说明](plugins.md)） |
| `cli/`、`bin/` | 命令行入口（`status`、`why`、`runs`、`wakeups`、`check`、`try`、`mcp`、`backup`、`update`） | 只经本地文件校验或 HTTP `/v1/*` 接口与中台交互，不绕过内核直写 `hub.db` |
| `sim/`、`tests/` | 行为单测、确定性随机模拟（`random.ts`）、状态穷举（`enumerate.ts`）、强杀恢复（`crash.ts`）与内核变异测试（`mutate.ts`） | 锁死内核在乱序、崩溃、并发争抢下不丢已确认事实、不重复派发 |

> 同名文件按层分工：`host/http.ts` 把 Node 请求转成标准 Web `Request`，`kernel/http.ts` 定义业务路由行为；`protocol/rules.ts` 校验外部 JSON 输入，`kernel/rules.ts` 负责规则匹配计算。

## 3. 数据与状态归属（谁是唯一事实源）

默认数据目录为 `~/.agent-autoloop`（可通过环境变量 `AGENT_AUTOLOOP_HOME` 覆盖）：

| 数据 / 文件 | 唯一事实源 | 派生 / 缓存层 | 恢复与变更原则 |
| :--- | :--- | :--- | :--- |
| 事件、轮次、卡片与规则暂停态 | `hub.db` 中的 **`facts` 表**（单调递增 `seq` 追加日志，永不 `UPDATE/DELETE`） | `hub.db` 中的 `projections`、`projection_meta` 及 `host/state.ts` 每次启动重建的 SQL `VIEW` | 投影版本号（`format`）变化或视图升级时，自动清空投影并从 `facts` 全量重放，无需编写数据库迁移脚本 |
| 路由规则与 Agent / 通道声明 | `rules.json`（或 `AGENT_AUTOLOOP_RULES` 指定路径） | 中台内存中的当前生效规则快照 | 文件保存后几秒内自动热加载；若语法或校验出错，中台保留上一版有效规则继续运行并推告警卡 |
| 监听地址、Worker 容量与角色密钥 | `config.json`、`secrets.env`、`master.key`（`0600`） | 轮次临时 Token 与卡片签名链接（由 `master.key` 派生） | 改 `config.json` 或 `secrets.env` 需执行 `agent-autoloop service install` 重启生效；备份 `hub.db` 必须同时保留 `master.key` |
| 续接会话的 Token 与费用基线 | Agent CLI 自身会话记录 | `worker/usage/` 下的累计基线快照 | 每次续接用最新累计值减去快照得出本轮净消耗；删掉快照只会让当次续接跳过差值上报，下一轮自动恢复 |
| 本机自定义插件 | `~/.agent-autoloop/plugins/<name>/` | 无（启动时按需加载） | 同名本机插件优先级高于仓内内置 `plugins/<name>/`，更新中台程序不会覆盖本机插件 |
