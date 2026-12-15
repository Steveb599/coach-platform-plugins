# Coach Platform plugins

Coaching workflows on top of the Coach MCP connection, one plugin per workflow so a coach installs only what they use. Every write is previewed first and runs only after the coach approves it. Each plugin carries the Coach connector, so it works on its own.

| Plugin | What it does |
|---|---|
| `coach-weekly-check-in-replies` | Drafts replies to pending check-ins in the coach's voice and sends the approved ones |
| `coach-morning-brief` | One ranked list of what to do today (read-only) |
| `coach-at-risk-outreach` | Finds slipping trainees and drafts a personal WhatsApp message for each |
| `coach-trainee-onboarding` | Approve, coaching period, plan, menu, journey and app access, with a checklist |
| `coach-training-plan-refresh` | Progression, swaps or a deload from logged performance |
| `coach-meeting-prep` | One page per meeting: what changed, what to ask, what to propose (read-only) |
| `coach-nutrition-adjustment` | Diagnoses a stalled trainee before changing calories; weekly scan of all trainees |
| `coach-coaching-rules-setup` | Interview that saves the coach's method and writing style to Coach |

The skills read the coach's rules with `get_coaching_rules` (edited in the dashboard under הגדרות → "שיטת העבודה שלי", or with the `coach-coaching-rules-setup` plugin) and use the composite tools `get_nutrition_review_context` and `find_stalled_trainees`.

## Tool sets

A new Coach connection starts on the `core` tool set, which has every tool the skills use. The `coaching` and `full` sets add advanced tools (journey building, recipes, food library, automations) and are switched with `set_tool_profile` only after the coach agrees. If a skill finds a tool missing, the API key lacks that permission or uses a hand-picked tool list, and the skill says which step it skipped.

## Install in Claude

Each plugin is served as a ZIP at `/api/public/claude-plugins/<plugin>.zip`. In Claude go to Customize → Plugins → Add → Upload plugin and choose the file. If Claude asks, connect the Coach connector from the plugin's page.

## Install in Claude Code

```bash
claude plugin marketplace add ./plugins
claude plugin install coach-morning-brief@coach-platform
```

The first tool call opens the Coach sign-in to connect the MCP server.

## Publish to the Claude directory

`plugins/` in this repo is the source. `scripts/sync-claude-plugins-repo.sh` validates every plugin and pushes the folder to the `Steveb599/coach-platform-plugins` repo. Submit that repo at claude.ai/directory/manage (Submit new → Plugin bundle). The repo must be public before the listing goes live.

## Validate

```bash
for plugin in plugins/coach-*; do claude plugin validate "$plugin"; done
claude plugin validate plugins
```
