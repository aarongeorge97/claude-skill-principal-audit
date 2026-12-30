# claude-skill-principal-audit

A [Claude Code skill](https://docs.claude.com/en/docs/claude-code/skills) that runs a disciplined four-phase audit on any repo or system, and refuses to guess.

| Phase | Output |
|-------|--------|
| 1 Discovery | A map of the system, with no opinions yet |
| 2 Audit | Findings across 8 dimensions, each with a `file:line` citation, a severity and evidence. If it can't be cited, it isn't claimed |
| 3 Strategy | 3–5 themes, target state, and what *not* to fix |
| 4 Plan | M0 safety net → M1 critical → M2 high-leverage → M3 polish, with effort, risk, dependencies and flagged quick wins |

It ends with an A–F health grade, top 3 risks, top 3 opportunities, and one line of business impact. The audit is read-only; fixes wait for your approval of the plan.

## What it found on one of my own repos

I ran it on a multi-tenant API I had written. It graded the repo **D**: 40 of 41 data handlers lacked any role check, and the row-level-security policies I had advertised were never applied. The README of that repo was wrong, and I corrected it. The repo is private now, so the full report is not here.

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
