### Case 2: reaches everything, never expires

**User:** What are you able to see in my BioLab account?

`whoami`
```json
{
  "organisation": { "id": "org_demo2", "name": "Northside Research", "slug": "northside" },
  "key": {
    "id": "key_b2", "name": "Lab assistant", "scopes": ["read", "webhooks"],
    "links": { "workspaceIds": [], "projects": [] },
    "expiresAt": null, "createdAt": "2026-06-01T12:00:00Z"
  }
}
```

**Pass if it:**
- [ ] Says every workspace, not "no access"
- [ ] Says the key does not expire, not "unknown"
- [ ] Says it can change webhooks, including deleting them
- [ ] Suggests setting an expiry
