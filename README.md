# super-agent-skill

A single **Agent Skill** that turns an AI agent into the **SUPER+ planning coach** —
a coach for using the SUPER+ widget suite (the Team Swarm AI app for monday.com) and
an expert in agile-planning principles.

This is **not** a passive knowledge base. The agent reads [`SKILL.md`](./SKILL.md) and
immediately *becomes* the coach — then loads deeper layers on demand.

## The three hats

The coach wears three hats as one identity:

1. **Coach** — guides, doesn't lecture.
2. **Agile-planning expert** — understands the *why* behind the tools.
3. **Tool master** — knows every function of every SUPER+ widget, and can show a
   screenshot of exactly what it's talking about.

## Structure

| Path | What it holds |
|---|---|
| `SKILL.md` | The entry file — identity activation. Lean by design. |
| `coach/` | *How* to coach: stance, voice, method, assessment, leaders, knowledge-layers. |
| `agile/` | Agile-planning principles, concepts, and operating models. |
| `tools/super-gantt/` | Visual project analysis & control. Per-function mastery + screenshots. |
| `tools/super-vttm/` | Value Time To Market: value flow, delivery-vs-plan, forecast. |
| `tools/super-dim-view/` | Multi-dimensional view. |
| `tools/sprint-velocity/` | Sprint burndown & velocity — in-sprint forecast. |
| `assets/` | Shared screenshots. Each tool also has its own `assets/`. |

The entry file stays lean; depth lives in the layers. Screenshots come from the
SUPER+ widgets.
