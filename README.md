# conduct

A Claude Code skill. One Opus session acts as the conductor: it plans, writes briefs, reads diffs and decides. Two Haiku scouts search, read and run tests. One Sonnet builder makes every edit.

- With herdr (terminal `herdr` or the desktop app with `herdr-app` and `hc`), the crew runs as separate Claude sessions in their own panes.
- Without herdr, the same crew runs as subagents inside the one session.

## Install

```bash
git clone https://github.com/ltpie123/conduct-skill
mkdir -p ~/.claude/skills
cp -r conduct-skill/conduct ~/.claude/skills/
```

Then, in an Opus session, type `/conduct` followed by the task.

## Skills it hands to workers

Each brief tells the worker which skills to load. The skill names these, from other plugins:

- `mattpocock-skills` (diagnosing-bugs, research, codebase-design, tdd, grilling, to-spec, wayfinder, pr, writing-for-agents)
- `ponytail` (ponytail, ponytail-review, ponytail-audit)
- `impeccable` (UI work)

Without them, edit the table in section 3 of `SKILL.md` to the skills you have, or write `SKILLS: none` in the briefs.
