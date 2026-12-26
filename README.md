# Scalpel: remove what your change replaced

Coding agents add the new path and leave the old one behind, often as a quiet fallback. The tests still pass, because they check that the new behaviour works and never that the old behaviour is gone.

Scalpel is a skill that makes a replacement incomplete until every superseded item has a disposition: removed, kept for a cited requirement, or kept because a dependency is still unverified.

It also guards the other direction. Public exports, config-driven lookups and stored formats are checked before anything is deleted, and "not safe to delete" is a valid result.

## Install

Copy [SKILL.md](SKILL.md) into a `scalpel` folder in your agent's skills directory:

| Agent | Path |
| --- | --- |
| Claude Code | `~/.claude/skills/scalpel/SKILL.md` |
| Codex | `~/.codex/skills/scalpel/SKILL.md` |
| Hermes | `<hermes home>/skills/scalpel/SKILL.md` |

Agents skip cleanup nobody asks for, so add the trigger to your global instructions:

> A change that replaces or retires functionality is not done until you have followed `scalpel` and reported what happened to the old implementation.

## Works with

Scalpel stands alone. It fits beside [Kritic](https://github.com/TmRxJD/kritic): where a repository has a work contract, add a check that the removed names are gone. Pair it with a code-construction skill for what goes in, and a session skill for which decisions still hold.

## License

Apache 2.0. See [LICENSE](LICENSE).
