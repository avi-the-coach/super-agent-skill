# super-plus-master-skill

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

| Path | What it holds | Status |
|---|---|---|
| `SKILL.md` | The entry file — identity activation. Lean by design. | ✅ live |
| `coach/` | *How* to coach: stance, method, running a coaching conversation. | 🔜 stub |
| `agile/` | Agile-planning principles. | 🔜 stub |
| `tools/super-gantt/` | Visual project analysis & control. Per-function mastery + screenshots. | 🔜 stub |
| `tools/super-vttm/` | Value Time To Market: value flow, delivery-vs-plan, forecast. | 🔜 stub |
| `tools/super-dim-view/` | Multi-dimensional view. | 🔜 stub |
| `assets/` | Shared screenshots. Each tool also has its own `assets/`. | — |

## Building it

Built **one tool at a time** — not all at once. The entry file stays lean; depth lives
in the layers. Screenshots come from the live/local SUPER+ widgets.

**Owner:** `msai-po` (part of the overall SUPER+ product; develops & maintains).
**Promotion:** Avi reviews before anything is pushed.
