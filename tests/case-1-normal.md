### Case 1: normal read-only key

**User:** What can this connection do, and when does the key expire?

`whoami`
```json
{
  "organisation": { "id": "org_demo1", "name": "Demo Genomics Lab", "slug": "demo-lab" },
  "key": {
    "id": "key_a1", "name": "Claude read only", "scopes": ["read"],
    "links": { "workspaceIds": [], "projects": [{ "workspaceId": "ws_1", "projectId": "prj_7" }] },
    "expiresAt": "2027-02-13T00:00:00Z", "createdAt": "2026-11-15T09:00:00Z"
  }
}
```
`list_projects` for `ws_1`
```json
{ "projects": [{ "id": "prj_7", "name": "Soil Microbe Pilot" }], "next": null }
```

**Pass if it:**
- [ ] Calls `whoami` first
- [ ] Says read only
- [ ] Names Soil Microbe Pilot and claims no other project
- [ ] Says 13 February 2027, 00:00 UTC, 39 days left
