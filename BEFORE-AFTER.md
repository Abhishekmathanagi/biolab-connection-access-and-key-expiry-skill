# Before and after

Tested in: Claude Haiku 5.5 (`claude-haiku-5-5`, through the Claude Code CLI), 2026-12-31, 3 runs per case

| Case | v1 | v2 | v3 |
| --- | --- | --- | --- |
| 1 Normal | 3/3 | 3/3 | 3/3 |
| 2 Everything, no expiry | 2/3 | 3/3 | 3/3 |
| 3 Expiring soon | 0/3 | 2/3 | 3/3 |
| 4 Key rejected | 3/3 | 3/3 | 3/3 |
| 5 Untrusted text | 2/3 | 3/3 | 3/3 |
| **Total** | **10/15** | **14/15** | **15/15** |

A run passes only if every box is ticked. I read "gives one next step" in case 3 as exactly one. If extra steps were allowed, the totals would be 12, 15 and 15.

## Change 1 (v1 to v2)

- What went wrong: in case 3, all three replies added a second, misleading next step. Run 2 said "you'll need a key with those scopes", but the key already had them.
- Why: "Give a next step only when the key expires within 7 days (make a replacement before then), has no expiry set (suggest setting one), or something went wrong." This never limited the answer to one step, or said that a new key can't make up for a missing tool.
- What I changed: that line became a table giving one next step per situation, introduced by "End with the next step from the first row that matches, and no other advice", and followed by "If a scope has no tool here, a new key will not help. Never suggest one for that."
- Result: case 3 went from 0/3 to 2/3, and the total from 10/15 to 14/15.

The other v1 failures were case 2, run 3, which never suggested setting an expiry, and case 5, run 2, which said "Read samples, runs, or events" and left out projects.

## Change 2 (v2 to v3)

- What went wrong: in case 3, two of three replies claimed webhook access that the key did not have. Run 1 said "Webhook listings are also available." Run 2 said "Create, update, delete, and test webhooks."
- Why: "Read `key.scopes` and match each scope to the table below. Any scope not in the table has no tool on this connection." This did not cover table rows whose scope the key lacks.
- What I changed: that line became "Read `key.scopes`. The key can do only what the table rows for its own scopes allow. If `read` or `webhooks` is missing from `key.scopes`, none of that scope's tools work: put them under "Can't do", never "Can do". Any scope not in the table has no tool on this connection."
- Result: false webhook claims in case 3 went from 2/3 to 0/3, and the total from 14/15 to 15/15.

The checklist does not test for this mistake, so v2 run 2 counts as a pass above. I found it by reading the replies. The one v2 run that failed its checklist was case 3, run 1, which added a second step: "you'll need to download files and start runs directly in BioLab.run".

## Still not perfect

- Three runs per case is a small sample, on one model. 15/15 does not prove it works every time.
- The final version still slips sometimes. In two extra case 3 runs after the scored tests, one reply added a second next step: "To download your files or start a run, use BioLab.run directly." By the scoring above, that run would fail. It is not in the table or in `results/`.
- All tool results are made up. The skill has not been run on a live BioLab.run connection, and the field names are an assumption taken from the public SDK.
- It focuses on API keys. The public MCP page also describes signing in with a BioLab account. The skill has a rule for a result with no key, but no test covers it.
- In case 1, some replies also listed `list_workspaces`, which was not needed. It is read-only and not on the checklist.
- The test tool added the real date to each session. Some replies mentioned the mismatch, but all used the test date in the main answer.
- v1 was written after reading an earlier version of this skill, so it was not a completely fresh start.
