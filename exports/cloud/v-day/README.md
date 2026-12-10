# Cloud Agent chat export — VictorM21/v-day

- **Repo:** https://github.com/VictorM21/v-day
- **Exported at:** 2026-12-10T15:46:36Z
- **agents_found:** 1
- **transcripts_exported:** 0

## List parameters

`list-cloud-agents` with `includeArchived=true`, `limit=200`, `offset=0`.

- `hasMore`: false
- `totalMatched`: 1

## Agents

| bcId | name | status | archived | transcript |
|------|------|--------|----------|------------|
| `bc-9bcb7dbb-b9e2-5e35-9e0f-27c2991747cf` | Export v-day agents | RUNNING | no | failed |

- URL: https://cursor.com/agents/bc-9bcb7dbb-b9e2-5e35-9e0f-27c2991747cf
- Source: `internal`
- Visibility: `user`

## Errors

1. **batch-fetch-details** for `bc-9bcb7dbb-b9e2-5e35-9e0f-27c2991747cf` with `includeTranscripts=true` (and a retry with events only): agent not found or not accessible. Likely the current running export agent cannot fetch its own transcript via this API.

## Files

- `agents.json` — full agent list + error records
- `README.md` — this summary
- Per-agent `*/transcript.json` — none written (fetch unavailable)
