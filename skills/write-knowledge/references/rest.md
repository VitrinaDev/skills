# write-knowledge over the REST API

For an agent with a Vitrina API key and no MCP connection. Generated from Vitrina’s published OpenAPI; every operation this skill names is here, nothing else.

- Base URL `https://api.vitrinadev.com/api/v1`; every call sends `Authorization: Bearer <your API key>`; bodies are JSON.
- Where the skill writes `call_operation {operation_id, params, body}`, `params` are this table’s path and query parameters and `body` is the JSON body.
- The full contract of each operation (fields, errors, examples) is in the published spec, `GET https://api.vitrinadev.com/api/v1/docs/openapi.json`, under its `operationId`.
- A key does only what its scopes allow; «Needs» names the scopes each call requires (`a or b` = either).

| Operation | Call | What it does | Needs |
|---|---|---|---|
| `skill_replace` | `PUT /skills/{id}` | Update a skill; channel_overrides replaces the whole map when present, omit to leave adjustments untouched | `ai_agents:write` |
| `skills_create` | `POST /skills` | Create a skill (optional channel_overrides, v1 key: voice) | `ai_agents:write` |
| `ai_agent_skills_create` | `POST /ai-agents/{id}/skills` | Attach an existing skill to an agent | `ai_agents:write` |
| `kb_file_content_replace` | `PUT /kb-files/{id}/content` | Replace a knowledge file with a new version | `kb:write` |
| `kb_files_create` | `POST /kb-files` | Upload a knowledge file | `kb:write` |
| `ai_agent_knowledge_create` | `POST /ai-agents/{id}/knowledge` | Upload a new file, or attach an existing one | `ai_agents:write` |
| `kb_files_generate_from_url_create` | `POST /kb-files/generate-from-url` | Draft a document from a URL (synchronous) | `kb:write` |
| `kb_files_list` | `GET /kb-files` | List the workspace’s knowledge files | `kb:read` |
| `kb_file_reingest_create` | `POST /kb-files/{id}/reingest` | Re-chunk and re-embed a file | `kb:write` |
