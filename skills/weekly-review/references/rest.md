# weekly-review over the REST API

For an agent with a Vitrina API key and no MCP connection. Generated from Vitrina’s published OpenAPI; every operation this skill names is here, nothing else.

- Base URL `https://api.vitrinadev.com/api/v1`; every call sends `Authorization: Bearer <your API key>`; bodies are JSON.
- Where the skill writes `call_operation {operation_id, params, body}`, `params` are this table’s path and query parameters and `body` is the JSON body.
- The full contract of each operation (fields, errors, examples) is in the published spec, `GET https://api.vitrinadev.com/api/v1/docs/openapi.json`, under its `operationId`.
- A key does only what its scopes allow; «Needs» names the scopes each call requires (`a or b` = either).

| Operation | Call | What it does | Needs |
|---|---|---|---|
| `insights_resultados_list` | `GET /insights/resultados` | What the AI did for the agenda (any vertical) | `analytics:read` |
| `ads_briefing_list` | `GET /ads/briefing` | The briefing: ≤3 sentences about a screen’s figures | `ads:read` |
| `ads_creatives_list` | `GET /ads/creatives` | Top-performing ads (cohort-normalized creative scoring) | `ads:read` |
| `ads_measurement_list` | `GET /ads/measurement` | Measurement incidents: what stopped measuring, since when | `ads:read` |
| `ads_state_list` | `GET /ads/state` | The tenant's Vitrina Ads entitlement and delegated-key state | `ads:read` |
| `conversations_list` | `GET /conversations` | List conversations | `conversations:read` |
