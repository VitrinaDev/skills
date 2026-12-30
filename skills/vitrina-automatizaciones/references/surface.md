# Automatizaciones surface: connector operations and named tools

Two columns per action. **Connector**: `call_operation {operation_id, params, body}` (`params` = path and query parameters, flat; `body` = the JSON body); run `describe_operation {operation_id}` once before the first call of an operation to read its exact schema. **Named tool**: the `workflows_*` tool a key or a member connection with the full catalogue has. Same rules on both: the same service answers.

Permissions: `workflows:read` reads everything below; `workflows:write` creates, edits drafts, tests, publishes an automation that is off, retries and cancels runs; `workflows:activate` turns automations on and off and publishes over an active one. A connected app gets `workflows:write` only when the person ticked the «Automatizaciones» area, and `workflows:activate` only with the area «Encender y pausar automatizaciones» (off by default; a connection made before 2026-12-17 does not have it until its owner switches it on in «Tus conexiones»). From a connected app every switch-on and every publish over an active automation needs `confirm: true` after the person's yes.

## Discover

| Action | Connector | Named tool |
|---|---|---|
| Catalog: entries, steps, fields, ports, variables | `workflows_catalog_list` | `workflows_catalog` |
| Ready-made templates | `workflows_templates_list` | `workflows_templates` |
| The workspace's automations (paged: `page`, `limit`) | `workflows_list` | `workflows_list` |
| What needs a person, across automations | `workflows_attention_list` | (connector operation) |
| How every automation is doing, and the core automations to turn on | `workflows_home_list` | `workflows_home_get` |
| The values of a field with `options_source` (people, professionals, teams, tags, channels, templates, connections, forms, agents) | `workflows_options {source, search?, values?}` (a named tool on every connection; over REST, `workflows_option_get`) | `workflows_options` |
| Saved connections, with their status | `connections_list` | `workflows_connections` |

## Build

| Action | Connector | Named tool | Notes |
|---|---|---|---|
| Create (off) | `workflows_create {body:{name, definition?}}` | `workflows_create {name, definition? , template_key?}` | Saves even with issues. Send an `Idempotency-Key` header to make a retry safe. |
| Create from a template | `workflows_from_template_create {body:{template_key, name?}}` | `workflows_create {name, template_key}` | A ready-made built-in exists once per workspace (409 for a second). |
| Read the draft | `workflow_draft_list {params:{id}}` | `workflows_get {id}` | `revision`, `definition`, `issues`, `summaries`. `workflow_get` is the automation itself (status, published version). |
| Change a few steps | (whole definition, below) | `workflows_draft_patch {id, ops}` | Ops: `add_node`, `update_node`, `remove_node`, `connect`, `disconnect`, `set_entry`, `set_settings`, `set_subject`; caminos: `add_path`, `rename_path`, `move_path`, `remove_path`, `move_nodes` (with several caminos, ops that name a start take `path`). |
| Add a camino (a start with its own steps) | `workflow_paths_create {params:{id}, body:{name, entry:{type, params?, filters?}, key?, index?, base_revision?}}` | `workflows_draft_patch` `add_path` | Answers the draft. A camino of an included automation may be fixed: its `paths_state[key].constraints` says what may change, with the sentence to tell the person. |
| Rename / reorder a camino | `workflow_path_update {params:{id, pathKey}, body:{name?, index?, base_revision?}}` | `rename_path`, `move_path` |  |
| Remove a camino (with its steps) | `workflow_path_delete {params:{id, pathKey, base_revision?}}` | `remove_path` | Takes effect for runs when the draft is published. |
| Move steps to another camino | `workflow_path_move_nodes_create {params:{id, pathKey}, body:{node_ids, base_revision?}}` | `move_nodes` | Connections that would cross caminos go. |
| Replace the draft | `workflow_draft_replace {params:{id}, body:{definition, base_revision}}` | `workflows_draft_put {id, definition, base_revision}` | `409 WORKFLOW_DRAFT_STALE` carries the current draft: re-apply on top. |
| Check without saving | `workflow_validate_create {params:{id}, body:{definition}}` | `workflows_validate {id?, definition}` | Same issues as the draft would have. |
| Rename | `workflow_update {params:{id}, body:{name?, description?}}` | `workflows_update {id, name?, description?}` |  |

## Test

| Action | Connector | Named tool | Notes |
|---|---|---|---|
| Simulate the draft | `workflow_test_create {params:{id}, body:{mode:"simulate", sample?, path?}}` | `workflows_simulate {id, sample?}` (`sample.path`) | Sends nothing, calls no model. `sample: {trigger?, contact_id?, conversation_id?, subject_id?, choices?: {<node id>: <port>}}`; one camino per run (`path`, default the first). Simulation ids start with `sim_`. |
| See a «Llamar a otro sistema» request | `workflow_node_test_call_create {params:{id, node_id}, body:{preview:true}}` | `workflows_test_call {id, node_id}` | A preview calls nothing. A real call (`confirm: true`) may change data on the other system: only on the person's yes. |
| Check a saved connection answers | `connection_test_create {params:{id}}` | `workflows_connection_test` |  |

