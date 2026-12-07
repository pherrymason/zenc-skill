# zenc-skill

A [Claude Code](https://claude.com/claude-code) skill for writing
[Zen C](https://github.com/zenc-lang-ce/zenc): syntax and idioms verified
against the `zc` compiler, compiler gotchas with their workarounds, and an
Odin → Zen C mapping.

- `SKILL.md`: what was verified with `zc` (when it disagrees with the docs,
  this file wins).
- `references/tour.md`: the official language tour, condensed.

## Install

Clone it into a skills folder, for one project or for all of them:

```sh
git clone https://github.com/pherrymason/zenc-skill .claude/skills/zenc-lang
git clone https://github.com/pherrymason/zenc-skill ~/.claude/skills/zenc-lang
```

Claude Code loads it when it writes or debugs `.zc` code, or with
`/zenc-lang`.
