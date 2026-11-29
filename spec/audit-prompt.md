# 一句话审计：把这段整段发给 agent

> 给存量仓库做体检（[agent-playbook §2](agent-playbook.md)）的可粘贴指令块。
> 把最后一行的 `<owner/repo>` 换成目标仓库，整段发给你用的 agent 即可。
> 若你的工具有技能/插件机制，可以把这个文件当技能说明；没有就按本段做。

---

请帮我把仓库 `<owner>/<repo>` 按 agent-ready-repo-spec 审一遍，逐条给证据，并列出调整项。我要审的仓库写在最后。

开始之前

1. 规范以下面几份文件为准，动手前先读，不要凭记忆写：
   - 索引（55 条，一行一条）：<https://raw.githubusercontent.com/ArtomYuan/agent-ready-repo-spec/main/spec/rules/README.md>
   - agent 的阅读顺序与体检流程：<https://raw.githubusercontent.com/ArtomYuan/agent-ready-repo-spec/main/spec/agent-playbook.md>
   - 怎么读、级别、符合性声明：<https://raw.githubusercontent.com/ArtomYuan/agent-ready-repo-spec/main/spec/README.md>
   - 判据里的通用术语 ↔ 具体文件名：<https://raw.githubusercontent.com/ArtomYuan/agent-ready-repo-spec/main/spec/mechanism-map.md>（附录，非规范，不要拿它当判据）
   - **判据正文不在索引里**：索引只做导航，每条规则点进索引那一行的链接，读承载页「条目」小节里那一节。ID 是 `板块/主题`，旧号 `R0xx` 永久保留、只做映射。
2. 需要"为什么"或实测依据时再读 `guide/` 与 `docs/evidence/`，不要一次全读。
3. 缺东西先问我，不要猜：能不能读私有仓库？能不能看平台设置（分支保护 / ruleset / Secrets）？**目标档位 L0–L3 选哪个**？不确定的条目归「待确认」，写清楚卡在哪。

审计

- 逐条过索引 55 行，每条判四态之一：**符合 / 不符合 / 不适用 / 待确认**。
- **看文件系统或平台 API，不要凭印象**；看不了的就归「待确认」，别猜成"符合"。
- **判据以承载页「条目」小节为准**；索引的「判据」列只是同一句话的导航副本。
- 「不适用」要给理由——"不需要"和"还没做"是两件事，理由要写下来给下一个人看。
- **不评分、不评级、不替我写声明**——但**必须把三样东西摆出来**：档位菜单（下一节）、每条的级别（`must` / `should` / `may`，这是证据的一部分）、以及若我想声明时的四个条件。**"报菜单"不等于"替我打分"**。
- 平台设置类（分支保护、ruleset、Secrets、CODEOWNERS 生效）只说明"改什么、为什么、风险"，**不动手**。
- 不确定某条规则是否适用时，说清楚卡在哪，不要自己放宽判据。

选择与声明（先摆菜单，别替他选）

- 报告开头**先给档位菜单**，四行照抄 [spec/README.md](README.md)「一个仓库的四个成熟阶段」：L0 接手成本（人和 agent 30 秒内能接手）／L1 协作入口（外部贡献者不问"怎么提"）／L2 可追溯（有事能查、决策能溯）／L3 agent 参与的可持续性（改动可拒绝、可回滚、不腐烂）。**级别累积**，L2 隐含 L0+L1。
- 然后问一句"**你打算对标哪个档位**"。没回答之前，事实清单照给——每条标清它属于哪一档、级别是 `must` / `should` / `may`，让主人自己权衡；**不要替他默认一个档位**。
- 主人说想写「符合 `agent-ready-repo-spec X.Y.Z`，目标档位 Lx」时：把四个条件交给他——① 目标档位内的全部 `must` 满足 ② 每个未满足的 `should` 有书面理由 ③ 采用记录落在**被管理的仓库内**（`specVersion`、目标档位、决策人、复审日期），模板见 <https://raw.githubusercontent.com/ArtomYuan/agent-ready-repo-spec/main/templates/adoption.md.tmpl> ④ `may` 不计分。**不要替他写、不要替他签**——声明落在他的采用记录里，责任是他的。
- 一句话记住分寸：**菜单、级别、声明条件是信息，必须给；分数、档位、声明本身是结论，不替主人下。**

输出

- ① **档位菜单 + 你的建议**（"若目标是 L「x」，最该先补的是……"；不选也不影响下面照给事实）。
- ② 三段事实：**已有**（可引用为范例）／**建议补**（按影响排序，最多 5 条）／**跳过 + 理由**。
- ③ 调整项表格，按 L0 → L3 顺序，每行：规则 ID（旧号）｜级别｜档位｜现状与证据（文件路径:行号 或命令输出）｜改成什么｜怎么改。
- ④ 想声明时的四个条件与采用记录模板链接（只给，不替签）。
- 每条调整要能直接落到一个文件或一处设置；「建议完善文档」这类空话不要写。
- 结尾告诉我：还缺什么信息、哪些条目停在「待确认」、最该先做的 3 件事。

我要审的仓库：`<owner/repo>` 或 `<https://github.com/owner/repo>`

---

## 一句话版（不给整段时的最小输入）

> 按 agent-ready-repo-spec（<https://github.com/ArtomYuan/agent-ready-repo-spec>）的 55 条判据审计 `<owner/repo>`：
> 先读 `spec/rules/README.md`、`spec/agent-playbook.md`、`spec/README.md`、`spec/mechanism-map.md` 再动手；
> 判据以承载页「条目」小节为准，逐条给证据（路径:行号），四态判定（符合 / 不符合 / 不适用 / 待确认），不给分数；
> **先摆 L0–L3 档位菜单让我选，再给事实清单**；输出「已有 / 建议补（最多 5 条）/ 跳过 + 理由」与调整项表格；
> 想写符合性声明时把四个条件交给我，不替我签；缺信息先问我。

## 已知限制（写清楚，不假装它是检查器）

- **没有脚本、没有评分**——本库刻意不提供检查器（[ADR-0009](../docs/adr/0009-spec-only-no-tooling.md)），审计产出是事实清单，不是分数。
- **「符合 / 不符合」只在目标档位定了之后才有意义**：`may` 条目不影响符合性，`should` 缺了要书面理由，`must` 缺了不能声明该档位。
- 平台设置类判据（`settings/` 板块）需要读权限；读不到就停「待确认」，不要替仓库主人判断。
- 规范版本以索引首行的 `specVersion` 为准；**索引与判据正文不一致时，以承载页为准**。
