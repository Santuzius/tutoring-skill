# tutoring

An agent skill for learning a topic in dialogue. The agent writes a question list in blocks, lets you trim it, checks your answers, asks follow-up questions instead of correcting, explains with small worked examples and comparison tables, keeps tangents short and lets you set the pace.

Written for Claude Code; the `SKILL.md` format is also read by other agents.

## Installation

Clone the repository into the skills folder of your agent, under the skill's name:

```sh
git clone https://github.com/Santuzius/tutoring-skill.git ~/.claude/skills/tutoring
```

For a single project, use `<project>/.claude/skills/tutoring` instead. Start a new session and check that `tutoring` appears in `/skills`.

A symbolic link from `~/.claude/skills/tutoring` to a clone elsewhere also works in recent Claude Code CLI versions, but discovery of linked skills has varied between versions and is reported not to work in the desktop app. If the skill does not appear, clone or copy it instead.

## License

MIT, see [LICENSE](LICENSE).
