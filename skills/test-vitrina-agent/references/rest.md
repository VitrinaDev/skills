# test-vitrina-agent over the REST API

For an agent with a Vitrina API key and no MCP connection. Generated from Vitrina’s published OpenAPI; every operation this skill names is here, nothing else.

- Base URL `https://api.vitrinadev.com/api/v1`; every call sends `Authorization: Bearer <your API key>`; bodies are JSON.
- Where the skill writes `call_operation {operation_id, params, body}`, `params` are this table’s path and query parameters and `body` is the JSON body.
- The full contract of each operation (fields, errors, examples) is in the published spec, `GET https://api.vitrinadev.com/api/v1/docs/openapi.json`, under its `operationId`.
- A key does only what its scopes allow; «Needs» names the scopes each call requires (`a or b` = either).

| Operation | Call | What it does | Needs |
|---|---|---|---|
| `ai_agent_publish_create` | `POST /ai-agents/{id}/publish` | Atomically promote the draft onto the live runtime + snapshot a version | `ai_agents:write` |
| `ai_agent_change_requests_create` | `POST /ai-agents/{id}/change-requests` | File a change request (text or audio) | `ai_agents:read` and `corrections:write` |
