# Status file format

```json
{
  "version": 1,
  "project": "acme",
  "work": [
    {
      "lead": "billing",
      "title": "invoice export",
      "stage": "waiting_for_user",
      "note": "plan",
      "updated_at": "2026-01-15T09:40:00Z"
    },
    {
      "lead": "search",
      "title": "ranking fix",
      "stage": "deploying",
      "updated_at": "2026-01-15T11:35:00Z"
    }
  ],
  "deploy_slot": {
    "state": "held",
    "lead": "search",
    "title": "ranking fix",
    "next": ["billing"]
  },
  "live": {
    "environment": "production",
    "items": [
      {
        "name": "api",
        "text": "3 commits behind",
        "updated_at": "2026-01-15T10:40:00Z"
      }
    ]
  }
}
```

- Every field in the sample is required, except `note`. Empty lists are `[]`.
- `stage`: `planning`, `waiting_for_user`, `building`, `in_review`, `on_main` (not deployed yet), `deploying` or `blocked`.
- `note`: a word or two, such as what Dhanush has to decide or which lead blocks the work.
- `deploy_slot.state`: `free` or `held`. `lead` and `title` are present only when it is `held`.
- `deploy_slot.next`: names of the leads waiting for the slot, in order.
- `live.items[].text`: shown as written.
- `updated_at`: UTC, from `date -u +%Y-%m-%dT%H:%M:%SZ`.
- An unknown `stage` or `version` is an error.
- `waiting_for_user` and `blocked` items show at the top. Each view groups the rest and keeps file order within a group.
