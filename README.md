# BioLab.run connection access and key expiry skill

An agent skill that explains what a BioLab.run connection can do and when its key expires. It uses only three read-only tools from the [public MCP page](https://docs.biolab.run/development/mcp/): `whoami`, `list_workspaces` and `list_projects`.

## Files

- [`explain-connection/SKILL.md`](explain-connection/SKILL.md): the skill
- [`test-cases.md`](test-cases.md): five test cases with made-up tool results
- [`before-after.md`](before-after.md): what each round of changes fixed, with test results and limits

## Try it

Give any AI assistant the text of `SKILL.md`, then paste the shared preamble and one case from `test-cases.md`.

All names, ids, keys and tool results are made up. The skill has not been tested on a live BioLab.run connection. It was drafted and tested with help from Claude Code.
