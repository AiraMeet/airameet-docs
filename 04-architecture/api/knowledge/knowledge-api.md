# Knowledge API

Knowledge APIs expose only content the caller is authorized to read. Search spans historical meeting-derived knowledge, not unrestricted organizational data. Current architecture does not define a knowledge store/index or entity schema; endpoints and relationship representation below are proposed contracts. See [meeting authorization](../auth/authorization.md), [AI insights](../ai-insights/ai-insights-api.md), and [global API standards](../README.md).

## Endpoint summary

| Method | Endpoint | Permission | Success |
|---|---|---|---|
| GET | `/api/knowledge` | Authenticated; only authorized records | 200 |
| GET | `/api/knowledge/search` | Authenticated; search scoped to authorized records | 200 |
| GET | `/api/knowledge/{knowledgeId}` | Access to source meeting(s) | 200 |
| GET | `/api/meetings/{meetingId}/knowledge` | Active participant or historical access policy | 200 |

All require bearer JWT. An inaccessible record is returned as `404` to prevent identifier probing (proposed). Errors: `400`, `401`, `404`, `413` query too broad, `429`, `500`.

## List knowledge — GET `/api/knowledge`

Query `page`, `pageSize`, `type=summary|decision|action_item|issue`, `meetingId`, `fromUtc`, `toUtc`, `sort=createdAtUtc`. `200` shared paginated envelope. Example item:

```json
{"id":"know-1","type":"decision","title":"Beta release next week","excerpt":"The team agreed...","meeting":{"id":"meet-123","title":"Release planning"},"sourceRange":{"startOffsetMs":1200,"endOffsetMs":3000},"createdAtUtc":"2026-11-17T17:00:00Z"}
```

Every item must be filtered by caller access before pagination/count to avoid leaking existence through totals. Validate range and enums.

## Search — GET `/api/knowledge/search`

Query required `q` (trimmed, 1–300 chars), plus `page`, `pageSize`, optional types/date range/meeting ID. `200` returns items with `relevance` (normalized score 0–1; ranking algorithm not specified), highlighted excerpt (escaped), meeting reference, source offsets, and relationships. Example:

```json
{"query":"beta release","items":[{"knowledgeId":"know-1","type":"decision","relevance":0.92,"excerpt":"...beta release next week...","meeting":{"id":"meet-123","title":"Release planning"},"related":[{"id":"task-7","type":"action_item"}]}],"page":1,"pageSize":20,"totalItems":1,"totalPages":1}
```

Search across historical meetings is limited to meetings the user is authorized to access; do not rank unauthorized records then filter only after returning counts/snippets. `400` invalid query/filter, `429` rate limit, `500` search failure. Index technology is intentionally unspecified.

## Details — GET `/api/knowledge/{knowledgeId}`

No body; `200` returns full knowledge item plus links to source meeting, transcript offset/segment, related decisions/action items, and generation metadata where available. Verify authorization against every source reference; derived content must not widen source access. `401`, concealed `404`, `500`.

## Meeting knowledge — GET `/api/meetings/{meetingId}/knowledge`

Active participant or permitted historical meeting member (historical access policy needs decision). Query `type`, `page`, `pageSize`; `200` paginated knowledge generated from that meeting. Validate meeting and scope. `401`, `404` concealed/inexistent, `400`, `500`.

## Relationship and access model

Knowledge can reference a meeting, transcript segment/range, speaker, decision, or action item. A decision may relate to multiple action items; an action item may reference the decision/source range that generated it. These are API-level conceptual links, not claims that database relations already exist. Enforce source meeting access on each response and search result. Redaction/deletion propagation and organization-wide roles are not defined; this contract introduces no global Admin/Member role.

