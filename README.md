# skills

Claude Code skills I use. Each directory is one skill, holding a `SKILL.md`
with YAML frontmatter that Claude Code reads to decide when to load it.

## Skills

| Skill | What it does |
|---|---|
| [prompt-optimizer](prompt-optimizer/) | Rewrites a rough prompt into a structured, testable one. Classifies the task (generation / extraction / execution) and the destination (chat message / system prompt / agent task) first, then picks the template that fits, and offers to run the result so you can see whether it actually works. |

## Install

Clone anywhere, then symlink the skills you want into `~/.claude/skills/`:

```bash
git clone https://github.com/gc1201/skills.git
ln -s "$PWD/skills/prompt-optimizer" ~/.claude/skills/prompt-optimizer
```

Claude Code picks up new skills at session start. A skill turned off in
`skillOverrides` in `~/.claude/settings.json` stays hidden even once the
directory is present.
