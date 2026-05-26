# Roth IRA Managing Partner Report — Claude Skill

A Claude Skill that produces (or reformats) the weekly Roth IRA Managing Partner Report in a consistent, rules-based, professional format.

## Contents

| File                                | Purpose                                                                          |
| ----------------------------------- | -------------------------------------------------------------------------------- |
| `SKILL.md`                          | Entry point. Claude loads this first. Defines when the skill activates and the workflow. |
| `TEMPLATE.md`                       | Empty 9-section template ready to fill in.                                       |
| `STYLE_GUIDE.md`                    | Voice, terminology, formatting conventions, validation rules, edge cases.        |
| `examples/2026-05-26_example.md`    | Fully-filled reference report. Match this exactly when in doubt.                 |

## How to install in Claude

### Option A — Claude.ai (Projects)

1. Open Claude.ai → **Projects** → create a new project (e.g., "Roth IRA Managing Partner").
2. In the project's **Custom Instructions**, paste the contents of `SKILL.md`.
3. Upload `TEMPLATE.md`, `STYLE_GUIDE.md`, and the example as **Project Knowledge** files.
4. Start any chat in that project with: *"Generate this week's report — prices below ..."* and paste your data.

### Option B — Claude Code / Claude Desktop with Agent Skills

1. Copy this entire `skills/roth-ira-managing-partner-report/` folder into your Claude skills directory.
   - Claude Code: `~/.claude/skills/`
   - Claude Desktop: see your platform's skills folder.
2. Restart the client. The skill will auto-load when its description matches your prompt.
3. Trigger it with prompts like: *"weekly report"*, *"managing partner report"*, *"format this Roth IRA update"*.

### Option C — API / Anthropic SDK

Pass `SKILL.md` as a system prompt or as part of your tool / context. Reference the template and style guide as additional context files.

## Updating the skill

When you change rules (new ticker, different DCA amount, new alert level), update:

1. `STYLE_GUIDE.md` — terminology and validation rules.
2. `TEMPLATE.md` — structural changes.
3. `examples/` — add a new dated example showing the change.
4. Bump the `version` in `SKILL.md` frontmatter.