## Publish and activate

| Action | Connector | Named tool | Notes |
|---|---|---|---|
| Publish the draft | `workflow_publish_create {params:{id}, body:{note?}}` | `workflows_publish {id, note?, confirm}` | `422 WORKFLOW_HAS_ISSUES` lists the blocking issues. Over an ACTIVE automation it also needs `workflows:activate` (403 otherwise) and the person's yes (`confirm: true`; through `call_operation` too). |
| What activating would do | `workflow_activation_preview_list {params:{id}}` | `workflows_activation_preview {id}` | `messages_customer`, `would_enter_today` (null when it cannot be known ahead, e.g. a webhook; every «Si no responde» camino tells), `audience` (`sentence` «Si la enciendes hoy, le escribiría a 14 personas.», `by_origin[]` and `by_channel[]` `{key, label, count}`, `cost {paid_templates, free_messages, ad_window_messages, in_window_messages, unit_price, estimate, sentence}` over 7 days if nobody replies (a maximum: `in_window_messages` are charged only once the number used its 1,000 free ones of the month), `left_out[]` + `left_out_sentence`; `per_path[].audience` the same per camino with who it writes to), `hours_notice`, `missing[]` (`kind`: `issue`, `readiness` or `connect`; `connect: {target, href, label}`; `blocking`): exactly what refuses «Activar»; a camino that is off never blocks it. |
| Turn on / off | `workflow_activate_create`, `workflow_pause_create` | `workflows_activate {id, confirm}`, `workflows_pause {id}` | Needs `workflows:activate` (a connected app: the area «Encender y pausar automatizaciones»). Turning on runs only with `confirm: true` after the person's yes (`call_operation` asks it too); pausing needs none. The call lists also ask `clinic_admin:write`. Otherwise a person does it in Vitrina. |
| Turn ONE camino on / off | `workflow_path_activate_create`, `workflow_path_pause_create {params:{id, pathKey}}` | `workflows_path_set_status {id, path, status, confirm}` | State, at once, not a draft edit; the other caminos keep their switch. Same permission as the automation's switch; on needs `confirm: true` (through `call_operation` too). |
| Versions / go back | `workflow_versions_list`, `workflow_version_revert_create {params:{id, version}}` | `workflows_versions`, `workflows_version_revert` | Revert loads that version into the draft. |
| One published version, whole | `workflow_version_get {params:{id, version}}` | `workflows_version_get {id, version}` | Its definition (v3), to compare with the draft camino by camino. |
| Archive (no way back) | `workflow_delete {params:{id}}` (destructive) | `workflows_archive {id, confirm}` | Only on the person's explicit yes. |

## What already runs

| Action | Connector | Named tool | Notes |
|---|---|---|---|
| Runs of an automation | `workflow_runs_list {params:{id, status?, since?, include_tests?, cursor?, limit?}}` | `workflows_runs {id, …}` | Newest first, by cursor: pass `meta.pagination.nextCursor` back as `cursor`. |
| One run, step by step | `workflow_run_get {params:{id}}` | `workflows_run_get {run_id}` | Each step: `summary`, the port it took, `output.message` / `output.reply` / `output.reason`, and `deliveries[]` (who got it: `channel`, `name`, `address`, `status`, `reason`). |
| Retry a failed run | `workflow_run_retry_create {params:{id}}` | `workflows_run_retry` | From the step that failed. |
| Discard a failed run | `workflow_run_discard_create {params:{id}}` | `workflows_run_discard {run_id}` | «Descartar»: the run stays failed in the history (`dealt_with`) and stops counting in «N ejecuciones fallaron». |
| Mark past problems as seen | `workflow_attention_dismiss_create {params:{id}, body:{run_id?}}` | `workflows_attention_dismiss {id, run_id?}` | «Entendido», only on an item with `problem: "past"` and `dismissible: true`, once the person says they saw it. A `standing` one is fixed, never dismissed. |
| Stop a run for good | `workflow_run_cancel_create {params:{id}}` (destructive) | `workflows_run_cancel {…, confirm}` |  |
| How the automation is doing | `workflow_insights_list {params:{id, period?}}` | `workflows_insights_get {id, period?}` | Sent, answered, reply rate, 14-day series, people inside now. |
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

## Apps: starts and steps of another system (HighLevel first)

An **app** is another system whose starts and steps an automation can use: Google Sheets, Google Calendar, HighLevel. `GET /workflows/apps` lists them with their sign-in state; the catalogue (`GET /workflows/catalog`, `workflows_catalog_list`) lists each start (`app_<app>_<trigger>`) and step with its fields, and a field with an `options_source` takes its value from that list (`GET /workflows/options/{source}`, `workflows_option_get`), never a typed id.

