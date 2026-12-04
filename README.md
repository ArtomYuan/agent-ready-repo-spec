# agent-ready-repo-spec

**English** | [简体中文](README.zh-CN.md)

A **guidance library**: what a GitHub repository should look like when an agent takes part in its development —
which docs it needs, how to lay it out, how to write each file, how to use an agent, and how to govern it when
agents write many of the commits.

- **Documentation only — no rule engine.** No checker, no generator, no package manifest. The one piece of automation is the platform-level required checks in [`.github/workflows/docs.yml`](.github/workflows/docs.yml) (link check + bilingual pairing); they validate the docs themselves and never the rules — see [ADR-0009](docs/adr/0009-spec-only-no-tooling.md).
- **No language, no tool, no runtime required.** You read it, copy the templates, and walk the checklist.
- **Bilingual, both first-class** ([ADR-0008](docs/adr/0008-bilingual-equal-status.md)): English and Chinese are peers,
  maintained in the same PR. Neither is a "mirror". Chinese entry: [README.zh-CN.md](README.zh-CN.md).
  **Coverage today, stated honestly:** `guide/` (all eight chapters), `README`, `examples/README` and `SECURITY` are
  bilingual — that is what the `双语配对` required check enforces. `spec/`, `docs/`, `CONTRIBUTING.md` and
  `CHANGELOG.md` are **Chinese-only**, and one of them is the file you actually have to act on:
  [spec/rules/README.md](spec/rules/README.md). See [ADR-0008 §现状](docs/adr/0008-bilingual-equal-status.md).

## How to use it

1. **Read the chapters you need** — start with [guide/README.md](guide/README.md).
2. **Walk [spec/rules/README.md](spec/rules/README.md)** — 57 items, grouped L0–L3. For each: *do we have it, and if not, why not?*
   The reason matters more than the tick.
3. **Copy what fits** from [templates/](templates/) — `AGENTS.md`, PR template, CODEOWNERS, ADR, adoption record.
4. **Or hand the whole audit to an agent** — the paste-ready prompt is right below (why it is written this way, and its limits: [spec/audit-prompt.md](spec/audit-prompt.md)). Put your repository at the end and send the whole block.

```text
Please audit the repository `<owner>/<repo>` against agent-ready-repo-spec, item by item, with evidence, and list the adjustments. The repository to audit is at the end.

Before you start
1. The spec is these files — read them first, do not write from memory:
   - index (57 items, one per row): https://raw.githubusercontent.com/ArtomYuan/agent-ready-repo-spec/main/spec/rules/README.md
   - agent reading order and audit procedure: https://raw.githubusercontent.com/ArtomYuan/agent-ready-repo-spec/main/spec/agent-playbook.md
   - how to read it, levels, conformance statement: https://raw.githubusercontent.com/ArtomYuan/agent-ready-repo-spec/main/spec/README.md
   - glossary (general terms ↔ concrete file names): https://raw.githubusercontent.com/ArtomYuan/agent-ready-repo-spec/main/spec/mechanism-map.md (appendix, NOT the spec — never use it as a criterion)
   - The criteria are NOT in the index: the index only navigates. Open each row's link and read the one section inside the host page's "条目" (criteria) block. IDs are `domain/topic`; the old `R0xx` numbers are frozen and only mapped.
2. Read `guide/` and `docs/evidence/` only when you need the why or the measurements — do not read everything.
3. If something is missing, ask me instead of guessing: can you read a private repo? can you see platform settings (branch protection / ruleset / Secrets)? which target level (L0–L3)? What you cannot see goes to "needs confirmation" with what blocks you.

Audit
- Walk all 55 index rows; each gets exactly one of four states: met / not met / not applicable / needs confirmation.
- Look at the file system or the platform API, never from memory; what you cannot see goes to "needs confirmation" — never guess "met".
- The authority is the criteria section of the host page; the index's 判据 column is only a navigation copy of the same sentence.
- "Not applicable" needs a reason — "not needed" and "not done yet" are different things; write the reason down for the next person.
- Do not score or grade, and do not write a conformance statement for me — but you MUST surface three things: the level menu (next section), each item's severity (must / should / may — part of the evidence), and the four conditions if I want to declare. Reporting the menu is not scoring for me.
- Platform settings (branch protection, ruleset, Secrets, CODEOWNERS effectiveness): say what to change, why, and the risk — do not change anything.
- If you are unsure whether a rule applies, say where you are stuck; do not loosen the criteria.

Choice and declaration (present the menu; do not choose for me)
- **Hard order first**: until the level is confirmed, read only — read files, read platform settings, list facts. Do not modify any file, do not change any setting, do not commit. Group the findings by level ("L0 needs 2, L2 needs 5") so the owner picks by cost, rather than arriving after you have already changed things.
- Start the report with the level menu, four lines copied from the spec: L0 onboarding cost (handover in 30 seconds) / L1 collaboration entry (nobody asks "how do I contribute") / L2 traceability (you can look things up and trace decisions) / L3 sustainable agent participation (changes can be rejected, reverted, and do not rot). Levels are cumulative: L2 implies L0+L1.
- Then ask "which level are you targeting?" Until I answer, still give the facts — mark every item with its level and severity; do not default a level for me.
- If I want to declare "conforms to agent-ready-repo-spec X.Y.Z, target level Lx": hand me the four conditions — all must within the target level met; every unmet should has a written reason; the adoption record lives in the managed repo (specVersion, target level, decision maker, review date); may does not count — plus the adoption template link (https://raw.githubusercontent.com/ArtomYuan/agent-ready-repo-spec/main/templates/adoption.md.tmpl). Do not write or sign it for me.
- One line to remember: menu, severities and declaration conditions are information — always give them; scores, levels and the declaration itself are conclusions — never make them for me.

Output
- ① the level menu + your suggestion ("if the target is Lx, fix … first"); not choosing it does not block the rest.
- ② three-part facts: existing (usable as an example) / suggested additions (impact order, at most 5) / skipped + reason.
- ③ adjustment table, L0 → L3 order, each row: rule ID (old number) | severity | level | current state and evidence (path:line or command output) | what it should be | how to change it.
- ④ if I want to declare: the four conditions and the adoption template link (hand them over, do not sign).
- Every adjustment must land on a file or a setting; no "improve the documentation" filler.
- End with: what information is missing, which items are stuck in "needs confirmation", and the top 3 things to do first.

Repository to audit: `<owner/repo>` or `<https://github.com/owner/repo>`
```

That's the whole workflow. There is no command to run, and that is deliberate.

## What's inside

| Path | Contents |
|---|---|
| [guide/](guide/README.md) | Eight chapters: adoption decisions · what docs · layout · how to write each doc · using an agent · governing agent participation · where information lives · which settings to turn on |
| [spec/](spec/README.md) | How to read the spec: maturity levels, severities, version policy · **[rules/README.md](spec/rules/README.md)** · agent reading order |
| [templates/](templates/) | Files to copy into your repository, with `{{PLACEHOLDER}}` markers |
| [docs/](docs/index.md) | ADRs (why each decision), dated evidence from two samplings — 10 repositories' file surface and 12 repositories' agent-instruction files — and the doc map |

## The one criterion that runs through everything

> **Every line of documentation must answer: what does the reader do next?**

If a sentence cannot answer that, delete it.

## Contributing, security, licence

- [CONTRIBUTING.md](CONTRIBUTING.md) — what kinds of contributions are useful, and the flow
- [SECURITY.md](SECURITY.md) — report privately, never in a public issue
- [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md)
- MIT — see [LICENSE](LICENSE)
