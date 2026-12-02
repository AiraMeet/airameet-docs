# AI Insights API

Insights are asynchronous outputs derived from finalized transcript data by the private FastAPI AI tier and surfaced by ASP.NET Core. REST reads persisted insight resources; SignalR may notify clients when processing status changes. See [transcription](../transcription/transcription-api.md), [global API standards](../README.md), and [system architecture](../../../01-project-overview/system-architecture.md).

## Endpoint summary

| Method | Endpoint | Permission | Success |
|---|---|---|---|
| GET | `/api/meetings/{meetingId}/summary` | Active participant | 200/202 |
| GET | `/api/meetings/{meetingId}/decisions` | Active participant | 200/202 |
| GET | `/api/meetings/{meetingId}/action-items` | Active participant | 200/202 |
| GET | `/api/meetings/{meetingId}/unresolved-issues` | Active participant | 200/202 |

Bearer JWT plus active meeting membership is required. `202` indicates processing; `200` completed result (including an empty result). `401`, `403`/`404`, `404`, `429`, `500`.

## Status and response contract

Each resource includes `meetingId`, `status` (`NotStarted`, `Queued`, `Processing`, `Completed`, `Failed`), `generatedAtUtc`, `version`, and `error` only for failure. Example while pending:

```json
{"meetingId":"meet-123","status":"Processing","generatedAtUtc":null,"items":[],"error":null}
```

Failed processing returns `200` with `status=Failed` and a safe error code, or `503` only when the API itself is unavailable (proposed). Do not reveal prompts, model internals, or raw stack traces.

## Summary — GET `/summary`

`200` completed response:

```json
{"meetingId":"meet-123","status":"Completed","generatedAtUtc":"2026-11-17T17:00:00Z","language":"ar-EG","summary":"The team agreed to review the release plan.","speakerAttributions":[{"userId":"user-1","displayName":"Mona"}],"error":null}
```

Summary should use finalized transcript, support Arabic/English/code-switch content, and clearly identify attribution uncertainty.

## Decisions — GET `/decisions`

Query `page`, `pageSize`, optional `speakerUserId`. `200` paginated items: `{ "id":"dec-1","text":"Ship the beta next week.","speaker":{"userId":"user-1","displayName":"Mona"},"transcriptRange":{"startOffsetMs":1200,"endOffsetMs":3000},"confidence":0.91 }`. Validate filters; results cite source transcript offsets.

## Action items — GET `/action-items`

Query `page`, `pageSize`, optional `status`, `assigneeUserId`. Items include description, assigned user (nullable when unresolved), deadline (nullable plus timezone/precision as applicable), status, source offsets, confidence. The repository's feature docs include task extraction, user matching, deadlines, and status management; follow those contracts rather than inventing assignment certainty. Unassigned/ambiguous values remain null and require review.

## Unresolved issues — GET `/unresolved-issues`

Query `page`, `pageSize`, optional `speakerUserId`; `200` items include issue text, reason/uncertainty label, speaker/source offsets, confidence, and resolution state if supported. Exact schema and definition of unresolved require product agreement.

## Processing, retries, and failures

AI processing follows the existing async pipeline: finalized transcript input → FastAPI inference/extraction → validated result returned to ASP.NET Core → durable persistence → SignalR status notification. Interim transcript is not a stable basis for persisted insights. A retry uses the same meeting/transcript revision idempotency key; bounded retry/backoff and terminal failure are proposed. If transcript changes, insight version must identify its source revision; revision model is not defined in the current schema. Expose `Retry-After` for temporary API throttling where useful. Automatic retry schedule, manual retry endpoint, and result retention are unresolved decisions.

