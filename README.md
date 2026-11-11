# claude-skill-principal-audit

A [Claude Code skill](https://docs.claude.com/en/docs/claude-code/skills) that runs a disciplined four-phase audit on any repo or system, and refuses to guess.

| Phase | Output |
|-------|--------|
| 1 Discovery | A map of the system, with no opinions yet |
| 2 Audit | Findings across 8 dimensions, each with a `file:line` citation, a severity and evidence. If it can't be cited, it isn't claimed |
| 3 Strategy | 3–5 themes, target state, and what *not* to fix |
| 4 Plan | M0 safety net → M1 critical → M2 high-leverage → M3 polish, with effort, risk, dependencies and flagged quick wins |

It ends with an A–F health grade, top 3 risks, top 3 opportunities, and one line of business impact. The audit is read-only; fixes wait for your approval of the plan.

## See it work: a real audit

[`examples/audit-fleet-ops-platform.md`](examples/audit-fleet-ops-platform.md) is the skill's output on one of my own repositories, pinned to a commit so every citation is a permalink you can click. It graded the repo **D** and found that the "multi-tenant" API had no tenant isolation: 40 of 41 data handlers lacked any role check, and the row-level-security policies I had advertised were never actually applied. That finding corrected the README of the repo it audited. The report also lists what is done well, and states what was not checked (no dynamic testing, no dependency scan), because an audit that hides its limits is not much use.

## Install

```bash
mkdir -p ~/.claude/skills
cp -r principal-audit ~/.claude/skills/
```

Then in Claude Code: `/principal-audit path/to/repo`

## Design choices

- **Evidence or silence.** The rule "if you can't cite it, don't claim it" is what keeps audits from filling up with plausible-sounding filler.
- **Map before judging.** Phase 1 forbids opinions so Phase 2 isn't anchored on a first impression.
- **Scale to size.** A 200-line static site gets a one-page audit.
- **Never print secret values.** Cite the location and move on.
- **Overlay hook.** The "Priority overlay" section is where a team adds its own weighting, such as tagging findings by revenue relevance.

## License

MIT
