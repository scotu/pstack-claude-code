# Upstream audit 0c90933..5faf9f9

From: 0c909338194e4eaf447572edb6cbf660a00b9fc0
To: 5faf9f92cd0f20bf6d1c21319059df5659e150d1

Verdicts: `complies`, `n/a` (metadata, no behavior), `port` (fixed in the factory's port hook or overlay), or the `C-NNN` entry it was changed under.

| Path | Change | Verdict | Note |
|---|---|---|---|
| `.claude-plugin/marketplace.json` | M | n/a | version, upstream and factory commit metadata |
| `.claude-plugin/plugin.json` | M | n/a | version, upstream and factory commit metadata |
| `FACTORY` | M | n/a | version, upstream and factory commit metadata |
| `UPSTREAM` | M | n/a | version, upstream and factory commit metadata |
| `UPSTREAM-README.md` | M | complies | new default models, how removed from mode list, links re-pinned; fork banner intact |
| `agents/comment-sicko.md` | M | complies | trace or /why instead of /how |
| `docs/guide/01-setup.md` | M | complies | guide text follows the how/why and default-model changes; links re-pinned; fork banner intact |
| `docs/guide/02-poteto-mode.md` | M | complies | guide text follows the how/why and default-model changes; links re-pinned; fork banner intact |
| `docs/guide/03-understand.md` | M | complies | guide text follows the how/why and default-model changes; links re-pinned; fork banner intact |
| `docs/guide/04-design.md` | M | complies | guide text follows the how/why and default-model changes; links re-pinned; fork banner intact |
| `docs/guide/07-overnight.md` | M | complies | guide text follows the how/why and default-model changes; links re-pinned; fork banner intact |
| `docs/guide/09-make-it-yours.md` | M | complies | guide text follows the how/why and default-model changes; links re-pinned; fork banner intact |
| `docs/guide/10-recipes-and-pitfalls.md` | M | complies | guide text follows the how/why and default-model changes; links re-pinned; fork banner intact |
| `docs/harness/claude-code.md` | M | port | gemini-* in the Models row; Codex section now routes gemini-* to Codex and defines Fable as claude for economy families |
| `skills/architect/SKILL.md` | M | complies | trace instead of how; three-runner fallback, run at lean width per pstack-economy (none) |
| `skills/arena/SKILL.md` | M | C-001 | three-runner fallback and vendor cross-judge; economy lean arena now takes one runner per family (C-001), cross-judge stays per C-006 |
| `skills/blast-radius/SKILL.md` | M | complies | drops references to retired how/why steps |
| `skills/how/SKILL.md` | M | complies | how reduced to one read-only explainer; no explorer fan-out |
| `skills/how/references/explainer-prompt.md` | D | complies | upstream deleted; no remaining link to it in the tree |
| `skills/how/references/explorer-prompt.md` | D | complies | upstream deleted; no remaining link to it in the tree |
| `skills/no-comments/SKILL.md` | M | complies | drops references to retired how/why steps |
| `skills/poteto-help/SKILL.md` | M | complies | links re-pinned; why no longer listed as spawning subagents |
| `skills/poteto-mode/SKILL.md` | M | complies | new defaults, Fable family, # defaults: 2 nag; widths still governed by pstack-economy via the adapter (C-002) |
| `skills/poteto-mode/playbooks/bug-fix.md` | M | complies | trace instead of how; code default now claude-opus-5-5-xhigh |
| `skills/poteto-mode/playbooks/feature.md` | M | complies | trace instead of how; code default now claude-opus-5-5-xhigh |
| `skills/poteto-mode/playbooks/hillclimb.md` | M | complies | trace instead of how; code default now claude-opus-5-5-xhigh |
| `skills/poteto-mode/playbooks/investigation.md` | M | complies | trace instead of how; code default now claude-opus-5-5-xhigh |
| `skills/poteto-mode/playbooks/multi-phase-plan.md` | M | C-004 | re-applied one lane per distinct check on the new swarm-workers default; how link dropped |
| `skills/poteto-mode/playbooks/perf-issue.md` | M | complies | trace instead of how; code default now claude-opus-5-5-xhigh |
| `skills/poteto-mode/playbooks/refactoring.md` | M | complies | trace instead of how; code default now claude-opus-5-5-xhigh |
| `skills/pstack-codex/SKILL.md` | M | port | overlay routes gemini-* slugs to Codex |
| `skills/recall/SKILL.md` | M | complies | spawns its own per-source investigators (divided work); readonly/agent mode mapped by the adapter |
| `skills/reflect/SKILL.md` | M | complies | tooling default now claude-opus-5-5-high-fast |
| `skills/reflect/references/synthesizer.md` | M | complies | example text only |
| `skills/setup-pstack/SKILL.md` | M | C-003 | # defaults: 2 migration and fable/opus/gemini defaults; fork section now maps gemini-* to codex default, Fable is claude, and writes # defaults: 2 |
| `skills/sharpen/SKILL.md` | M | complies | prompt asks to prototype settleable choices; no fan-out |
| `skills/statechart/scripts/backends/mermaid.ts` | M | complies | statechart mermaid backend and tests; no model, fan-out or Cursor names |
| `skills/statechart/scripts/run.ts` | M | complies | statechart mermaid backend and tests; no model, fan-out or Cursor names |
| `skills/statechart/scripts/test/chart.test.ts` | M | complies | statechart mermaid backend and tests; no model, fan-out or Cursor names |
| `skills/statechart/scripts/test/cli.test.ts` | M | complies | statechart mermaid backend and tests; no model, fan-out or Cursor names |
| `skills/statechart/scripts/test/corpus.test.ts` | M | complies | statechart mermaid backend and tests; no model, fan-out or Cursor names |
| `skills/statechart/scripts/test/corpus/Login/chart.mmd` | M | complies | statechart mermaid backend and tests; no model, fan-out or Cursor names |
| `skills/statechart/scripts/test/drawn.ts` | A | complies | statechart mermaid backend and tests; no model, fan-out or Cursor names |
| `skills/statechart/scripts/test/labels.ts` | M | complies | statechart mermaid backend and tests; no model, fan-out or Cursor names |
| `skills/statechart/scripts/test/render.test.ts` | M | complies | statechart mermaid backend and tests; no model, fan-out or Cursor names |
| `skills/swarm/SKILL.md` | M | complies | worker default now claude-opus-5-5-high-fast; widths per pstack-economy |
| `skills/teach/SKILL.md` | M | complies | dropped why narrowing guidance |
| `skills/why/SKILL.md` | M | complies | why reduced to a single-agent record read; drops its source fan-out |
| `skills/why/references/epistemics.md` | D | complies | upstream deleted; no remaining link to it in the tree |
| `skills/why/references/investigator-prompt.md` | D | complies | upstream deleted; no remaining link to it in the tree |
| `skills/why/references/source-playbook.md` | D | complies | upstream deleted; no remaining link to it in the tree |
| `skills/why/references/sources/code-archaeology.md` | D | complies | upstream deleted; no remaining link to it in the tree |
| `skills/why/references/sources/databricks.md` | D | complies | upstream deleted; no remaining link to it in the tree |
| `skills/why/references/sources/datadog.md` | D | complies | upstream deleted; no remaining link to it in the tree |
| `skills/why/references/sources/incident-postmortem.md` | D | complies | upstream deleted; no remaining link to it in the tree |
| `skills/why/references/sources/linear.md` | D | complies | upstream deleted; no remaining link to it in the tree |
| `skills/why/references/sources/notion.md` | D | complies | upstream deleted; no remaining link to it in the tree |
| `skills/why/references/sources/sentry.md` | D | complies | upstream deleted; no remaining link to it in the tree |
| `skills/why/references/sources/slack.md` | D | complies | upstream deleted; no remaining link to it in the tree |
| `skills/why/references/synthesizer-prompt.md` | D | complies | upstream deleted; no remaining link to it in the tree |
