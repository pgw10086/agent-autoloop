# agent-autoloop

本仓是零运行时依赖的命令行 Agent 后台自动化中台：内核只管事件日志、规则调度和卡片状态，所有事件来源、Agent CLI、通知通道与 PR 交付都通过插件接入。仓库内不含 Web 界面（配套运维脚本在 `autoloop-kit`，可视化控制台在独立客户端仓）。

## 我想做什么（速查路由）

| 我想做什么 | 改哪些目录 / 跑什么命令 | 先看哪篇说明 |
| :--- | :--- | :--- |
| 理清请求流向、分层边界与 SQLite 事实表归属 | `kernel/`、`host/`、`protocol/`、`worker/` | [docs/architecture.md](docs/architecture.md) |
| 新电脑搭环境、用临时目录起隔离中台、按改动选测试 | `npm ci`、`AGENT_AUTOLOOP_HOME`、`tests/` | [docs/development.md](docs/development.md) |
| 查 PR 检查档位、三平台 CI、发版 Tag 或运行态排障 | `.github/workflows/`、`scripts/ci-scope.sh` | [docs/cicd.md](docs/cicd.md) |
| 新增或修改事件来源、Agent、通知通道插件 | `plugins/<name>/{source,agent,channel}.ts` | [docs/plugins.md](docs/plugins.md) |
| 配置 `rules.json`、接飞书/服务器多机或配 `delivery` 交付 | `agent-autoloop check`、`rules explain` | [skills/agent-autoloop/SKILL.md](skills/agent-autoloop/SKILL.md) |

## 绝对红线

1. **内核保持绝对纯净**：`kernel/` 不引入任何运行时依赖、不发起网络或子进程请求、不直接读系统时钟或环境变量，且不得出现任何具体厂商或产品名称（由 [tests/purity.test.ts](tests/purity.test.ts) 强制拦截）。
2. **单一事实写入出口**：只有 `kernel/store.ts` 的 `commit` 能向 `facts` 表追加记录，只有 `kernel/evolve.ts` 能更新 `projections`；不建 `migrations/` 目录，数据结构升级靠从 `facts` 重建投影与视图。
3. **交付插件不检出不可信代码**：`plugins/delivery/` 只操作裸存储与远端 API，严禁在交付进程内 `checkout`、`switch`、`worktree` 或 `clone` PR 分支代码。
4. **版本只留 Git Tag，Action 必须锁 40 位 SHA**：`package.json` 不写 `version` 字段；所有 GitHub Workflow 与 Composite Action 引用的第三方 Action 必须固定完整 40 位 Commit SHA（由 [tests/guard-repo-rules.test.ts](tests/guard-repo-rules.test.ts) 校验）。
5. **单轨规则与测试隔离**：根目录不建 `CLAUDE.md`、`.cursorrules` 等第二套规则文件；测试必须使用临时 `AGENT_AUTOLOOP_HOME` 与假 HTTP/通知，严禁连接真实业务库或已在线的飞书应用。

## 提交前最小验证

- `npm run format:check`
- `npm run typecheck`
- `npm run test:quick`（改动 `kernel/`、`protocol/`、`sim/` 时运行 `npm test`）
