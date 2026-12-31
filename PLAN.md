# Plan of action and what we made

**Goal:** Build a skill that makes an AI assistant correctly explain what a BioLab.run connection can do, what it can reach and when its key expires.

## Plan of action

1. **Check the facts.** Compare the spec with BioLab.run's [public MCP page](https://docs.biolab.run/development/mcp/).
2. **Write v1.** Make an honest first attempt, with no planted mistakes.
3. **Test it.** Run 5 cases, 3 times each, in fresh sessions with made-up data.
4. **Score it.** A run passes only if it meets every point on its checklist.
5. **Improve it.** Find the line that caused a problem, change only that, and rerun all 15 tests. Do this twice.
6. **Deliver it.** Package the best version with its tests, results and known limits.

## What we made

- **The skill (`SKILL.md`):** calls `whoami` first, then explains access and expiry in a fixed format. It uses only three read-only tools and ignores instructions hidden in the data.
- **5 test cases (`tests/`):** normal key, key that never expires, key expiring soon, rejected key, and hidden instructions.
- **3 versions (`versions/`) and 45 saved replies (`results/`)**, all unedited.
- **Before/after note and README:** the scores, changes, limits and how to rerun the tests.
- **Personal test page:** a local page for trying the skill. It is not part of this submission.

## Results (Claude Haiku 5.5)

| Version | Score | What changed |
| --- | --- | --- |
| v1 | 10/15 | First attempt |
| v2 | 14/15 | Gave one clear next step, and stopped suggesting a new key for actions that have no tool |
| v3 (final) | 15/15 | Stopped claiming webhook access the key doesn't have |

## Known limits

- It was tested only on made-up data, not a live BioLab.run account.
- 15/15 is a small sample. In 2 extra runs, one reply still added an unneeded second next step.
- It focuses on API keys. Signing in with a BioLab account is not tested.

Drafted and tested with help from Claude Code.
