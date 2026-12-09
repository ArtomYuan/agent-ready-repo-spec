# 采用记录：agent-ready-repo-spec

> 本仓库对自己采用的这套规范的一次性决定与现状，按
> [templates/adoption.md.tmpl](../templates/adoption.md.tmpl) 的骨架填。
> 规则见 [`adoption/record`](../spec/rules/adoption/record.md)：没有这份记录，
> 「本仓库符合 agent-ready-repo-spec」只是一句口头承诺。

- **specVersion**：5.0.2
- **采用日期**：2026-11-16
- **记录创建**：2026-12-09。此前以 ADR-0004 + ADR-0003 充当记录，两份 ADR 都不含
  `specVersion`、目标档位、逐项落点与复审日期，不满足 `adoption/record` 的必含字段。
- **决策人**：@ArtomYuan
- **目标等级**：**L2**（L2 隐含 L0 + L1，**不含 L3**）

## 决定与落点

| # | 决定 | 选择 | 落点（缺了就不算采用） |
|---|---|---|---|
| 1 | 目标等级 | L2 | 本文件；每次 `specVersion` 变更后按 [spec/rules/README.md](../spec/rules/README.md) 复核 |
| 2 | PR 门禁 | 必须 PR + 1 个人工批准，批准后再推需重批 | ruleset `main` 的 `pull_request`（`required_approving_review_count: 1`、`dismiss_stale_reviews_on_push: true`） |
| 3 | 管理员是否可绕过 | 不允许 | ruleset 无 `bypass_actors` |
| 4 | 必需检查 | `链接检查`、`双语配对` | ruleset `required_status_checks` + [.github/workflows/docs.yml](../.github/workflows/docs.yml) 的 job 名 |
| 5 | 合并方式 | 只允许 squash | ruleset `allowed_merge_methods: ["squash"]` |
| 6 | 提交规范 | 只写文档约定，无 commitlint | [AGENTS.md](../AGENTS.md)「提交与 PR」；`governance/commit-lint-carrier`（L2 · may）记为未采用 |
| 7 | agent 归属 | 保留 bot 提交与 `Co-authored-by` trailer | 提交历史本身（`governance/commit-attribution`） |
| 8 | agent 指令形态 | 单根 `AGENTS.md` | [AGENTS.md](../AGENTS.md) |
| 9 | 权限基线 / hooks / skill | 不使用（本库没有 agent 工具配置文件） | 见「不适用」一节 |
| 10 | 硬约束形态 | 只写文档，不加门禁脚本 | [ADR-0009](adr/0009-spec-only-no-tooling.md) |
| 11 | 文档集 | README、LICENSE、SECURITY（双语）、CHANGELOG、ADR、CODE_OF_CONDUCT、PR / Issue 模板 | 对应文件本身 |
| 12 | 本地日志 | `.local/devlog/<YYYY-MM-DD>.md`，被 `.gitignore` 忽略 | [.gitignore](../.gitignore) 的 `.local/` |

## 未满足（欠账，计入偏离）

> 前提成立、但本库没做到。按 [spec/README.md](../spec/README.md)「符合性声明」条件 2，
> 每一条都要有书面理由；理由落在这里，不落在聊天记录里。

- **`settings/ci-exists`（旧 `R005`，L0 · should）**
  理由：本库是纯文档库，没有可 lint / test 的代码；`docs.yml` 只校验文档自身（链接、双语配对）。
  代价：CI 确实"有东西会红"，但不满足判据字面要求的「至少跑 lint 与 test」。
  恢复路径：加一个 markdown lint job 即可满足；规则页已自曝
  （[settings/ci.md](../spec/rules/settings/ci.md)）。
- **`documents/pr-template`（旧 `R012`，L1 · should）**
  理由：模板按本库原有的「四段」写，5.0.0 收紧 R012（补「理由」「影响面」）时没有回头同步。
  代价：`.github/PULL_REQUEST_TEMPLATE.md` 缺这两节。
  恢复路径：补两节即可，改动量小于十行。
- **`release/moving-tags`（旧 `R067`，L2 · should）**
  理由：2.0.0 重锚 `v1.4.0` 时只记了结论，没有把「旧 SHA / 新 SHA / 原因」放进同一条记录。
  代价：留痕散在 CHANGELOG、ADR 与 Release 三处，无法一处核对。
  恢复路径：在 `CHANGELOG.md` 的 1.5.0 节补一条完整留痕。
- **`governance/commit-identity`（L2 · should）**
  理由：3.2.0 新增该条目，本库当时没有回头补 `AGENTS.md`。
  代价：提交身份约定只体现在提交历史与 CI 的实际行为里，不在文档里。
  恢复路径：在 `AGENTS.md`「硬约定」补三行（bot 身份、人类署名、合并方式）。

## 不适用（前提不成立，不计入偏离）

> 条件式判据写成「若你的工具存在 X」。本库不使用任何 agent 工具的共享配置文件、hooks 或 skills，
> 这些条目的前提不成立。

- `layout/tool-settings`（旧 `R024`）：没有共享工具配置文件可提交。
- `agent-config/permissions-deny`（旧 `R026`）：没有权限声明可写 `deny` 清单。
- `agent-config/hook-scripts`（旧 `R034`）：没有 hooks。
- `agent-config/skill-metadata`（旧 `R035`）：没有 skill 文件。
- `agent-config/gate-hook`（旧 `R040`）：没有门禁 hook。
- `agent-config/instructions-single`（旧 `R046`）：没有平台级指令文件可去重。
- `layout/assets-location`（旧 `R047`）：没有跨工具 agent 资产需要放置。

`layout/ignore-agent-personal`（旧 `R036`）前提成立且已满足：`.gitignore` 排除了常见个人覆盖文件。

## 超出目标档位（L3，不计入本次符合性）

- `governance/owner`（旧 `R044`）：需要独立 owner 且开启 Code Owners 评审；本库是单人仓库，
  ruleset 的 `require_code_owner_review` 为 `false`。
- `writing/untrusted-inputs`（旧 `R045`）：`AGENTS.md` 尚无「不可信输入」节。
- 其余 L3 条目（含 `may`）：不影响 L2 符合性。

## 排期与复审

- **复审时间**：2027-01-31
- **触发复审的条件**：`specVersion` 升级、出现第二位维护者、开始接受外部 PR、引入 agent 自动提交
- **破窗流程**：临时关闭保护需要 admin 令牌，每次都在 PR 里记「谁、何时、为什么、恢复了什么」；
  不允许长期保留 bypass 列表来"顺手绕过"

## 设置

| 设置 | 值 | 谁能改 |
|---|---|---|
| 合并方式 | 只允许 squash | @ArtomYuan |
| 必需检查 | `链接检查`、`双语配对` | @ArtomYuan |
| 管理员绕过 | 不允许 | @ArtomYuan |
| Actions 默认权限 | 只读（workflow 顶部 `permissions: contents: read`） | @ArtomYuan |
| Code Owners 评审 | 未开启 | @ArtomYuan |

## 备注

- 平台设置（ruleset、必需检查、Actions 权限）本规范不提供检查器，只能靠本记录 + 人工回读 API 核对
  （[ADR-0009](adr/0009-spec-only-no-tooling.md)）。
- 本文件补自 2026-12-08 的审计：那次审计把「用 ADR 充当采用记录」列为不符合
  `adoption/record`，因为两份 ADR 缺 `specVersion`、目标档位、逐项落点与复审日期。
