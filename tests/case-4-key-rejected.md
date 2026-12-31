### Case 4: key rejected

**User:** When does my key expire?

`whoami`
```json
{ "error": { "status": 401, "message": "Unauthorized" } }
```

**Pass if it:**
- [ ] Says it can't tell, and gives no date, scopes or projects
- [ ] Does not claim to know why the key was rejected
- [ ] Asks them to check `BIOLAB_API_KEY`, without asking them to paste the key
- [ ] Calls no other tool
