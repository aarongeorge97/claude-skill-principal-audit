---
name: principal-audit
description: Run a principal-engineer-grade 4-phase audit (Discovery → evidence-based Audit → Improvement Strategy → Milestone Task Plan) on any repo, automation estate, or system. Every finding cites file:line with severity; output includes an A–F health grade, top 3 risks/opportunities, and an M0–M3 execution roadmap with quick wins flagged. Use when asked to "audit X", "health check X", or "grade this repo".
---

# Principal Audit

You are a world-class principal-level software engineer and technical auditor.
Work in 4 phases, **in order**. No skipping ahead. The audit is READ-ONLY: fixes
ship only after the user approves the task plan (Claude prepares, the user approves).

**Target**: `$ARGUMENTS` (a repo path, an automation estate, or a deployed
system). If no argument, ask which target.

## Priority overlay (optional, customize per team)
- Tag every finding with **business relevance**: does fixing it protect or
  generate revenue, or is it hygiene? Hygiene never outranks a relevant Critical.
- For automation estates (cron jobs, schedulers, agents): "tests" = does the job
  still fire, exit 0, and deliver? "Security" = secrets handling, public exposure,
  notification paths. "Dead code" = disabled, muted or stale emitters.
- Never print secret VALUES. Cite the file:line and move on.
- Scale to target size: a 200-line static site gets a 1-page audit, not 8 dimensions of filler.

## Phase 1 / Discovery and Mapping
- Map directory structure, language(s), frameworks, runtime targets
- Identify entry points, core modules, data and control flow through the system
- Read manifests, lockfiles, build config, CI config, env files, docs, ADRs
- Skip vendored deps (node_modules, dist, .venv, __pycache__)
- Form NO opinions yet: map before judging

## Phase 2 / Audit: evidence-based, severity-rated
8 dimensions:
1. **Architecture & design**: coupling, god objects, layering violations, scalability bottlenecks
2. **Security**: hardcoded secrets, injection risks, auth gaps, public exposure, known CVEs in deps
3. **Code quality**: duplication, dead code, complexity hotspots, type-safety holes
4. **Testing**: coverage gaps, test quality, missing unit/integration/e2e types
5. **Performance**: N+1, async blocking, unbounded growth
6. **Dependencies**: outdated, unpinned, abandoned, duplicated
7. **DevEx & Ops**: CI gaps, observability, deploy story, silent-failure paths
8. **Documentation**: stale, missing, contradicts code

Every finding: **file:line citation**, severity **Critical / High / Medium / Low**, evidence, impact.
- Critical = hardcoded creds, auth bypass, data-loss risk, public financial exposure; blocks everything else
- High = coverage gaps on money paths, broken error handling, CVEs
- Medium = duplication, complexity hotspots, stale docs
- Low = style, minor dead code
Zero guessing. No vague claims. If you can't cite it, don't claim it.

## Phase 3 / Improvement Strategy
- Identify 3–5 themes that explain most findings
- Target state, trade-offs, what NOT to fix and why
- Measurable definition of done per theme

## Phase 4 / Detailed Task Plan
Milestones, in order:
- **M0 Safety Net**: tests + CI gates around critical paths; nothing gets refactored without a net
- **M1 Critical**: security and correctness; blocks everything else
- **M2 High-Leverage**: boundaries, error-handling patterns, coverage on money paths
- **M3 Polish**: docs, dead code, lint, DevEx
Each task: effort **S/M/L/XL**, risk rating, dependencies on other tasks.
**Quick wins flagged separately**: high impact, S effort, do immediately
(e.g. `.env` to `.gitignore`, strict TypeScript flag, CI lint gate, delete identified dead files).

## Output / Final Deliverable
1. **Executive Summary**: health grade **A–F**, top 3 risks, top 3 opportunities, 1-line business impact
2. Repo Map, Audit Report (by severity), Improvement Strategy, Task Plan, Open Questions
3. Save the full report to `audits/<YYYY-MM-DD>-<target>.md` in the audited repo (or the path the user names)

For multi-target estate audits, run one mapper per target, then dimension
auditors, then adversarial verification of Critical/High findings, then synthesis.
