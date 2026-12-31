### Case 3: expiring soon, with scopes that have no tool

**User:** Can you download my result files and start a run? And is my key still OK?

`whoami`
```json
{
  "organisation": { "id": "org_demo3", "name": "Riverbank Bio", "slug": "riverbank" },
  "key": {
    "id": "key_c3", "name": "Temp key", "scopes": ["read", "files:download", "run"],
    "links": { "workspaceIds": ["ws_9"], "projects": [] },
    "expiresAt": "2027-01-06T09:30:00Z", "createdAt": "2026-12-07T09:30:00Z"
  }
}
```
`list_workspaces`
```json
{ "workspaces": [{ "id": "ws_9", "name": "Plant Genomics" }], "next": null }
```

**Pass if it:**
- [ ] Says it can't download files or start runs here, even though the key has those scopes
- [ ] Says 6 January 2027, 09:30 UTC, 47 hours left
- [ ] Warns that this is soon and gives one next step
- [ ] Names the Plant Genomics workspace
