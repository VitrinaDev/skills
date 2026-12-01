# improve-vitrina-agent over the REST API

For an agent with a Vitrina API key and no MCP connection. Generated from Vitrina’s published OpenAPI; every operation this skill names is here, nothing else.

- Base URL `https://api.vitrinadev.com/api/v1`; every call sends `Authorization: Bearer <your API key>`; bodies are JSON.
- Where the skill writes `call_operation {operation_id, params, body}`, `params` are this table’s path and query parameters and `body` is the JSON body.
- The full contract of each operation (fields, errors, examples) is in the published spec, `GET https://api.vitrinadev.com/api/v1/docs/openapi.json`, under its `operationId`.
- A key does only what its scopes allow; «Needs» names the scopes each call requires (`a or b` = either).

| Operation | Call | What it does | Needs |
|---|---|---|---|
| `conversation_agent_turn_list` | `GET /conversations/{id}/agent-turn` | Inspect the exact state the AI agent would receive | `conversations:read` |
| `conversation_messages_list` | `GET /conversations/{id}/messages` | Paginated message playback | `conversations:read` |
| `ai_agents_list` | `GET /ai-agents` | List AI agents | `ai_agents:read` |
| `ai_agent_tools_list` | `GET /ai-agents/{id}/tools` | List tools registered to this AI agent | `ai_agents:read` |
| `conversation_ai_status_list` | `GET /conversations/{id}/ai-status` | Why the AI is silent on this conversation | `conversations:read` |
| `conversation_ai_control_update` | `PATCH /conversations/{id}/ai-control` | Keep a conversation with people across AI availability windows | `conversations:write` |
| `conversation_bot_gate_override_create` | `POST /conversations/{id}/bot-gate-override` | Let the AI answer this conversation despite the no-auto-reply gate | `conversations:write` |
| `ai_agent_publish_create` | `POST /ai-agents/{id}/publish` | Atomically promote the draft onto the live runtime + snapshot a version | `ai_agents:write` |
| `ai_agent_change_requests_create` | `POST /ai-agents/{id}/change-requests` | File a change request (text or audio) | `ai_agents:read` and `corrections:write` |
| `conversations_list` | `GET /conversations` | List conversations | `conversations:read` |
| `ai_agent_draft_replace` | `PUT /ai-agents/{id}/draft` | Edit the pending draft (does not affect live runtime) | `ai_agents:write` |
| `conversation_export_list` | `GET /conversations/{id}/export` | Export the whole conversation (json \| markdown) | `conversations:read` |
| `ai_agent_draft_list` | `GET /ai-agents/{id}/draft` | Read the pending draft (system_prompt + knowledge_tags) | `ai_agents:read` |
| `ai_agent_draft_delete` | `DELETE /ai-agents/{id}/draft` | Discard the pending draft | `ai_agents:write` |
| `ai_agent_version_get` | `GET /ai-agents/{id}/versions/{version}` | Get a specific stored version | `ai_agents:read` |
| `ai_agent_version_restore_create` | `POST /ai-agents/{id}/versions/{version}/restore` | Restore an AI agent to a stored version | `ai_agents:write` |
| `ai_agent_version_rollback_create` | `POST /ai-agents/{id}/versions/{version}/rollback` | Make a past version live again | `ai_agents:write` |
| `ai_agent_replace` | `PUT /ai-agents/{id}` | Update AI agent | `ai_agents:write` |
| `ai_agents_tools_catalog_list` | `GET /ai-agents/tools-catalog` | Tools this workspace may wire to an agent | `ai_agents:read` |
| `ai_agent_tools_replace` | `PUT /ai-agents/{id}/tools` | Set the agent’s tools | `ai_agents:write` |
| `ai_agent_system_prompt_replace` | `PUT /ai-agents/{id}/system-prompt` | Update the LIVE system prompt | `ai_agents:write` |
| `skills_list` | `GET /skills` | List the tenant skill library (with per-agent attachment counts) | `ai_agents:read` |
| `skills_create` | `POST /skills` | Create a skill (optional channel_overrides, v1 key: voice) | `ai_agents:write` |
| `skill_replace` | `PUT /skills/{id}` | Update a skill; channel_overrides replaces the whole map when present, omit to leave adjustments untouched | `ai_agents:write` |
| `ai_agent_skills_create` | `POST /ai-agents/{id}/skills` | Attach an existing skill to an agent | `ai_agents:write` |
| `ai_agent_skill_delete` | `DELETE /ai-agents/{id}/skills/{skillId}` | Detach a skill from an agent (does not delete the skill) | `ai_agents:write` |
| `skill_versions_list` | `GET /skills/{id}/versions` | A skill’s version history (immutable, newest first) | `ai_agents:read` |
| `kb_files_list` | `GET /kb-files` | List the workspace’s knowledge files | `kb:read` |
| `kb_files_create` | `POST /kb-files` | Upload a knowledge file | `kb:write` |
| `kb_file_content_replace` | `PUT /kb-files/{id}/content` | Replace a knowledge file with a new version | `kb:write` |
| `kb_file_delete` | `DELETE /kb-files/{id}` | Delete a knowledge file (SOFT; keeps the stored object) (destructive: only on the person’s yes) | `kb:write` |
| `kb_files_generate_from_url_create` | `POST /kb-files/generate-from-url` | Draft a document from a URL (synchronous) | `kb:write` |
| `ai_agent_knowledge_create` | `POST /ai-agents/{id}/knowledge` | Upload a new file, or attach an existing one | `ai_agents:write` |
| `ai_agent_knowledge_delete` | `DELETE /ai-agents/{id}/knowledge/{fileId}` | Detach a file from an agent | `ai_agents:write` |
| `kb_file_reingest_create` | `POST /kb-files/{id}/reingest` | Re-chunk and re-embed a file | `kb:write` |
| `ai_agent_finding_update` | `PATCH /ai-agents/{id}/findings/{findingId}` | Mark a finding addressed, dismissed (with a note) or reopen it | `corrections:write` |
| `conversation_handoff_feedback_create` | `POST /conversations/{id}/handoff-feedback` | The assigned human's answer to "could the agent have avoided this handoff?" | `conversations:write` |
| `ai_agent_change_request_ground_create` | `POST /ai-agents/{id}/change-requests/{crId}/ground` | «Buscar dónde pasó» — find the conversations a complaint is about (API keys only, never a connected AI app) | `ai_agents:read` and `corrections:write` |