### Sign-ins and tokens

An app's steps need the workspace's sign-in to it. A person connects it in Vitrina (Automatizaciones › Apps, or the card the in-app builder shows). HighLevel connects with a Private Integration token pasted into that card or with HighLevel's own consent screen. **Never ask for, accept, repeat or store a token in a conversation**, and never send one through an operation: if the person pastes one, tell them it goes in Vitrina's HighLevel card and do not repeat it. A start or step whose sign-in is missing shows in the draft's `not_connected` / readiness; the automation is saved and tested anyway, and cannot be switched on until it is connected.

### HighLevel starts

Every HighLevel start carries a PERSON. The run's subject is that person's lead (`subject: "lead"`), found or created by phone or e-mail the same way a form lead is. A start with neither does not run; it counts as skipped «No traía teléfono ni correo» (`GET /workflows/{id}/start-skips`).

| Start | Entry | How it arrives |
|---|---|---|
| Llenaron un formulario | `app_highlevel_form_submitted` | `delivery` (below) |
| Contacto nuevo | `app_highlevel_contact_created` | Vitrina checks HighLevel every minute (sign-in needed) |
| Oportunidad cambió de etapa | `app_highlevel_opportunity_stage_changed` | Vitrina checks every minute; `pipeline` / `stage` optional (sign-in needed) |

The form start's `delivery`:

- `connected` («Ya conectado»): the workspace's HighLevel already sends its leads to Vitrina (Integraciones › HighLevel). Nothing to paste or connect. The lead arrives 2–6 minutes after the form, and it does not say which form.
- `address` («HighLevel lo envía»): the automation has its own address. After saving the draft, issue it with `POST /workflows/{id}/webhook-endpoint` (`workflow_webhook_endpoint_create`) and listen with `…/webhook-endpoint/listen` (`workflow_webhook_endpoint_listen_create`), have the person paste it into a «Webhook» action of a HighLevel workflow triggered by the form, and ask for a test submission. `GET /workflows/{id}/webhook-endpoint/sample` (`workflow_webhook_endpoint_sample_list`) then shows what arrived (`found`: the person and the form fields).
- `poll` («Vitrina lo revisa»): Vitrina checks one `form` every minute. It needs the sign-in.

The start's option list (`highlevel_form_delivery`) offers `connected` first when the workspace has it: use the first option unless the person asks otherwise.

#### Guards

`skip_open_conversation`, `skip_upcoming_appointment` and `once_per_day` (all on by default) skip a person who is already talking to the business, has an upcoming appointment, or got a first message in the last 24 hours. Many people write by WhatsApp first and HighLevel creates them minutes later, so leave the guards on whenever the automation writes to the person. Skips are counted per reason in `start-skips`, never as failed runs.

#### Variables

`{{trigger.first_name}}`, `{{trigger.name}}`, `{{trigger.phone}}`, `{{trigger.email}}`, `{{trigger.form_name}}`, `{{trigger.treatment}}` (forms), `{{trigger.answers.<key>}}` (forms on the address or poll way), `{{trigger.stage_name}}` / `{{trigger.pipeline_name}}` (opportunities). `workflows_catalog_list` lists each start's `provides`.

### «Primer mensaje a quien llena un formulario»

The ready-made automation (`template_key: "highlevel_form_first_contact"`) for «cuando llenen el formulario en HighLevel, escríbeles por WhatsApp». It has the form start with the guards, then ONE step: the first message as the lead's first contact (`send_message` with `delivery: "first_contact"`, approved templates, `form_second_message: true`). With `form_second_message`, a second message goes 30 seconds after the first. It names the treatment when the form has one, and it has its own out-of-hours wording. It is cancelled when someone from the team or the AI already replied, or the person opted out. Do not add a wait and a second send step: that would be a second mechanism. The start's `form_treatments` (rows `{ "name": "<form id or name>", "value": "<treatment>" }`) says which form is which treatment; a form not listed gets the generic message.

- A workspace whose HighLevel forms arrive may already have it as a **draft, off**: look in `workflows_list` (its `template_key`) before creating one.
- It is not offered where the workspace already sends that first message from its settings (Ajustes › «Primer contacto»). Do not build a second first contact there.
- It is never switched on by itself. Switching it on follows the same rule as any automation (the person's explicit yes, `confirm: true`).

### HighLevel steps

Create or update a contact, add or remove tags, add a note, create a task, create or move an opportunity, add to a campaign or workflow. They need the sign-in, and each field with a list picks from it.

Integraciones › HighLevel (`GET /integrations/cards/highlevel`) shows on one card what arrives from HighLevel, which automations use it, and whether Vitrina may write to it.
