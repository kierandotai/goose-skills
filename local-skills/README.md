# Local marketing skills

Eight standalone playbooks adapted from this repository's MIT-licensed marketing catalog. They use the agent's ordinary public web search and browser, local files, and exports you supply. They run without a vendor account, API key or MCP server.

| Skill | Output |
| --- | --- |
| [research-market](research-market/SKILL.md) | Market map, demand signals, customer language and positioning options |
| [research-competitors](research-competitors/SKILL.md) | Competitor comparison, gaps and battlecard evidence |
| [research-audience](research-audience/SKILL.md) | Buyer segments, voice of customer and sourced target accounts |
| [write-outreach](write-outreach/SKILL.md) | Evidence-backed outreach drafts |
| [improve-search-visibility](improve-search-visibility/SKILL.md) | Technical search audit, observed AI citations and prioritized fixes |
| [plan-campaign](plan-campaign/SKILL.md) | Campaign brief, channel choices, budget and tests |
| [analyze-performance](analyze-performance/SKILL.md) | Performance readout from exports and screenshots |
| [review-paid-campaigns](review-paid-campaigns/SKILL.md) | Ad account recommendations and a decision log |

Point the agent at a skill's `SKILL.md`, or copy the selected skill folders to your project's `.agents/skills/` for Codex or `.claude/skills/` for Claude Code. The upstream catalog remains alongside this collection. Use only the folders in this directory for the local workflows.

Give the agent the brand, its public URL and the job. For a recurring project, put your positioning, approved claims and audience notes in `marketing/brand.md`. Playbooks read and write under `marketing/` in the project, so results can feed another run or agent. Keep brand files and account exports in your own workspace. Pass data by filename as needed.

For example, ask the agent to review the public website and run `improve-search-visibility` for the questions buyers ask before adopting the product. The report records what each surface actually showed, with dates and sample counts. When a surface is inaccessible, it records that gap and continues with the available evidence.

The paid campaign skill reviews existing campaigns from supplied data and drafts changes for a human to decide on. Outreach is draft-only. See the [upstream license](../LICENSE).
