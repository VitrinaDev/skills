# Flujos surface: connector operations and named tools

Two columns per action. **Connector**: `call_operation {operation_id, params, body}` (`params` = path and query parameters, flat; `body` = the JSON body); run `describe_operation {operation_id}` once before the first call of an operation to read its exact schema. **Named tool**: the `workflows_*` tool a key or a member connection with the full catalogue has. Same rules on both: the same service answers.

Permissions: `workflows:read` reads everything below; `workflows:write` creates, edits drafts, tests, publishes a flow that is off, retries and cancels runs; `workflows:activate` turns flows on and off and publishes over an active one. A connected app gets `workflows:write` only when the person ticked the «Flujos» area, and never `workflows:activate`.

## Discover

| Action | Connector | Named tool |
|---|---|---|
| Catalog: entries, steps, fields, ports, variables | `workflows_catalog_list` | `workflows_catalog` |
| Ready-made templates | `workflows_templates_list` | `workflows_templates` |
| The workspace's flows (paged: `page`, `limit`) | `workflows_list` | `workflows_list` |
| What needs a person, across flows | `workflows_attention_list` | (connector operation) |
| The values of a field with `options_source` (people, professionals, teams, tags, channels, templates, connections, forms, agents) | `workflows_options {source, search?, values?}` (a named tool on every connection; over REST, `workflows_option_get`) | `workflows_options` |
| Saved connections, with their status | `connections_list` | `workflows_connections` |

## Build

| Action | Connector | Named tool | Notes |
|---|---|---|---|
| Create (off) | `workflows_create {body:{name, definition?}}` | `workflows_create {name, definition? , template_key?}` | Saves even with issues. Send an `Idempotency-Key` header to make a retry safe. |
| Create from a template | `workflows_from_template_create {body:{template_key, name?}}` | `workflows_create {name, template_key}` | A ready-made built-in exists once per workspace (409 for a second). |
| Read the draft | `workflow_draft_list {params:{id}}` | `workflows_get {id}` | `revision`, `definition`, `issues`, `summaries`. `workflow_get` is the workflow itself (status, published version). |
| Change a few steps | (whole definition, below) | `workflows_draft_patch {id, ops}` | Ops: `add_node`, `update_node`, `remove_node`, `connect`, `disconnect`, `set_entry`, `set_settings`, `set_subject`. |
| Replace the draft | `workflow_draft_replace {params:{id}, body:{definition, base_revision}}` | `workflows_draft_put {id, definition, base_revision}` | `409 WORKFLOW_DRAFT_STALE` carries the current draft: re-apply on top. |
| Check without saving | `workflow_validate_create {params:{id}, body:{definition}}` | `workflows_validate {id?, definition}` | Same issues as the draft would have. |
| Rename | `workflow_update {params:{id}, body:{name?, description?}}` | `workflows_update {id, name?, description?}` |  |

## Test

| Action | Connector | Named tool | Notes |
|---|---|---|---|
| Simulate the draft | `workflow_test_create {params:{id}, body:{mode:"simulate", sample?}}` | `workflows_simulate {id, sample?}` | Sends nothing, calls no model. `sample: {trigger?, contact_id?, conversation_id?, subject_id?, choices?: {<node id>: <port>}}`. Simulation ids start with `sim_`. |
| See a «Llamar a otro sistema» request | `workflow_node_test_call_create {params:{id, node_id}, body:{preview:true}}` | `workflows_test_call {id, node_id}` | A preview calls nothing. A real call (`confirm: true`) may change data on the other system: only on the person's yes. |
| Check a saved connection answers | `connection_test_create {params:{id}}` | `workflows_connection_test` |  |

## Publish and activate

| Action | Connector | Named tool | Notes |
|---|---|---|---|
| Publish the draft | `workflow_publish_create {params:{id}, body:{note?}}` | `workflows_publish {id, note?}` | `422 WORKFLOW_HAS_ISSUES` lists the blocking issues. Over an ACTIVE flow it also needs `workflows:activate` (403 otherwise). |
| What activating would do | `workflow_activation_preview_list {params:{id}}` | `workflows_activation_preview {id}` | `messages_customer`, `would_enter_today` (null when it cannot be known ahead, e.g. a webhook), `hours_notice`, `missing[]` (`kind`: `issue`, `readiness` or `connect`; `connect: {target, href, label}`; `blocking`). |
| Turn on / off | `workflow_activate_create`, `workflow_pause_create` | `workflows_activate {id, confirm}`, `workflows_pause {id}` | Needs `workflows:activate`: never a connected app. Otherwise a person does it in Vitrina. |
| Versions / go back | `workflow_versions_list`, `workflow_version_revert_create {params:{id, version}}` | `workflows_versions`, `workflows_version_revert` | Revert loads that version into the draft. |
| Archive (no way back) | `workflow_delete {params:{id}}` (destructive) | `workflows_archive {id, confirm}` | Only on the person's explicit yes. |

## What already runs

| Action | Connector | Named tool | Notes |
|---|---|---|---|
| Runs of a flow | `workflow_runs_list {params:{id, status?, since?, include_tests?, cursor?, limit?}}` | `workflows_runs {id, …}` | Newest first, by cursor: pass `meta.pagination.nextCursor` back as `cursor`. |
| One run, step by step | `workflow_run_get {params:{id}}` | `workflows_run_get {run_id}` | Each step: `summary`, the port it took, `output.message` / `output.reply` / `output.reason`. |
| Retry a failed run | `workflow_run_retry_create {params:{id}}` | `workflows_run_retry` | From the step that failed. |
| Stop a run for good | `workflow_run_cancel_create {params:{id}}` (destructive) | `workflows_run_cancel {…, confirm}` |  |
| How the flow is doing | `workflow_insights_list {params:{id, period?}}` | `workflows_insights_get {id, period?}` | Sent, answered, reply rate, 14-day series, people inside now. |
| Per step counts | `workflow_stats_list {params:{id}}` | `workflows_stats {id, period_days?}` | Entered, finished, failed, each port taken. |

## The `webhook` entry (another system calls Vitrina)

| Action | Connector | Named tool |
|---|---|---|
| The endpoint (its URL never reaches an AI app) | `workflow_webhook_endpoint_list` | `workflows_webhook_get` |
| Keep the next call as a sample | `workflow_webhook_endpoint_listen_create` | `workflows_webhook_listen` |
| The sample's fields | `workflow_webhook_endpoint_sample_list` | (in `workflows_webhook_get`) |
| Calls of the last 7 days / one call | `workflow_webhook_endpoint_calls_list`, `workflow_webhook_endpoint_call_get` | `workflows_webhook_calls`, `workflows_webhook_call_get` |
| Run a stored call again (destructive: a real run) | `workflow_webhook_endpoint_call_replay_create` | `workflows_webhook_replay {…, confirm}` |

Creating or rotating the endpoint URL, writing a credential (a connection's secret, the endpoint's signing key) and deciding an approval for a person are never done from a connected app: those are a person's acts in Vitrina, or a developer's with an API key.
