# analyze-business over the REST API

For an agent with a Vitrina API key and no MCP connection. Generated from Vitrina’s published OpenAPI; every operation this skill names is here, nothing else.

- Base URL `https://api.vitrinadev.com/api/v1`; every call sends `Authorization: Bearer <your API key>`; bodies are JSON.
- Where the skill writes `call_operation {operation_id, params, body}`, `params` are this table’s path and query parameters and `body` is the JSON body.
- The full contract of each operation (fields, errors, examples) is in the published spec, `GET https://api.vitrinadev.com/api/v1/docs/openapi.json`, under its `operationId`.
- A key does only what its scopes allow; «Needs» names the scopes each call requires (`a or b` = either).

| Operation | Call | What it does | Needs |
|---|---|---|---|
| `ai_agents_list` | `GET /ai-agents` | List AI agents | `ai_agents:read` |
| `conversations_list` | `GET /conversations` | List conversations | `conversations:read` |
| `conversation_agent_turn_list` | `GET /conversations/{id}/agent-turn` | Inspect the exact state the AI agent would receive | `conversations:read` |
| `ai_agent_change_requests_create` | `POST /ai-agents/{id}/change-requests` | File a change request (text or audio) | `ai_agents:read` and `corrections:write` |
| `conversation_messages_list` | `GET /conversations/{id}/messages` | Paginated message playback | `conversations:read` |
| `conversation_export_list` | `GET /conversations/{id}/export` | Export the whole conversation (json \| markdown) | `conversations:read` |
| `conversation_ai_status_list` | `GET /conversations/{id}/ai-status` | Why the AI is silent on this conversation | `conversations:read` |
| `lead_conversations_list` | `GET /leads/{id}/conversations` | List the conversations this opportunity spans | `leads:read` |
| `lead_interests_list` | `GET /leads/{id}/interests` | List what a lead concretely wants | `leads:read` |
| `ai_agent_tools_list` | `GET /ai-agents/{id}/tools` | List tools registered to this AI agent | `ai_agents:read` |
| `conversation_handoff_feedback_create` | `POST /conversations/{id}/handoff-feedback` | The assigned human's answer to "could the agent have avoided this handoff?" | `conversations:write` |
