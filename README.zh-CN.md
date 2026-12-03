# agent-ready-repo-spec

[English](README.md) | **简体中文**

一套**指导性规范**：当 agent 参与一个 GitHub 仓库的开发时，这个仓库该长什么样——需要哪些文档、怎么布局、
每份文件怎么写、agent 该怎么用、以及 agent 提交换多时该怎么管。

- **只有文档，没有规则引擎。** 没有检查器、没有生成器、没有依赖清单；唯一的自动化是 [`.github/workflows/docs.yml`](.github/workflows/docs.yml) 里的两个必需检查（链接检查 / 双语配对），它们只校验**文档自身**的一致性，不校验规则——见 [ADR-0009](docs/adr/0009-spec-only-no-tooling.md)。
- **不要求任何语言、工具或运行时。** 你读它、复制模板、对着清单逐条比对就行。
- **中英平权**（[ADR-0008](docs/adr/0008-bilingual-equal-status.md)）：两版地位相同，同一 PR 内同步维护，**没有哪一版是"镜像"**。
  英文版：[README.md](README.md)
  **当前的覆盖范围，如实写在这里**：`guide/`（八章全部）、`README`、`examples/README`、`SECURITY` 是双语的——
  这正是 `双语配对` 必需检查在执行的范围；`spec/`、`docs/`、`CONTRIBUTING.md`、`CHANGELOG.md` **目前只有中文**，
  而其中有一份恰恰是你要照着做事的文件：[spec/rules/README.md](spec/rules/README.md)。见 [ADR-0008 §现状](docs/adr/0008-bilingual-equal-status.md)。

## 怎么用

1. **读你要的那几章** —— 从 [guide/README.zh-CN.md](guide/README.zh-CN.md) 开始。
2. **对着 [spec/rules/README.md](spec/rules/README.md) 过一遍** —— 57 条，按 L0–L3 分组。每条只问两件事：
   *我们有吗 / 没有的话理由是什么*。**理由比勾选更重要。**
3. **挑能用的模板复制过去** —— [templates/](templates/)：`AGENTS.md`、PR 模板、CODEOWNERS、ADR、采用记录。
4. **或者把整件事交给 agent** —— 可粘贴的提示词正文就在下面（为什么这么写、边界在哪：见 [spec/audit-prompt.md](spec/audit-prompt.md)）。末尾填你的仓库，整段发出去即可。

