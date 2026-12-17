# `.iubenda/baseline.json`

The skill's own file (code changes are separate, applied only when the user selects them). It records what setup found, so a future CI job can compare against it without credentials. Write it only after the user says yes, and only from `setup` or `setup --refresh`. The developer commits it.

## Schema

`generated_at` is the actual current time in UTC, read from the system (`date -u +%Y-%m-%dT%H:%M:%SZ`), never estimated or rounded.

```json
{
  "schema_version": 1,
  "generated_at": "2026-11-10T15:04:05Z",
  "generated_by": "iubenda-code setup",
  "rules_version": "<first line date or git short SHA of rules/services.yaml, if known>",
  "site": {
    "id": "1234567",
    "public_id": "12345678",
    "embed": "unified",
    "embed_location": "index.html:8"
  },
  "detected": [
    {
      "key": "google-maps",
      "iubenda_service_id": 178,
      "loader": "iframe",
      "locations": ["where/index.html:12"],
      "gated": false
    }
  ],
  "declared": [2110, 335, 179, 289, 84, 2482, 538, 178],
  "declared_custom": ["Vercel Web Analytics"]
}
```

- `embed`: `unified` or `legacy`.
- `declared`: catalogue IDs in the policy **after** the writes made during this setup.
- `declared_custom`: names of custom services, if any.
- **No personal data:** no owner, email, address, business country or audience.

## In review

Review always reads the live policy through the MCP and never updates this file. Suggest `/iubenda-code setup --refresh` if the review changed the policy or the file looks out of date.
