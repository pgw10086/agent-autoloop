# 本地开发与验证指南

## 1. 环境准备与工作目录规范

- **基础工具**：Node.js `>= 24`（内置 `node:sqlite` 与 TypeScript 原生执行支持）、Git；macOS / Linux 另需 `curl`。
- **安装开发依赖**（仅包含 `@types/node`、`typescript`、`prettier` 三个开发期包，运行时零依赖）：
  ```bash
  npm ci
  ```
- **分支与工作树约定**：
  - 主目录保持在干净的 `main` 分支，开发任务在独立 Git Worktree 中进行（如 `wt switch --create codex/<短名> -b main`）。
  - 仓内开发分支统一以 `claude/`、`codex/` 或 `dependabot/` 开头；Git Tag（`vX.Y.Z`）专用于正式发版。
  - 新增内置插件必须符合 `plugins/<id>/{agent,channel,source}.ts` 结构，并同步列入 `README.md` 与 `README.en.md`；新增 `examples/recipes/<name>/` 必须同步列入双语 README、`skills/agent-autoloop/SKILL.md` 及 `tests/recipes.test.ts`。

## 2. 本地运行与隔离调试

本机若已在后台跑着日常使用的 `~/.agent-autoloop` 服务，开发调试时**务必通过临时 `AGENT_AUTOLOOP_HOME` 隔离数据目录和端口**，不要在 Agent 轮次内直接重启宿主中台：

```bash
# 1. 创建隔离的数据目录并自检运行环境
export AGENT_AUTOLOOP_HOME="$(mktemp -d)"
node --disable-warning=ExperimentalWarning bin/agent-autoloop.ts doctor

# 2. 不连中台、纯本地校验规则草稿与事件匹配去向
node --disable-warning=ExperimentalWarning bin/agent-autoloop.ts check examples/recipes/morning-brief/rules.json
node --disable-warning=ExperimentalWarning bin/agent-autoloop.ts rules explain examples/recipes/morning-brief/rules.json
node --disable-warning=ExperimentalWarning bin/agent-autoloop.ts emit morning.tick --dry-run
```

开发新插件后，可在专用测试中台上跑协议一致性测试（会真实写入测试事件与卡片，切勿指向生产中台）：

```bash
node --disable-warning=ExperimentalWarning bin/agent-autoloop.ts conformance http://127.0.0.1:<测试端口> --config <测试凭据.json>
```

## 3. 按改动范围选最小验证命令

| 我改了什么 | 本地必跑的最小命令 | 说明 |
| :--- | :--- | :--- |
| 文档、链接、标题锚点、Workflow Action 或目录规范 | `node --disable-warning=ExperimentalWarning --test tests/guard-repo-rules.test.ts` | 1 秒验完全仓 Markdown 相对链接与 `#锚点`、SHA 固定及目录约束 |
| 模块导入、分层边界或内核文件 | `node --disable-warning=ExperimentalWarning --test tests/purity.test.ts` | 校验零外部依赖、无厂商名渗入内核、仅 `store.ts`/`evolve.ts` 写库 |
| `docs/plugins.md` 或 `examples/recipes/*` | `node --disable-warning=ExperimentalWarning --test tests/example-plugins.test.ts tests/recipes.test.ts` | `docs/plugins.md` 内的命令代码块会被测试真实抽取执行 |
| `host/`、`worker/`、`cli/`、`plugins/` 常规代码 | `npm run format:check && npm run typecheck && npm run test:quick` | 日常提交前标准三件套（跳过耗时较长的 `tests/simulation.test.ts`） |
| `kernel/`、`protocol/`、`sim/` 核心状态逻辑 | `npm run format:check && npm run typecheck && npm test` | 包含随机状态机模拟与状态穷举检查 |
| 锁、崩溃恢复、到期轮询或高并发吞吐 | `npm run test:deep`（必要时加 `npm run benchmark`） | 跑真实子进程强杀恢复（`sim/crash.test.ts`）与内核条件变异测试 |
| Windows 脚本（`*.ps1`）或跨平台路径/服务 | `npm run test:windows`（并跑 `guard-repo-rules.test.ts`） | 含非 ASCII 字符的 `.ps1` 文件必须保留 UTF-8 BOM（兼容 PowerShell 5.1） |

### 编写测试的两条硬规矩

1. **文件首行写明防什么失败**：`tests/*.test.ts` 的第 1 行必须是 `//` 注释，交代该测试守护的故障场景（漏写会被 `guard-repo-rules.test.ts` 直接拦截）。
2. **完全离线可重入**：一律使用临时目录、随机端口、本地假 HTTP 服务和假通知脚本；修缺陷先写能稳定复现的失败用例，纯文案小改不补凑数测试。
