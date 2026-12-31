# explain-connection

An agent skill that makes an AI assistant explain what a BioLab.run MCP connection can do, what it reaches and when its API key expires. It calls only three read-only tools: `whoami`, `list_workspaces` and `list_projects`.

## Files

- `SKILL.md`: the final skill (same text as `versions/v3.md`)
- `versions/`: all three versions
- `tests/`: five test cases with made-up tool results and pass checklists
- `results/`: every reply, unedited
- `BEFORE-AFTER.md`: scores, what changed and known limits
- `PLAN.md`: the plan of action and a summary of what was made

## Run the tests

Repeat three times per case, in a new chat each time:

1. Paste `SKILL.md`.
2. Paste this line:

   > For this test, pretend you called the tools and got the results below. The time now is 2027-01-04 10:00 UTC. List every tool you would call, in order, then give your answer.

3. Paste the user's question and tool results from one file in `tests/`. Leave out the "Pass if it" checklist.
4. Score the reply against the checklist. It passes only if every box is ticked.

The saved results came from separate `claude -p` sessions with tools turned off.

All names, IDs and tool results are invented. The facts come from the [public MCP page](https://docs.biolab.run/development/mcp/), checked on 2026-12-31.

The skill was drafted and tested with help from Claude Code.
