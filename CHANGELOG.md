# Changelog

本文件记录**读者可感知的变化**：规则的增删与判据变化、章节与模板的结构变化。
格式遵循 [Keep a Changelog](https://keepachangelog.com/)，版本号遵循 [SemVer](https://semver.org/)。
更细的过程（谁在什么时候改了什么）看 `git log` 与 `docs/adr/`。

## [Unreleased]

## [5.1.1] - 2026-12-09

`5.1.0 → 5.1.1`：把「每一条都是结构性判据」改成三档判定，并给两条 `must` 补上识别方式。判据句未动 → **patch**。

### Fixed —— 判定方式的说法，与两条 must 的可判定性

- `spec/README.md`「判定靠什么」：改为**结构 / 半结构 / 判断**三档（21 / 29 / 7），并列出判断档 7 条的「看什么」。
  原文「清单里的每一条都是结构性判据」与实测不符：能只靠文件系统回答的是 21 条。
- `spec/rules/layout/agent-files.md`：给 `no-personal-overrides`（旧 `R025`）与 `ignore-agent-personal`（旧 `R036`）
  补「个人覆盖文件是哪些」的定义与两条命令（`git ls-files | grep -i '\.local'`、`git check-ignore -v`）。
  这两条是 `must` 里仅有的非结构档，此前识别方式只在自称会过期的附录里。
- `spec/agent-playbook.md §2`、`spec/audit-prompt.md`：审计按三档给证据——结构档看文件、半结构档贴命令输出、
  判断档按「看什么」写理由；写不出理由记「待确认」。

## [5.1.0] - 2026-12-09

`5.0.2 → 5.1.0`：新增两节文档章节，判据一字未改 → **minor**。

### Added —— 两处覆盖缺口补上章节

- `guide/03` §2「不可信输入（提示注入）」：`writing/untrusted-inputs`（旧 `R045`）此前只有判据与承载页，
  指南侧没有对应章节，承载页那句「讲解见 guide/03」是死指向。中英同步新增。
- `guide/05` §1.3「提交身份」：`governance/commit-identity`（3.2.0 起）在 `AGENTS.md` 里没有落点，补齐三行约定
  （bot 身份 / 人类署名 / PR + squash），并补一章解释。
- `templates/AGENTS.md.tmpl` 同步「不可信输入」节；`spec/mechanism-map.md` 补 attribution、内置指令开关、
  指针语法、hook 退出码四行，消掉正文里的悬空指针。

### Fixed —— 审计收尾

- 两个 PR 模板的自检清单从 6 条收到 5 条；`spec/rules/writing/pr-template.md` 的实测表改成改后数据；
  本库模板补「为什么」「影响面」两节（`documents/pr-template` / 旧 `R012`）。
- `guide/07` 英文 bypass 行的因果修正；`guide/02` 形态数、`guide/06` 标题与「两类 / 三类」、`guide/00` 的「七组」
  等双语与计数漂移。
- `spec/rules/release/artifact.md` 对 `v1.4.0` 的表述改为「从未移动、决定不重钉」。
- `.github/ISSUE_TEMPLATE/feature.yml` 删掉已随 ADR-0009 消失的 `check.kind`；`examples/small-repo/AGENTS.md`
  补「Commands」「Never」两节。

## [5.0.2] - 2026-12-05

`5.0.1 → 5.0.2`：把「先定档位」提到流程第一步。判据未改 → **patch**。

### Fixed —— 档位定义被放在比对之后

实测（2026-12-04，某个仓库首次接入）：agent 拿到 57 条就开始改 CI、写"验收范围收窄到某项"，
而目标档位从未被定义过——它改的是别的档位的要求，收窄的也是自己臆想出来的范围。

根因有两处：`guide/00 §4` 把「定目标等级」排在「对着清单过一遍」之后；`rules/README.md` 顶部完全不提档位，
从索引进入的人会以为 57 条都要满足。

- `spec/rules/README.md`：顶部加「比对之前先定目标档位」的提示——只有 `档位 ≤ 目标档位` 的条目才算判据；
  **档位没定之前，这张表只用来盘点，不用来动手**。
- `guide/00 §4`（中英两版）：五步的第 1 步改为「先定目标档位」，第 2 步「过清单」限定为目标档位内的条目。
- `README.zh-CN.md` / `README.md` 的可粘贴提示词：新增**硬顺序**——档位确认前只做只读盘点，
  不改文件、不改设置、不提交；盘点结果按档位分组标注。
- `spec/audit-prompt.md`：把这条教训写进「为什么这么写」，一句话版也加上同样的约束。

## [5.0.1] - 2026-12-03

`5.0.0 → 5.0.1`：修正三处把 **L3** 条目当成 L2 欠账的表述。判据一字未改 → **patch**；但下游若曾按旧文本把 `governance/owner` 计入偏离，需复核一次。

### Fixed —— 档位与偏离清单的错配

`governance/owner`（旧 `R044`）是 **L3** 判据，本库目标 **L2**。`spec/README.md` 写明「L2 隐含 L0+L1」——不含 L3，所以这条对本库**不构成偏离**。三处正文此前把它写成"本库不合格"，把一条永远不必满足的判据记成了欠账：

- `spec/rules/governance/ownership.md`：「本库现状：这条不合格」→ 改为「这条是 L3，本库目标 L2」；实测表格保留（它是"若升 L3 会先差在哪"的依据），恢复路径第 5 步加上档位区分——**目标是 L2 时不必写偏离**。
- `spec/rules/documents/collaboration.md`：「本库长期不合格的那一条」→ 改为「长期不满足，但它是 L3、本库 L2 不计入符合性」。
- `spec/rules/adoption/record.md`：`strix-hybrid` 的案例曾把 `governance/owner` 说成"真欠账"——那是**第三种错法**（档位没对齐，清单凭空多一条）。改为把该错法本身记进案例。

**影响**：目标 L2 的仓库不再需要为 `governance/owner` 写书面理由；目标 L3 的仓库仍需要，且它确实是单人仓库最难满足的一条。

## [5.0.0] - 2026-12-02

`4.0.0 → 5.0.0`：第二批 5 条判据句补上内容要求，判定结果变严 → **major**。

### Changed —— 判据句补全被压缩掉的实质约束（第二批五条）

第一批（4.0.0）修了三条，这批修剩下的五条：判据句只说"存在"，而「怎么做」有内容要求——于是空文件、空模板、只打印一行的 workflow 都能过。

- `documents/codeowners`（旧 `R011`）：补**覆盖范围**（AGENTS.md、`.github/workflows/`、关键业务目录）。只写一行 `*` 或只覆盖无关目录时，指派的还是同一个人。
- `documents/pr-template`（旧 `R012`）：补**内容五项**（改动、理由、影响面、验证输出、自检清单）。空模板拿不到任何结构化信息。
- `documents/security`（旧 `R020`）：补**三要素**（支持版本、私密上报通道、响应时限）。一句"有问题发邮件"无法让报告者知道发给谁、多久有回应。
- `settings/ci-exists`（旧 `R005`）：补**至少跑 lint 与 test**。只打印一行日志的 workflow 是绿色的装饰，不是可拒绝 agent 的依据。
- `release/version-bump-why`（旧 `R070`）：补**落点比 PR 描述活得久**。写在 PR 描述里等于没写——PR 会被 squash 掉。

**影响**：五条变严后，空模板、空 CODEOWNERS、装饰性 workflow、只写一句的 SECURITY.md、以及只在 PR 描述里写升号理由的仓库，会从"满足"变"未满足"。

至此 57 条判据句与「怎么做」的实质约束已对齐；上一轮审计发现的 8 处压缩全部处理完毕。

## [4.0.0] - 2026-12-02

`3.3.2 → 4.0.0`：三条判据句补上被压缩掉的实质约束，判定结果变严 → **major**（原本合格的做法现在不合格，见 [spec/README.md](spec/README.md)「版本策略」"收紧判据 → major"）。

### Changed —— 判据句补全被压缩掉的实质约束（第一批三条）

判据句（条目 H3 与索引「判据」列）此前只写了"怎么做"里的一部分约束，于是照着判据句审计的人会漏判。这一批修三条，全部有真实误判：

- `settings/main-protection`（旧 `R060`）：判据句补 **≥1 人工批准**。原文只写"必须 PR"，而"怎么做"一直要求 `≥1 人工批准`。实测 `ArtomYuan/strix-hybrid` 的 ruleset 是 `required_approving_review_count: 0`，bot 开完 PR 自己 squash 合并，人类完全不在链上——审计会话按判据句判为"满足"。
- `adoption/record`（旧 `R063`）：判据句补**必含字段**（`specVersion`、目标档位、逐项落点、未满足/不适用项、复审日期）。原文只写"存在于被管理的那个仓库内"，一份只写"我们采用了"的文件也能过。
- `governance/owner`（旧 `R044`）：判据句补**必须开启 Code Owners 评审要求**。原文只写"有独立 owner"，而"怎么做"明说"不开 `Require review from Code Owners`，`CODEOWNERS` 只是一份索引，不指派任何人"。

同批发现但**未改**的 5 条（存在性判据缺内容要求）：`documents/codeowners`、`documents/pr-template`、`documents/security`、`settings/ci-exists`、`release/version-bump-why`——留待第二批。

**影响**：这三条变严后，`required_approving_review_count: 0`、采用记录缺字段、开了 CODEOWNERS 却未开评审要求的仓库，会从"满足"变"未满足"。受影响仓库需在采用记录里补书面理由，或改设置。

## [3.3.2] - 2026-12-02

`3.3.1 → 3.3.2`：判据未变 → **patch**。同版收进两处载体与流程修正：采用记录把「未满足」与「不适用」分开记、一个 PR 一个分支的分支卫生规则。

### Changed —— 采用记录把「未满足」与「不适用」分开记

- `adoption/record`：新增一节「未满足 ≠ 不适用」——三分法（已满足 / 未满足 / 不适用）、每类的记录要求、为什么必须分开（声明里的偏离数字要能被读者核对）。必含项由「未采用项及理由」改为「未满足项及理由、不适用项及前提」。
- `templates/adoption.md.tmpl`：在「未采用」之后新增「不适用」一节，带提示语（条件式判据前提不成立，不计入偏离，但须写清哪条前提）。
- `spec/README.md`：符合性声明条件 2 补一句——前提不成立的「不适用」项不计入，但须写清前提。
- 动因（实测）：`ArtomYuan/strix-hybrid` 的声明写"两处未满足"，未采用清单里实际四条 `should`——一条真欠账（`governance/owner`）漏在声明外，三条前提不成立（无 workflows、无仓内工具配置）却与欠账混在一节。

### Changed —— 一个 PR 一个分支，合并后名字作废

- `AGENTS.md`「提交与 PR」：分支规则补三条——`<slug>` 描述内容、**一个 PR 一个分支且合并后该名字作废**、开分支前用 `git ls-remote --heads origin <名>` 查重（并注明合并后分支已删、查重只防未合并的撞名，不复用靠纪律）。
- `templates/PULL_REQUEST_TEMPLATE.md.tmpl` 与本库 `.github/PULL_REQUEST_TEMPLATE.md` 的自检清单各加一条：这是一个新分支吗？
- 动因（实测）：`docs/readme-audit-prompt` 在 PR #46 合并后一分钟被复用重建，导致 PR #47 又要一次批准。
- 判据未变，`specVersion` 不动。

## [3.3.1] - 2026-12-01

`3.3.0 → 3.3.1`：只改讲解与落点约定，判据不变 → **patch**。

### Changed —— 本地日志改成「目录 / 日期」结构

- 本地日志路径从 `.local/DEVLOG.md` 改为 **`.local/devlog/<YYYY-MM-DD>.md`**：按日期分文件，避免单文件无限增长，也避免同一件事被记两遍（实测：两个会话各自建了一份 devlog）。忽略规则按目录写：`.local/`。
- 同步 `documents/environment-independent` 的怎么做、`guide/06 §0`（中英）、`spec/agent-playbook.md`、`templates/adoption.md.tmpl`。

## [3.3.0] - 2026-12-01

`3.2.0 → 3.3.0`：新增第 57 条规则 → **minor**（按 [spec/README.md](spec/README.md)「版本策略」新增条目同档处理）；判据只增不收紧。

### Added —— 记录边界：环境现场不进库（specVersion → 3.3.0）

- 新增 `documents/environment-independent`（L2 · should，无旧号）：仓库文档只写与环境无关的陈述（换机器、换数据、换账号、换时间仍成立）；环境现场（容量、路径、版本、账号、时间）归本地日志 `.local/DEVLOG.md`（被忽略）。可复现的坑允许进库，但须写成「前提 + 事实 + 怎么验证」。反例：`ArtomYuan/strix-hybrid` 把 `/home/<user>/source/...` 绝对路径与"这台装不下 265.8 GB"写进 docs。
- `guide/06 §0`：变化速度表补「本地现场 → 不进库」一行；`guide/02`：会议记录与临时笔记改落本地日志（中英同步）。
- `spec/agent-playbook.md`：新增「记录的默认落点」；`templates/adoption.md.tmpl`：决定表加第 11 行「本地日志（不进库）」。
- 索引：L2 段 20 → 21 条、合计 56 → 57 条；`specVersion` → **3.3.0**。
## [3.2.0] - 2026-11-30

`3.1.0 → 3.2.0`：新增一条 `should` 规则（第 56 条）→ **minor**（按 [spec/README.md](spec/README.md)「版本策略」新增条目同档处理）；同版收进两处讲解性改动，判据未收紧。

### Added —— 提交身份约定成为第 56 条规则（specVersion → 3.2.0）

- 新增 `governance/commit-identity`（L2 · should，无旧号）：`AGENTS.md` 里写明提交身份约定——bot 身份、人类署名（`Co-authored-by`）、合并方式（PR + squash）。为什么：没有这一行，agent 会用自带的本地身份提交，不可审计、权限不可回收；真实反例 `ArtomYuan/strix-hybrid` 2026-11-12/13 的 4 个提交。
- `governance/commits.md`：条目表由四条变五条；新增条目小节；「提交身份」讲解节标出对应判据。
- 索引：L2 段 19 → 20 条、合计 55 → 56 条；`specVersion` → **3.2.0**（索引、`spec/README.md`、`agent-playbook.md` 示例、issue 模板占位符、README 计数同步）。

### Added —— 提交身份与归属线索分开写

- `governance/commits.md` 新增一节「提交身份：bot 提交、人类署名、agent 不自带身份」：author/committer 由 bot 账号承担、人类走 `Co-authored-by`、模型署名按工具自带决定是否保留；三条硬约束——agent 的本地身份不得直推主干、bot 邮箱用 bot 用户 ID（非 App ID）、合并走 PR + squash 后 committer 为托管平台。附真实反例（`ArtomYuan/strix-hybrid` 2026-11-12/13 的 4 个提交：author 是人类、committer 是本地 agent 身份）。
- `spec/mechanism-map.md` 补「提交身份」「人类归属 trailer」两行，快照日期更新到 2026-11-29。
- 判据不变（`governance/commit-attribution` 原文未动），`specVersion` 不动。

### Changed —— 审计提示词正文搬进 README「怎么用」

- 可粘贴的提示词正文原来只在 `spec/audit-prompt.md`，README 第 4 步只有一个链接；现在 README 中英各内嵌完整正文
  （英文 [README.md](README.md) / 中文 [README.zh-CN.md](README.zh-CN.md)），`spec/audit-prompt.md` 退为边界说明 + 一句话版 + 已知限制。
  判据不变，`specVersion` 不动。

## [3.1.0] - 2026-11-29

`3.0.0 → 3.1.0`：新增 `spec/audit-prompt.md`（新增文档章节 → **minor**，按 [spec/README.md](spec/README.md)「版本策略」）；判据零变化。

### Added —— 一句话审计（把 55 条判据审到一个仓库上）

- **`spec/audit-prompt.md`**：可直接整段发给 agent 的审计指令块。先读索引 / `agent-playbook.md` / `spec/README.md` /
  `mechanism-map.md`，判据以承载页「条目」小节为准（索引只导航、ID 不等于路径）；逐条四态判定
  （符合 / 不符合 / 不适用 / 待确认）并给证据；输出档位菜单、事实清单（已有 / 建议补 / 跳过 + 理由）与调整项表格。
  **不评分、不替主人声明**——四个符合性条件与采用记录模板只给不签。文件底部附一句话版。
- README「怎么用」与 `docs/index.md` 各加入口一行；`spec/README.md` 的内容分工补上这个文件。

### Changed —— 不给等级 ≠ 不给菜单

- `spec/agent-playbook.md §2`：原句只写「不要给分数，不要给等级」，读者与 agent 都拿不到"有哪些档位可选"。
  补一句：把四个成熟阶段摆出来让他选，没选之前事实清单每条标清档位与级别——
  **菜单、级别、声明条件是信息（必须给）；分数、档位、声明是结论（不替主人下）**。

### Fixed

- `spec/rules/README.md` 的 `specVersion` 声明残留 `2.0.0`（3.0.0 切版漏更该行），改为 `3.0.0` 后再同步到 `3.1.0`。

## [3.0.0] - 2026-11-28

`2.0.0 → 3.0.0`：6 条规则 ID 改名（承载页与判据句随之更新）——按 [spec/README.md](spec/README.md)
「版本策略」"改规则 ID / 改规则文件路径 → major"，属 **major**；判定结果逐条不变（无新增、删除或收紧）。

### Changed —— 规范正文**零工具名**（specVersion → 3.0.0）

- **ADR-0014**：规范正文（`spec/`、`guide/`、`templates/`、根文件）不再出现任何 agent 工具品牌名
  与其专属文件名；判据改用通用术语（工具专属指令文件、平台级指令文件、工具专属资产目录、
  共享工具配置文件、个人覆盖文件、门禁 hook、机器本地记忆、会话署名 trailer、分层机制）。
  动因：实测各工具提及权重 294/32/23/4/0——用 Gemini CLI 或 DeepSeek Harness 的读者
  在指令面清单里找不到自己。
- **新增附录 `spec/mechanism-map.md`**：通用术语 ↔ 具体文件名的对照表。它**不是规范**——
  不承载判据、不参与符合性声明、允许过期；工具名只允许出现在它与 `docs/evidence/`。
- **ID 改名**（旧号 `R0xx` 映射不变，永不复用）：`agent-config/claude-md-thin`→`adapter-thin`、
  `agent-config/copilot-instructions`→`instructions-single`、`agent-config/hook-exit-2`→`gate-hook`、
  `agent-config/hooks-scripts`→`hook-scripts`、`layout/claude-settings`→`tool-settings`、
  `layout/no-settings-local`→`no-personal-overrides`。
- **判定结果不变**：条件式从"若你用某工具"改为"若你的工具存在 X"——存在即适用、不存在即不适用，
  同一仓库改写前后的合格/不合格结论一致。
- 豁免（历史与证据不改写）：`docs/adr/`、`docs/evidence/`、CHANGELOG 既有节、仓库名与同词不同义、
  `.gitignore` 的忽略模式（防御性配置，模式必须具体）。
- 指向厂商文档的外链（12 处）改指本库证据摘录与机制对照表——上游 URL 仍原样记录在
  `docs/evidence/` 与附录出处节，读者路径不断。

## [2.0.0] - 2026-11-24

`1.5.0 → 2.0.0`：规则 ID 从号段 `R0xx` 换成 `板块/主题`、判据正文从一张大表迁到 22 篇主题文档——
按 [spec/README.md](spec/README.md)「版本策略」"改规则 ID / 改板块划分 / 改规则文件路径 → major"，
属 **major**；`1.6.0`（`R064`–`R070`）从未单独发布，随本版一并落地。

### Added —— 发布物本身也要有判据（`R064`–`R070`，specVersion → 1.6.0，最终并入 2.0.0）

- 清单新增 7 条：`R064` 每个发布版本都要有 tag **和** Release 页、且锚在发布提交上；
  `R065` Release 正文四节（升级注意 / 新增·变更·修复 / 已知问题 / 校验）；
  `R066` 发布物里不写会失效的计数和状态句；`R067` 移动 tag 要留痕、优先发更正版本；
  `R068`（L3）废弃 tag 标 *Superseded* 不删；`R069`（L3）规范类项目要在「已知问题」里列出自己不合格的条目；
  `R070` 版本号变更要写明**升了哪一位、为什么**。
  条目数 **48 → 55**，`specVersion` **1.5.0 → 1.6.0**（全是新增 `should` / `may`，按版本策略属 minor）。
- `R070` 的动机很具体：本库的 SemVer 策略写在 `spec/README.md`「版本策略」里，**清单引用数是 0**——
  读者看到 `1.5.0 → 1.6.0` 无法判断升对没有，因为"这批改动属于哪一类"只活在会沉进历史的 PR 描述里。
  本条自身就是它的第一次执行。
- 其中 4 条**不是新发明**——`guide/06 §2` 早就把"什么时候发、Release 怎么写"写完了，而它在清单里的
  规则 ID 引用数是 **0**。与 [ADR-0011](docs/adr/0011-github-management-rules.md) 是同一种漂移，
  而且更尴尬：发布是**不读那一章的人也会做的事**。
- `R067` / `R068` 是真新写的：本库正要把 `v1.4.0` 切到真正的 1.4.0 提交，而 §2 的表只说了"tag 永不改"，
  没说真要改时怎么办——移动 tag 是对所有钉住它的人毁约，且损坏隐形（他们的构建变了，手上没有 diff 可读）。
- `guide/06`（中英）新增 §2.5「tag 能不能移动」与 §2.3 的"两类不要写的文字"；附录各补 6 行导航。
- 新增 [ADR-0012](docs/adr/0012-release-notes-spec.md)：为什么发布物要进清单，以及被否掉的四个方案。
- `CONTRIBUTING.md` 新增「发布」一节：只放顺序，判据指向清单。
- 同步的可变声明：`README` / `README.zh-CN` / `AGENTS.md` 的条目数、`spec/README.md` 的当前版本与
  符合性声明示例、`spec/agent-playbook.md` 的示例、`.github/ISSUE_TEMPLATE/bug.yml` 的占位版本。

### Changed —— 仓库元数据改完了（不在 diff 里）

- **About 描述换成英文**：`What an agent-ready GitHub repo should look like: a spec (L0–L3), an eight-chapter
  guide, and templates. Documentation only — no checker, no executables.`
  原来的中文描述还挂着"体检器"——那是 ADR-0009 删掉的东西。第一版里有 `48 rules`，已删：
  条数随版本变化，写死它等于再埋一颗本库正在拆的雷。
- **topics 从 8 个删到 4 个**：去掉 `powershell` / `code-quality` / `developer-tools`（本库既没有 PowerShell，
  也不做代码质量检查），另去掉 `claude-code`——AGENTS.md 的禁区写着"不默认读者的 agent 工具"，
  挂某个具体工具的 topic 等于替它背书。保留 `agent-governance` `agents-md` `ai-agents` `repository-spec`。
- **顺手记一条 API 陷阱**：`PATCH /repos` 会**静默忽略** `topics` 字段——返回 200、`description` 生效、
  `topics` 一个没变、没有任何报错。改 topics 必须走 `PUT /repos/{owner}/{repo}/topics`（字段名是 `names`）。
  与 `POST /pulls` 静默忽略 `assignees` 同一类：**GitHub 回 2xx 不代表你传的字段都生效了。**

### Fixed —— 把"这一步改不了"的真正原因写对

- `CHANGELOG.md` 1.5.0 节里那句"GitHub App 没有 Repository **metadata** 权限，`PATCH /repos` 返回 **422**，
  这一步改不了"**三处都不对**：改描述需要的是 `administration`，不是 `metadata`（后者一直是 `read`）；
  实际报错是 `403 Resource not accessible by integration`；真正原因是 **installation 没批准 App 新申请的权限**，
  而不是 App 没申请。已就地改正——改的是已发布节里的**状态句**，不是变更事实本身。
- 新增证据 [`docs/evidence/2026-11-18-github-app-permission-propagation.md`](docs/evidence/2026-11-18-github-app-permission-propagation.md)：
  App **申请**的权限 / installation **批准**的权限 / token **实际拿到**的权限，三处逐一回读——
  `administration` 只在第一处出现。批准之前重签 token 无效。
- `guide/05`（中英）自锁附录第 3 条补上这个陷阱：**判断 token 有没有某项权限，看 `token.permissions`
  里有没有那个 key，别看 App 设置页的勾选。**

### Fixed —— 昨天写下的条数今天就过期了

- `docs/adr/0008`：两条出路里的"给 `spec/checklist.md`（**37 条**）出英文版"与"这张 **37 行**大表"改成
  不写死条数的说法。这段是 #34 昨天合进去的，#35 把条目加到 48 条之后**当天就变成假话**——
  正是这个库一直在修的那类"事实腐烂"，只不过这次修的是它自己刚写下的。
- `docs/adr/0011`：背景句补上版本锚点，"把 **1.4.0 的** 37 条摊开数一遍"。
  同文件里"37 → 48"那两处是对的（本来就在描述这次跃迁），不动。

### Changed —— 规则按板块分**主题文档**，ID 换成 `板块/主题`（**2.0.0**）

- `spec/checklist.md`（55 行一张表）拆到 **`spec/rules/<板块>/`**，按 8 个板块分目录，
  与 `guide/00`–`07` 一一对应；板块内按话题成篇，一条规则是一节；`spec/rules/README.md` 变成索引
  （按 L0/L1/L2/L3 分四节，一行一条：旧号 · ID · 级别 · 判据 · 链接）。
- **规范名 = `板块/主题`**：`release/moving-tags`。ID 不编码到文件名——一个板块下是若干**主题文档**，
  一条规则是其中一节；**55 条收在 22 篇**：`release/` 3 篇 · `documents/` 3 篇 · `layout/` 3 篇 ·
  `writing/` 4 篇 · `agent-config/` 3 篇 · `governance/` 3 篇 · `settings/` 2 篇 · `adoption/` 1 篇。
  旧号 `R0xx` **永久保留**为索引第一列，历史引用零改动。
- 每篇主题文档的形状固定：一句话 → 话题正文（判断表、模板、反例）→「条目」小节逐条列
  `为什么` / `怎么做` →「相关」指回对应章节。这是"有章节没条目"那个病
  （ADR-0011 / ADR-0012 / `release/version-bump-why` 三次发作）的结构解。
- 决策、代价与回退见 [ADR-0013](docs/adr/0013-rules-by-domain.md)。
- 全库活文件（`guide/` 16 个章节文件及 README、SECURITY、模板等）里的 `spec/checklist.md` 引用
  全部重定向到 `spec/rules/README.md` 与对应承载页；历史叙述（ADR、旧 CHANGELOG 节）里的旧路径**刻意不改**。

### Added —— 版本策略补上"改 ID / 改路径算哪一档"

- `spec/README.md`「版本策略」新增四条：**改规则 ID、改板块划分、改规则文件路径 → major**；
  **改判据措辞但不改判定结果 → patch**；**删条目、废弃条目 → major**；**新增板块、新增文档章节 → minor**。
  前两条是 2.0.0 升号的直接依据，后两条是 2026-11-23 全量审计时补齐、与 `release/version.md`
  的 8 行判断表对齐的。此前策略只覆盖"新增 should/may"和"收紧判据"，
  对换 ID 这件事**没有任何判据**——与 `release/moving-tags` 之前"要移动 tag 却没规则"、
  `release/version-bump-why` 之前"要升号却没规则"是同一种缺口第四次发作。

### Fixed —— 2026-11-23 全量审计修正（6 处 blocker + 约 30 处 fix）

- 事实修正：`ownership.md` 的 credentials 命中改 **0 命中**（该文件已并入本页）；
  `surfaces.md` 的"清单里零条"改"1.5.0 才补上 `R046`"；`artifact.md` 引用的"2.0.0 已知问题"
  （尚不存在）改指 CHANGELOG 1.5.0 重锚记录；`branch-protection.md` 三处"锁过一次"改"两次"
  （ADR-0010 原文）；`R044` 自曝出处统一改指 guide/00 §6 与 CHANGELOG 1.5.0 节；
  `agents-md.md`"样本里唯一超 200 行"限定为已记行数。
- 实测数字：git 统计分母 58→59（截至 `06fe228`，并写明稳定口径 `main` 21/44）；作者邮箱大写变体
  14→15 并标注字段口径；`AGENTS.md` 106 行 / 8281 字节；PR 模板 tmpl 33 行；installation 批准权限
  14→15 项；自审 PR 字符数按 `#3`→`#6` 升序列出。
- 规则对齐：`release/moving-tags` 怎么做补第三路径（正确锚是错锚祖先→超集，发更正版本是倒退，
  直接记录偏差）；`templates/adoption.md.tmpl` 补「设置」节（含"谁能改"列，`adoption/record` 与
  guide/07 均已声称模板有此节）；`settings/ci.md` 按 `release/self-noncompliance` 精神自曝本库无 lint/test。
- 链接与指针：4 处链接标签还写着已删除的 `governance/credentials.md`；6 处小节号错位修正；
  2 处链接文字层级；`revertable` 五步第 1 步补"在被 revert 提交的合并点上判"与只读探针；
  #38→#39 的 create→modify 依赖如实入表。
- `.gitignore` 删除体检产物 3 行残留（`/reports/`、`*.spec-report.*`——检查器已随 ADR-0009 删除）。
## [1.5.0] - 2026-11-18

### Fixed —— 扫掉 ADR-0009 的残留引用

- `SECURITY.md` **整篇重写**：原文描述的是已删除的检查器（"检查器是**只读**的"、`rules.json` 里的正则、
  `md-refs-exist`、`-Level 3`、`Test-Path` 只作用于 `-Target`），上报口径也还是"误报 / 漏报 / 引擎本身的执行问题"。
  新口径按"**没有可执行代码，可执行的是文本**"重写：文档被 agent 当作指令执行、模板照抄成假闸门、外部行为漂移。
  影响类型从三种改为四种：**判据错了 / 模板有害 / 引用失效 / 指令注入**。
- `SECURITY.md` 改为英文默认版，新增 `SECURITY.zh-CN.md`（ADR-0008 第 4 条：默认文件名 = 主要读者的语言；
  此前 `SECURITY.md` 是中文单语，英文读者从 README 点进去会掉进另一种语言）。
- `CONTRIBUTING.md`：示例提交信息把 `R042` 写成"检查 `docs/` 下的死链"，与唯一事实源不符（`R042` = AGENTS.md 声明输出语言）。
- `spec/checklist.md`：删掉文件末尾悬挂的 `## 不同级别的差异`（标题下只有一句孤立的话，是旧 README 的残留），
  换成"判完一条之后"——给出三种结论，以及"跳过 + 理由"该落在哪。
- `spec/checklist.md` `R002` 的"怎么改"：从 5 段改为指向 [guide/03 §2](guide/03-文档该怎么写.zh-CN.md) 的八段骨架与
  `templates/AGENTS.md.tmpl`，消除清单与模板之间的段落数漂移。
- `README.md` / `README.zh-CN.md`：证据描述从"十个真实仓库"改为两批按日期存档的采样
  （10 个仓库的文件面 + 12 个仓库的 agent 指令面）。
- `guide/README.{md,zh-CN.md}`："回答六件事"改为八件事并与八章一一对应（07 章此前不在列表里）；
  英文版 `How to read` 里残留的一句中文括注改回英文。

### Added —— 这套规范从此可以被"符合"

- `spec/README.md` 新增「**符合性声明**」一节：声明"本仓库符合 `agent-ready-repo-spec 1.4.0`，目标档位 L2"的
  **四个条件**（全部 `must` 满足 / 每个偏离的 `should` 有书面理由 / 采用记录落在被管理的仓库内 / `may` 不计分），
  并把 `must` / `should` / `may` 对齐到 RFC 2119 的 MUST / SHOULD / MAY。
  在此之前它有规则 ID、有严重度、有 SemVer、有"唯一事实源"，却没有任何一句话回答"**满足什么才算符合**"——
  没有符合性定义的规范只是建议。
- `spec/README.md` 新增「编号」一节：号段按档位预留（`R001`–`R009`=L0、`R010`–`R019`=L1、`R020`–`R029`=L2、
  `R030`–`R049`=L3、`R050` 起=需要看 `git log`）、**永不复用**、新增只往后加。
  `R006`–`R009`、`R017`–`R019`、`R043`–`R049` 不出现是**预留**而不是缺条——
  已用 `git log --all -S` 核对全部历史提交，这些号从未被分配过。
- `spec/checklist.md` 顶部补号段说明与符合性指针；`spec/agent-playbook.md` §2 补"可以替他核对四个条件，但不要替他声明"。
- `AGENTS.md` 补「语言约定」与「命令（唯一权威）」两节：本库此前**自己违反刚发布的 `R042`**（没有语言约定）
  与 `R031`（没有命令一节），而 `docs/adr/0008-bilingual-equal-status.md` 结尾还指向一个当时并不存在的「语言约定」一节。

### Changed —— 级别表不再重复判据

- `spec/README.md` 的四级表去掉"达到它意味着有 README / CONTRIBUTING / …"那一列，只留"这一档在解决什么问题"。
  那一列与 checklist 的严重度**互相矛盾**：把 `R005`（CI，`should`）与 `R010`（CONTRIBUTING，`may`，
  且正文明说"不是 agent 就绪的必要条件"）写成达标条件，又在 L3 写了"可回滚"而清单里没有任何回滚条目。
  它本身就是 `AGENTS.md` 禁止的"第二份规则陈述"。
- `spec/README.md`「规范不覆盖什么」补一条：不替你评"你该到哪一级"。

### Fixed —— 渲染、失效落点与双语漂移

- 修掉 **10 处字面 `` `n `` 转义残留**（`CHANGELOG.md`、`docs/index.md`、`guide/README.md`、`guide/README.zh-CN.md`）：
  列表项与表格行曾被拼进上一行，页面上是乱码。
- `examples/small-repo/CONTRIBUTING.md`、`examples/medium-repo/CONTRIBUTING.md`：删掉 2 个 `0x0C` 控制字符，
  分支名此前渲染成 `eat/<slug>`、`ix/<slug>`。
- `templates/adoption.md.tmpl`、`guide/00`：采用记录的"落点"不再指向已删除的 `spec-check.ps1` / `-Level`。
- `templates/settings.json.tmpl`：deny 补 `Edit(./AGENTS.md)`、`Edit(./CLAUDE.md)`——治理面此前可被 agent 直接改。
- `templates/AGENTS.md.tmpl`：补「语言约定」一节（`R042` 的唯一落点）；`[README.md](README.md)` 改纯文本，不再被判为断链。
- `templates/prompt-github-app-git.md.tmpl`：`iss` 放宽为 App ID / Client ID（官方推荐 Client ID）；`GH_TOKEN` 只对 `gh` 生效；
  bot noreply 邮箱改用 `{{BOT_USER_ID}}`；自检项不再写死"五个检查"。
- `guide/04-Agent怎么用.md`：补回英文版缺失的「7. Sources」整节，中英标题数恢复一致。
- 计数与引用：`README.md` 36→37；`AGENTS.md` 七章→八章；`guide/01` 与
  `docs/evidence/2026-11-17-repo-sampling.md` 的根 `CHANGELOG.md` 比例 4/10→3/10；
  `guide/README` 去掉 `check.kind`、`rules/`、`checker/` 残留引用；`guide/06.zh-CN.md` 第 3 节子编号 2.x→3.x；
  `guide/02.zh-CN.md` 改链中文版 01 章；`bug.yml` 占位版本 1.3.0→1.4.0。
- `guide/05.zh-CN.md`：admin 强制状态改为"已开启"（原句引用的是已被 ADR-0004 取代的 ADR-0003）；
  `guide/07.zh-CN.md`：`bypass_actors` 与 `administration` 权限不再混为一谈。

### Changed —— 口径统一：没有规则引擎，只有文档一致性检查

- `README.md` / `README.zh-CN.md` / `AGENTS.md` / `CONTRIBUTING.md` / `.github/PULL_REQUEST_TEMPLATE.md`：
  "没有 CI 门禁 / 没有 CI 校验 / 不加 workflow 校验"统一改为"**没有规则引擎**，只保留 `docs.yml` 的链接检查与双语配对，
  它们校验文档自身、不校验规则"。
- 理由：旧表述与本库现状矛盾（`docs.yml` 就是必需检查），且会诱导 agent 把 `docs.yml` 当作违规物删掉——
  那正好复现 ADR-0010 的必需检查自锁。ADR-0009 早已留出"平台自带必需检查"的口子，此处只是把口径补齐。
- `guide/00`：中文版"未采用项"改为"对 `checklist.md` 的机器校验 + agent 权限基线"；
  英文版原有的"未采用 approvals ≥ 1"与 `guide/07` §8 记录的 ruleset 冲突，一并修正。
- 两版都补了一行 `CODEOWNERS 目前不生效`（ruleset 未开 `Require review from Code Owners`）——此前只有英文版有。
- `guide/README.{md,.zh-CN.md}`：去掉对已删除目录 `rules/`、`checker/` 的引用。

### Added —— 规则 ↔ 章节 ↔ 证据 三向可追溯

- `spec/checklist.md` 新增「章节索引」：八章各自解释哪些条目、主要证据在哪，并**明写两个不对称**
  （有章节没条目：00 章的采用记录、05/07 章论证的门禁；有条目没章节：`R050`/`R051` 没有正面讲的一节）。
  只做导航、不含判据——判据仍然只有下面那张分级表。
- `guide/01`、`02`、`04`、`05`、`06`、`07` 各补一节「附：本章对应的自查项」（中英共 12 个文件），照 `guide/03` 已有的样式。
  此前八章里**只有 03 章引用了规则 ID（6 个），其余七章引用数为 0**：章节给结论、清单给判据，两边互不认识。
- `guide/05`、`07` 的附录里直写"本章论证的门禁还不是条目，这是覆盖缺口，不是决定不收"。
- `README.md` / `README.zh-CN.md` / `ADR-0008` 新增双语**覆盖范围**的如实声明：
  `guide/` + `README` + `examples/README` + `SECURITY` 双语（`双语配对` 执行的就是这个范围），
  `spec/`（含 `checklist.md`）、`docs/`、`CONTRIBUTING.md`、`CHANGELOG.md`、`AGENTS.md`、`templates/` 仅中文。
  ADR-0008 给出两条出路（缩小声明范围 / 给 `checklist.md` 补英文版）并**不替这个选择背书**。

### Fixed —— 证据口径

- `guide/06`：`ROADMAP*` / `STATUS|PROGRESS|PLAN*` 的 `0/10` 明确限定为**根目录**统计，
  并说明 `microsoft/vscode` 把 roadmap 放在功能目录的反例要解决的是"计划与代码一起腐烂"，不是"该不该有"。
- `guide/01`：`AGENTS.md` 由"已经是主流"改为"已经常见（本次抽样的 10 个头部仓库里 6 个有）"，并注明样本非随机、偏开源大仓。
- `docs/evidence/2026-11-18-agent-docs-sampling.md`：原"原始样本存本机 `_samples/`、不入库"一段换成
  「复现与局限」——固定 commit 链接格式、样本偏向、比例结论必须标样本量、第三方全文不入库。
- `docs/evidence/2026-11-17-protection-probe.md`：加「有效性」一行，说明 4 个旧 context 已被 ADR-0010 取代。

### Changed —— `双语配对` 同时校验中英标题数

- `.github/workflows/docs.yml` 的 `双语配对` job 新增一步：对 `guide/*.md` 全部配对、`README.md`、`examples/README.md`
  比较两侧 `^#{1,6} ` 的计数，不等即报 `::error` 并列出两个数字。
- **job 名未变**（仍是 `双语配对`），因此 ruleset 不需要改动——改名会撞上 ADR-0010 记录的自锁。
- 覆盖的约定：`AGENTS.md`「改内容必须在同一个 PR 内同步两边，只改一侧视为未完成」此前没有任何执行点。

### Changed —— 版本锚点与仓库元数据

- `.gitattributes`：`*.md` / `*.tmpl` / `*.yml` 标 `linguist-documentation`。此前仓库首页语言条显示 **Go Template**
  （`templates/` 下 8 个 `.tmpl` 被 linguist 当成代码），与"纯文档库"的定位互相打脸。
  顺带删掉一条悬挂注释：`# 生成物：在 PR 里折叠` 下面已经没有规则（`spec/RULES.md` 随 ADR-0009 一起删了）。
- **仓库元数据**（不在 diff 里，走 API 改）：About 描述去掉"体检器"（ADR-0009 已删）；
  topics 去掉 `powershell` / `code-quality` / `developer-tools`——本库既没有 PowerShell，也不做代码质量检查。
  **1.5.0 发布时未执行**：`PATCH /repos` 返回 `403 Resource not accessible by integration`——App 申请了 `administration`，
  但 installation 没批准这次扩权，token 里根本没有这个 key。
  **已于 2026-11-18 扩权批准后执行完成**：描述改为英文，topics 另删 `claude-code`（见 `[Unreleased]`）。
  原因与恢复路径见 [证据](docs/evidence/2026-11-18-github-app-permission-propagation.md)。
- **版本锚点**（不在 diff 里，走 API 建，**已完成**）：新增 tag `v1.4.0`（→ `7b66cc3`）与对应 Release；
  给 `v1` 补了 Release 页并标 *Superseded / 请勿使用*。
  此前唯一的 tag 是 `v1` → `d60c3cc`，即**含 `checker/` 与 `action.yml` 的旧树**（ADR-0009 之前的形态）；
  而 `SECURITY.md` 承诺"只对最新 `specVersion` 提供修复"、`spec/README.md` 定了 SemVer 策略，
  却没有任何一个可用的 tag 或 Release 能锚定"最新"是哪一个——下游仓库无法固定引用。

### Added —— 11 条 GitHub 管理面与 agent 治理条目

新增条目全是 `should` / `may`，按版本策略属 **minor**。它们补的是同一个缺口：本库的立意是
"agent 参与 GitHub 开发**或管理**"，但 37 条里约六成在问"文件在不在"，**"管理"这一半只存在于 `guide/07` 的正文里，一条规则都没有**。

**L2（`R060`–`R063`，均 `should`）**

- `R060` `main` 受保护：必须 PR + 必需检查 + 禁止删除与强推，且对 admin 也生效。
- `R061` workflow 显式声明 `permissions`；第三方 Action 固定到 commit SHA。
  ——本库 `docs.yml` 早就这么做并写明理由，却没有条目要求别人也这样：**实践与规则脱节**。
- `R062` agent 使用的凭证为最小权限，且不落盘、不进 remote URL。
- `R063` 采用记录存在于**被管理的那个仓库内**——`guide/00` 的"每个采用必须有落点"从此有了判据。

**L3（`R043`–`R049`）**

- `R043`（`should`）必需检查名与 job 名**逐字一致**，改名走"先加新 job → 改 ruleset → 下个 PR 删旧"。
  ADR-0010 那次 main 锁死的真实事故，从此有条目可挂。
- `R044`（`should`）治理面独立 owner 且 agent 不得自行修改；点明"不开 `Require review from Code Owners`，
  `CODEOWNERS` 就只是一份索引"。
- `R045`（`should`）`AGENTS.md` 声明哪些来源是**不可信输入**，且不得因仓库内容放宽禁区——
  此前本库对提示注入**一个字都没提**。
- `R046`（`may`）若用 Copilot：仓库级指令文件存在且不与 `AGENTS.md` 双写。
  vscode 14.5 KB / deno 12.3 KB / supabase 6.5 KB 的实测证据，此前没有转化成规则。
- `R047`（`may`）跨工具 agent 资产落 `.github/`、工具独占落工具目录，且只有一处事实源。
- `R048`（`may`）PR 层面声明 agent 参与。显式承认 `kubernetes/kubernetes` 的相反做法（禁止 trailer、改为 PR 声明）
  同样成立，因此**不推翻 `R029`**，两层线索并存。
- `R049`（`may`）agent 的改动可单独 revert——L3 判据里的"可回滚"此前没有任何条目。

### Changed —— 编号策略：号段不再承载级别

- L2 段（`R020`–`R029`）在 1.4.0 已用满，本版新 L2 条目从 `R060` 起分配。
  所以"号段 = 档位"从本版起**不再成立**；`spec/README.md` 与 `spec/checklist.md` 均改为：
  **级别以条目自己的"级别"列为准，号段只是一个永不复用的 ID。**
- `spec/README.md` 的「编号」一节按这个结论**改写**——#33 立的正是"号段 = 档位"，而本 PR 就是推翻它的那一个；
  顺手把「符合性声明」与 `spec/agent-playbook.md` 示例里的 `1.4.0` 同步成 `1.5.0`。
- 条目数 37 → 48；`specVersion` → **1.5.0**；`.github/ISSUE_TEMPLATE/bug.yml` 占位版本同步。
- `.github/PULL_REQUEST_TEMPLATE.md` 新增"本次是否有 agent 参与"一节（本库自己先满足 `R048`）。
- `spec/checklist.md`「章节索引」的 00 / 02 / 03 / 04 / 05 / 07 行按新条目更新；"两个已知的不对称"改写为
  "**1.5.0 之后剩下的不对称**"：门禁类已补齐，仍然有条目没章节的是 `R045`（不可信输入）与 `R061`（Actions 供应链）。
- `guide/00`、`05`、`07` 的「本章对应的自查项」附录同步（中英共 6 个文件）：那两处此前直写
  "本章论证的门禁还不是条目，这是覆盖缺口"，本 PR 把条目补上后那句话就成了假话，一并改掉；
  `guide/00` 补上缺失的附录（`R063`），让「章节索引」里"每章末尾都有反向附录"这句真的成立。

## [1.4.0] - 2026-11-18

### Changed —— 这个库不再包含任何可执行物

- **删除**：`checker/`（检查器与生成器）、`tests/`、`tools/`（发布与换 token 脚本）、`action.yml`、
  `.claude/` 与 `CLAUDE.md`、`.github/workflows/`、`.commitlintrc.json`、`rules/rules.json`、`spec/RULES.md`。
- **理由**：用某门语言写检查器，等于变相要求使用者装那门语言；仓库自带 `.claude/` 等于默认读者用 Claude。
  与"指导性文档、工具中立"的定位冲突。决策与代价见
  [ADR-0009](docs/adr/0009-spec-only-no-tooling.md)（取代 ADR-0001 / 0002 / 0006）。

### Added

- **[spec/checklist.md](spec/rules/README.md)**：37 条规则连同 `id / 级别 / 是否 must / 为什么 / 怎么改`（本版新增 `R042`），
  成为**规则唯一事实源**（人可读，任何语言都能据此自行实现工具）。
- **[templates/prompt-github-app-git.md.tmpl](templates/prompt-github-app-git.md.tmpl)**：
  可直接粘给 agent 的提示词模板——凭证、JWT 硬规则（`iss` 用数字 App ID、UTC 时间戳）、
  git 身份两种方案（含 `GH007`）、联合署名、分支与 PR 四步、报错对照表、交付前自检。

- **`R042`（L3 · may）：AGENTS.md 声明输出语言**——agent 的语言默认跟着代码注释或上次输出走，不声明就会出现两种语言；它管的是"有没有声明"，不是"声明成什么语言"，因无真实事故支撑只到 `may`。
- **[examples/](examples/README.md)**：两份填好的对照样本（`small-repo` 路由型 ~9 行、`medium-repo` 约束+命令+验证+自动化地图），每节标注取自哪个真实仓库；显式把 `Co-authored-by` 与文件语言两处分歧摆出来让使用者选。
- **[guide/07-该开哪些设置](guide/07-该开哪些设置.md)**（中英两版）：合并方式、ruleset 九条、谁能绕过、Actions 默认值、安全项，以及"必需检查写错名字会锁死 main"那条；末节诚实记录本仓库自己**尚未核实**的项。
- **[docs/evidence/2026-11-18-agent-docs-sampling.md](docs/evidence/2026-11-18-agent-docs-sampling.md)**：12 个高星仓库的 agent 指令文件采样（四种形态、两处与本规范冲突的做法）。
- **[templates/prompt-locale.md.tmpl](templates/prompt-locale.md.tmpl)**：让 agent 按使用者母语工作的提示词片段，
  含"不翻译清单"（规则 ID / 路径 / 命令 / 标识符）与译文冲突时的处置。
- `guide/03` 的 `AGENTS.md` 骨架从六节扩为七节，新增「语言约定」一节（中英两版同步）。

### Changed

- Claude 相关条目（`.claude/settings.json`、`CLAUDE.md`、hooks、skills）在清单里改为**条件式表述**
  （"若你用 Claude Code…"），不再假设读者用它。
- 中文条目 `spec/README.md`、`spec/agent-playbook.md`、`CONTRIBUTING.md`、`docs/index.md`、
  `.github/` 下的模板全部按"没有工具"的现实重写。

## [1.3.0] - 2026-11-17

### Added

- 英文版正文：`guide/README`、`00`、`01`、`02`、`03`、`04`、`05`、`06`，默认文件为英文、中文加 `.zh-CN` 后缀。
- 提交历史类规则 `R050`（Conventional Commits）、`R051`（线性历史），均为 `may`，需要 `-Git`。

### Changed

- 语言策略：由"英文为事实源"改为**双语平权**（[ADR-0008](docs/adr/0008-bilingual-equal-status.md)），
  冲突时以**证据**裁定，不以语言裁定。
- `guide/06` 扩为「信息该放哪」：立项（范围/顺序/进度）、运行期（状态/待办/接手）、发布三块。

## [1.2.0] - 2026-11-17

### Added

- `guide/06` 发布期规范：什么时候发、版本号怎么定、Release notes 五段、什么时候才值得写 runbook。
- 规则 `R028`（提交规范的机器执行载体）、`R029`（agent 提交归属）。

### Changed

- `guide/06` 由「状态与待办」扩写为「信息该放哪」，新增"变化速度 → 载体"的判据。

## [1.1.0] - 2026-11-17

### Added

- `guide/00-接入决策`：十一项可选项、一次选好、每个"采用"必须有落点。
- `templates/adoption.md.tmpl`：采用记录模板（含"未采用项与理由"）。
- `docs/evidence/`：实测证据按采集日期存档。
- `guide/05` 收录 `cli/cli` 与 `python/cpython` 的真实 agent 门禁（贡献资格、停止条件）。

### Changed

- 发布流程要求 PR 描述必须写"下一步"（[ADR-0005](docs/adr/0005-publish-requires-next-step.md)）。

## [1.0.0] - 2026-11-16

### Added

- 规则集与检查器：四条级别（L0–L3）、三档严重度、`json` / `text` / `md` 三种输出。
- `guide/01`–`guide/04`：该有什么文档、目录结构、文档怎么写、agent 怎么用。
- `templates/`：`AGENTS.md`、PR 模板、CODEOWNERS、ADR、`settings.json`。
- 本仓库自己的落地：main 走 PR（[ADR-0004](docs/adr/0004-all-changes-via-pr.md)）。
