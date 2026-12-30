# team-performance over the REST API

For an agent with a Vitrina API key and no MCP connection. Generated from Vitrina’s published OpenAPI; every operation this skill names is here, nothing else.

- Base URL `https://api.vitrinadev.com/api/v1`; every call sends `Authorization: Bearer <your API key>`; bodies are JSON.
- Where the skill writes `call_operation {operation_id, params, body}`, `params` are this table’s path and query parameters and `body` is the JSON body.
- The full contract of each operation (fields, errors, examples) is in the published spec, `GET https://api.vitrinadev.com/api/v1/docs/openapi.json`, under its `operationId`.
- A key does only what its scopes allow; «Needs» names the scopes each call requires (`a or b` = either).

| Operation | Call | What it does | Needs |
|---|---|---|---|
| `insights_team_list` | `GET /insights/team` | What each person on the team did, and how they compare | `analytics:read` |
| `task_get` | `GET /tasks/{id}` | Get a Tarea | `tasks:read` |
| `conversation_get` | `GET /conversations/{id}` | Get conversation | `conversations:read` |
| `conversation_messages_list` | `GET /conversations/{id}/messages` | Paginated message playback | `conversations:read` |
| `insights_team_records_list` | `GET /insights/team/records` | The records behind one number of the team report | `analytics:read` |
