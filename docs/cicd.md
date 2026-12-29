# CI/CD、发版与运行巡检

## 1. 分支、版本与发布渠道

| 维度 | 约定 | 说明 |
| :--- | :--- | :--- |
| 主干分支 | `main` | 唯一长期分支；所有改动经短期分支（`claude/*`、`codex/*`、`dependabot/*`）提 PR，三平台检查与审查通过后合并 |
| 版本号事实源 | Git Tag（`vX.Y.Z`） | `package.json` 严禁写 `version` 字段；构建与 `agent-autoloop --version` 均从 Git Tag / 提交读取 |
| 用户分发渠道 | GitHub Releases | `install.sh`、`install.ps1` 与 `agent-autoloop update` 只安装已发布的最新 Release，合入 `main` 不会直接推给终端用户 |

## 2. CI 工作流与变更生效速查

| 工作流 / 组件 | 触发条件 | 按改动怎么跑 | 结果边界 |
| :--- | :--- | :--- | :--- |
| `.github/workflows/check.yml` | `push` 到 `main`、所有 `pull_request`、手动触发 | 先跑 `scripts/ci-scope.sh` 判定档位，在 Ubuntu / macOS / Windows 三平台矩阵执行 | `main` 合并必需门禁；PR 有新推送时自动取消旧运行，`main` 上的推送运行不取消 |
| `.github/workflows/nightly.yml` | 每日 `18:23 UTC`、手动指定 `commit`、或 PR 改动 `sim/**` / `nightly.yml` | Ubuntu 与 Windows 跑 `npm run test:deep`（强杀恢复 + 变异测试），并在三平台用 `node-version: latest` 跑快速测试与安装冒烟 | 兜底慢速穷举与新版 Node 兼容性，不阻塞普通业务 PR |
| `plugins/delivery/`（PR 交付插件） | PR / Issue 贴 `deliver`、`deliver-review`、`ask-owner` 标签 | 在可信接单机裸仓读取目标分支 `ops/delivery.json` 与审查要点，调审查器与核对 CI | 只贴 `deliver` 时审查与完整检查通过可自动 squash 合并；加 `deliver-review` 只审不合 |
| `plugins/delivery/action.yml` | 下游或主线 `main` push 部署工作流调用 | 对比线上 HTTPS 健康接口返回的当前运行提交与目标提交 | 输出 `release=true/false` 与 `superseded`，仅在确有未发布代码变化时放行真实部署 |

### `scripts/ci-scope.sh` 四档裁剪规则

- **`docs`**：仅改动 `README*.md`、`INSTALL.md`、`SECURITY.md`、`CONTRIBUTING.md`、`AGENTS.md`、`docs/*`（**不含** `docs/plugins.md`）或 `.github/*` 模板时，PR 上跳过 Node 安装与测试秒过；合入 `main` 的 `push` 事件固定升级为 `normal` 兜底跑一遍测试。
- **`normal`**：改动业务代码、`docs/plugins.md`、`skills/`、`examples/`、`scripts/` 时，三平台跑 `format:check`、`typecheck`、`test:quick`（Windows 跑 `test:windows`）及安装冒烟 `install-smoke`。
- **`kernel`**：改动 `kernel/*`、`protocol/*` 或 `sim/{random,world,invariants}.ts` 时，在 `normal` 基础上加跑 `npm run test:sim`（20,000 步确定性模拟）。
- **`full`**：改动 `tests/simulation.test.ts`、`sim/enumerate.ts` 或手动触发时，跑全量 `npm test`。

## 3. 发版、升级与回滚

1. **发版前确认**：确认 `main` 上目标提交的 `check.yml`（三平台）与最近一次 `nightly.yml`（或对该提交手动触发 `nightly.yml`）全部绿灯。
2. **打标发版**：基于 `main` 已验证的完整提交创建 `vX.Y.Z` Tag 并发布 GitHub Release；终端用户执行 `agent-autoloop update` 即拉取该 Release 并自动重启本机服务（系统级 `systemd` 单元除外，需按提示手动 `sudo systemctl restart agent-autoloop`）。
3. **回滚与数据保护**：
   - 升级前或日常巡检可执行 `agent-autoloop backup [目录]` 在线热备 `hub.db` 与 `master.key`。
   - 若新版本异常，先停本机服务，用 `agent-autoloop restore <备份目录>` 恢复数据（或重装指定旧版 Release 制品），再重新启动服务。

## 4. 常用只读巡检命令

```bash
# 1. 本地查看当前改动在 CI 会命中哪一档（模拟 pull_request 对比上一提交）
GITHUB_EVENT_NAME=pull_request sh scripts/ci-scope.sh

# 2. 查看本机正在运行的中台健康、在线 Worker、待答卡片及今日/7日 Token 消耗
agent-autoloop doctor
agent-autoloop status

# 3. 追查最近完成的轮次、某一轮的完整触发链，或哪条规则在高频复查耗 Token
agent-autoloop runs
agent-autoloop why <轮次编号>
agent-autoloop wakeups

# 4. 查看中台运行日志（按操作系统）
tail -n 50 ~/.agent-autoloop/logs/up.log                  # macOS
journalctl --user -u agent-autoloop -n 50 --no-pager      # Linux
```
