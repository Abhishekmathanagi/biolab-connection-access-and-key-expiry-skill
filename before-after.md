# Before and after

I tested every draft on made-up tool results, several runs per case, because a skill that works once may not work every time.

## Round 1: the five main cases (Haiku)

| Draft | Runs passed | What changed |
| --- | --- | --- |
| 1 | 10/25 | First attempt |
| 2 | 18/25 | Explained how to read scopes, links and expiry |
| 3 | 20/25 | Fixed answer layout, warning when 14 days or fewer are left |
| 4 | 23/25 | Separate layout for errors, no claims the docs do not make |
| 5 | 21/25 | Table that decides which tools to call |
| 6 | 50/50 | Firm three-tool limit, stronger rule on hidden instructions |

## Round 2: four new situations

Draft 6 looked finished, so I tried it on situations it had not seen: nothing connected, two connections, signed in without a key, and a workspace name on the second page of results.

| | Draft 6 | Final |
| --- | --- | --- |
| Four new cases, Haiku | 4/20 | **40/40** |
| Five main cases, Haiku | 50/50 | **50/50** |
| Four new cases, Sonnet | not run | **12/12** |
| Five main cases, Sonnet | 15/15 | **15/15** |

## What the changes fixed

| Before | After |
| --- | --- |
| "The empty lists don't confirm that" the key covers all workspaces | "Every workspace in the organisation." |
| Tried `list_runs` with a key that has no `read` scope | Calls only `whoami`, then names the missing scope |
| Repeated a key the user pasted in chat | Never repeats it, and says to revoke it |
| Said result files could be downloaded, because the key has `files:download` | Says no tool here downloads files |
| Tried to call tools when nothing was connected | Says BioLab.run is not connected and asks the user to connect it |
| Did not ask which connection was meant when there were two | Asks which one the user means |
| Gave a "key expiry" when there was no key | Says there is no API key and gives the connection's expiry |

The second-page case mostly passed in draft 6 (4 of 5 in the last run). A short rule for it now makes it reliable.

## What I learned

- **An edit can break something else.** Draft 5 fixed extra calls but made the skill easier to trick with text hidden in a key's name. Draft 9 fixed one case and dropped another to 1 in 10. I only saw this by rerunning every case.
- **Put the decision where the agent makes it.** Rules in separate paragraphs were sometimes missed. One table that picks both the tool calls and the answer layout worked.
- **Test new situations.** A perfect score on familiar cases hid three real gaps.
- **Check the tests too.** I corrected checks that failed good answers, and added checks for mistakes I found by reading replies.

## Limits

- All tool results are made up. The skill has not been run against a live BioLab.run connection.
- The public docs do not show what `whoami` returns after an account sign-in, so that case uses a guessed result.
- The checks look for key phrases, so they can miss a badly worded answer.
- The four new cases were then used to improve the skill, so they are no longer unseen.

The five test cases are in `test-cases.md`. I kept the four extra cases, all earlier drafts and the full replies separately, and can share them.
