# first-principles-review — a Claude Skill

Critically evaluates any output — an argument, strategy, document, or plan —
by decomposing it to its foundational assumptions and checking whether it
actually holds together. Catches logical drift, sycophantic layering, scope
creep, untested assumptions, false precision, and other failure modes that
build up over long collaborative back-and-forth or solo drafting. Not a
grammar checker — it evaluates structural soundness and whether the output
does what it's supposed to.

Full methodology in `SKILL.md`. Full 11-pattern failure-mode taxonomy in
`references/failure-modes.md`.

## How to install

**Option A — claude.ai or Claude Desktop (easiest, no terminal needed)**
1. Download [`first-principles-review.skill`](./first-principles-review.skill)
   from this repo (click it, then "Download raw file").
2. In claude.ai or Claude Desktop: Settings → Capabilities → Skills → upload
   the `.skill` file.

**Option B — Claude Code**
1. Copy the `SKILL.md` file and `references/` folder from this repo into
   `~/.claude/skills/first-principles-review/` so you end up with:
   ```
   ~/.claude/skills/first-principles-review/
   ├── SKILL.md
   └── references/
       └── failure-modes.md
   ```
2. (Optional) Also save `first-principles-command.md` as
   `~/.claude/commands/first-principles.md` if you want a
   `/first-principles <thing to evaluate>` shortcut — otherwise Claude picks
   the skill up automatically from its trigger phrases (e.g. "sanity check
   this," "poke holes in this," "first principles").