```text
请帮我把仓库 `<owner>/<repo>` 按 agent-ready-repo-spec 审一遍，逐条给证据，并列出调整项。我要审的仓库写在最后。

开始之前
1. 规范以下面几份文件为准，动手前先读，不要凭记忆写：
   - 索引（57 条，一行一条）：https://raw.githubusercontent.com/ArtomYuan/agent-ready-repo-spec/main/spec/rules/README.md
   - agent 的阅读顺序与体检流程：https://raw.githubusercontent.com/ArtomYuan/agent-ready-repo-spec/main/spec/agent-playbook.md
   - 怎么读、级别、符合性声明：https://raw.githubusercontent.com/ArtomYuan/agent-ready-repo-spec/main/spec/README.md
   - 判据里的通用术语 ↔ 具体文件名：https://raw.githubusercontent.com/ArtomYuan/agent-ready-repo-spec/main/spec/mechanism-map.md（附录，非规范，不要拿它当判据）
   - 判据正文不在索引里：索引只做导航，每条规则点进索引那一行的链接，读承载页「条目」小节里那一节。ID 是 `板块/主题`，旧号 `R0xx` 永久保留、只做映射。
2. 需要"为什么"或实测依据时再读 `guide/` 与 `docs/evidence/`，不要一次全读。
3. 缺东西先问我，不要猜：能不能读私有仓库？能不能看平台设置（分支保护 / ruleset / Secrets）？目标档位 L0–L3 选哪个？不确定的条目归「待确认」，写清楚卡在哪。

审计
- 逐条过索引 55 行，每条判四态之一：符合 / 不符合 / 不适用 / 待确认。
- 看文件系统或平台 API，不要凭印象；看不了的就归「待确认」，别猜成"符合"。
- 判据以承载页「条目」小节为准；索引的「判据」列只是同一句话的导航副本。
- 「不适用」要给理由——"不需要"和"还没做"是两件事，理由要写下来给下一个人看。
- 不评分、不评级、不替我写声明——但必须把三样东西摆出来：档位菜单（下一节）、每条的级别（must / should / may，这是证据的一部分）、以及若我想声明时的四个条件。"报菜单"不等于"替我打分"。
- 平台设置类（分支保护、ruleset、Secrets、CODEOWNERS 生效）只说明"改什么、为什么、风险"，不动手。
- 不确定某条规则是否适用时，说清楚卡在哪，不要自己放宽判据。

选择与声明（先摆菜单，别替他选）
- **硬顺序**：档位没确认之前只做只读盘点——读文件、读平台设置、列事实；不改任何文件、不改任何设置、不提交任何 commit。盘点结果按档位分组标注（"L0 差 2 条、L2 差 5 条"），让主人看着代价选，而不是你先替他改完再说。
- 报告开头先给档位菜单，四行照抄规范：L0 接手成本（人和 agent 30 秒内能接手）／L1 协作入口（外部贡献者不问"怎么提"）／L2 可追溯（有事能查、决策能溯）／L3 agent 参与的可持续性（改动可拒绝、可回滚、不腐烂）。级别累积，L2 隐含 L0+L1。
- 然后问一句"你打算对标哪个档位"。没回答之前，事实清单照给——每条标清它属于哪一档、级别是 must / should / may，让主人自己权衡；不要替他默认一个档位。
- 主人说想写「符合 agent-ready-repo-spec X.Y.Z，目标档位 Lx」时：把四个条件交给他——① 目标档位内的全部 must 满足 ② 每个未满足的 should 有书面理由 ③ 采用记录落在被管理的仓库内（specVersion、目标档位、决策人、复审日期），模板见 https://raw.githubusercontent.com/ArtomYuan/agent-ready-repo-spec/main/templates/adoption.md.tmpl ④ may 不计分。不要替他写、不要替他签——声明落在他的采用记录里，责任是他的。
- 一句话记住分寸：菜单、级别、声明条件是信息，必须给；分数、档位、声明本身是结论，不替主人下。

输出
- ① 档位菜单 + 你的建议（"若目标是 Lx，最该先补的是……"；不选也不影响下面照给事实）。
- ② 三段事实：已有（可引用为范例）／建议补（按影响排序，最多 5 条）／跳过 + 理由。
- ③ 调整项表格，按 L0 → L3 顺序，每行：规则 ID（旧号）｜级别｜档位｜现状与证据（文件路径:行号 或命令输出）｜改成什么｜怎么改。
- ④ 想声明时的四个条件与采用记录模板链接（只给，不替签）。
- 每条调整要能直接落到一个文件或一处设置；「建议完善文档」这类空话不要写。
- 结尾告诉我：还缺什么信息、哪些条目停在「待确认」、最该先做的 3 件事。

我要审的仓库：`<owner/repo>` 或 `<https://github.com/owner/repo>`
```

整个流程就这些。**没有命令要跑，这是刻意的。**

## 里面有什么

| 路径 | 内容 |
|---|---|
| [guide/](guide/README.zh-CN.md) | 八章：接入决策 · 该有什么文档 · 目录结构 · 每份文档怎么写 · agent 怎么用 · agent 参与怎么管理 · 信息该放哪 · 该开哪些设置 |
| [spec/](spec/README.md) | 怎么读这套规范：成熟度级别、严重度、版本策略 · **[rules/README.md](spec/rules/README.md)** · agent 的阅读顺序 |
| [templates/](templates/) | 复制到你自己仓库的文件，含 `{{PLACEHOLDER}}` |
| [docs/](docs/index.md) | ADR（每条决策为什么这么定）、按日期存档的两批实测证据（10 个仓库的文件面 + 12 个仓库的 agent 指令面）、文档地图 |

## 一条贯穿全篇的判据

> **文档的每一行，都要能回答"读者读完这一行，下一步做什么"。**

回答不了的句子，删掉。

## 贡献、安全、许可

- [CONTRIBUTING.md](CONTRIBUTING.md) —— 什么样的贡献有价值，以及流程
- [安全策略](SECURITY.zh-CN.md) —— 私密上报，不要开公开 issue（[English](SECURITY.md)）
- [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md)
- MIT，见 [LICENSE](LICENSE)
