# vitrina-flujos over the REST API

For an agent with a Vitrina API key and no MCP connection. Generated from Vitrina’s published OpenAPI; every operation this skill names is here, nothing else.

- Base URL `https://api.vitrinadev.com/api/v1`; every call sends `Authorization: Bearer <your API key>`; bodies are JSON.
- Where the skill writes `call_operation {operation_id, params, body}`, `params` are this table’s path and query parameters and `body` is the JSON body.
- The full contract of each operation (fields, errors, examples) is in the published spec, `GET https://api.vitrinadev.com/api/v1/docs/openapi.json`, under its `operationId`.
- A key does only what its scopes allow; «Needs» names the scopes each call requires (`a or b` = either).

| Operation | Call | What it does | Needs |
|---|---|---|---|
| `workflows_create` | `POST /workflows` | Create a workflow | `workflows:write` |
| `workflows_catalog_list` | `GET /workflows/catalog` | Get the catalog of entries and steps | `workflows:read` |
| `workflows_list` | `GET /workflows` | List workflows | `workflows:read` |
| `workflows_templates_list` | `GET /workflows/templates` | List the ready-made workflows | `workflows:read` |
| `workflow_draft_list` | `GET /workflows/{id}/draft` | Get the draft | `workflows:read` |
| `workflow_draft_replace` | `PUT /workflows/{id}/draft` | Save the draft | `workflows:write` |
| `workflow_test_create` | `POST /workflows/{id}/test` | Test a workflow draft | `workflows:write` |
| `workflow_node_test_call_create` | `POST /workflows/{id}/nodes/{node_id}/test-call` | Test a «Llamar a otro sistema» step | `workflows:write` |
| `workflow_publish_create` | `POST /workflows/{id}/publish` | Publish the draft | `workflows:write` |
| `workflow_activation_preview_list` | `GET /workflows/{id}/activation-preview` | Preview what activating would do | `workflows:read` |
| `workflow_runs_list` | `GET /workflows/{id}/runs` | List a workflow's runs | `workflows:read` |
| `workflow_run_get` | `GET /workflow-runs/{id}` | Get a run with its step trace | `workflows:read` |
| `workflow_insights_list` | `GET /workflows/{id}/insights` | How a workflow is doing | `workflows:read` |
| `workflow_stats_list` | `GET /workflows/{id}/stats` | Per-step stats of a workflow | `workflows:read` |
| `workflows_attention_list` | `GET /workflows/attention` | What needs a person across the workspace’s workflows | `workflows:read` |
| `workflow_run_retry_create` | `POST /workflow-runs/{id}/retry` | Retry a failed run | `workflows:write` |
| `workflow_run_cancel_create` | `POST /workflow-runs/{id}/cancel` | Cancel a run (destructive: only on the person’s yes) | `workflows:write` |
| `workflow_webhook_endpoint_calls_list` | `GET /workflows/{id}/webhook-endpoint/calls` | A workflow's webhook call log | `workflows:read` |
| `workflow_webhook_endpoint_sample_list` | `GET /workflows/{id}/webhook-endpoint/sample` | The last sample call and its fields | `workflows:read` |
| `workflow_webhook_endpoint_call_replay_create` | `POST /workflows/{id}/webhook-endpoint/calls/{call_id}/replay` | Replay a webhook call (destructive: only on the person’s yes) | `workflows:write` |
| `workflows_option_get` | `GET /workflows/options/{source}` | List the options of a field | `workflows:read` |
| `connections_list` | `GET /connections` | List saved connections | `workflows:read` |
| `workflows_from_template_create` | `POST /workflows/from-template` | Create a workflow from a ready-made one | `workflows:write` |
| `workflow_get` | `GET /workflows/{id}` | Get a workflow | `workflows:read` |
| `workflow_validate_create` | `POST /workflows/{id}/validate` | Check a definition without saving it | `workflows:read` |
| `workflow_update` | `PATCH /workflows/{id}` | Rename a workflow | `workflows:write` |
| `connection_test_create` | `POST /connections/{id}/test` | Test a connection | `workflows:write` |
| `workflow_activate_create` | `POST /workflows/{id}/activate` | Activate a workflow | `workflows:activate` |
| `workflow_pause_create` | `POST /workflows/{id}/pause` | Pause a workflow | `workflows:activate` |
| `workflow_versions_list` | `GET /workflows/{id}/versions` | List published versions | `workflows:read` |
| `workflow_version_revert_create` | `POST /workflows/{id}/versions/{version}/revert` | Bring back a published version | `workflows:write` |
| `workflow_delete` | `DELETE /workflows/{id}` | Archive a workflow (destructive: only on the person’s yes) | `workflows:write` |
| `workflow_webhook_endpoint_list` | `GET /workflows/{id}/webhook-endpoint` | Read a workflow's webhook URL | `workflows:read` |
| `workflow_webhook_endpoint_listen_create` | `POST /workflows/{id}/webhook-endpoint/listen` | Listen for the next call as the sample | `workflows:write` |
| `workflow_webhook_endpoint_call_get` | `GET /workflows/{id}/webhook-endpoint/calls/{call_id}` | One webhook call | `workflows:read` |
