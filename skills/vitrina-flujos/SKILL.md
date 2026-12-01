---
name: vitrina-flujos
description: "Build, read, test and fix Vitrina workflows («Flujos»: automations that start when something happens in Vitrina, on a date, on a schedule or on a call from another system, and go on step by step) through Vitrina's MCP connection: read the catalog, save the definition as a draft, validate it, simulate it, say what is still missing, and leave turning it on to a person. Use when the user wants to automate something in Vitrina («cuando se cancela una cita avísale a…», «haz un flujo», «recordatorio», «seguimiento automático», «webhook», «automatización»), asks why a flow did or did not run for someone, or wants to change, pause or measure an existing flow."
---

# Build and fix Vitrina workflows («Flujos»)

A workflow is an **entry** (what starts it), **nodes** (the steps), **edges** (each leaves a named **port** of a step, such as `next`, `yes`, `no`, `timeout` or `error`, and reaches another step) and **settings**. Every run is about one **subject** (`contact`, `conversation`, `appointment`, `lead` or `none`), set by the entry. A workflow is created off; its **draft** reaches nobody; only a **published** version of an **active** workflow runs. Every message to a customer still passes the workspace's sending limits (contact hours, the daily cap, «no contactar», WhatsApp's 24-hour window and approved templates, a person handling the chat), and no setting removes them.

The catalog is the only truth about which entries, steps, fields, ports and variables exist in this workspace. Never write a type, a field, a port or a variable you did not read there.

Read on demand:

- [`references/surface.md`](references/surface.md): every action as a connector operation and as a named tool, with its permission. **Read before Step 1.**
- [`references/examples.md`](references/examples.md): two worked sessions (build a flow from a request; find why a flow skipped someone and fix it), with definitions that pass the server's validator. **Read before writing your first definition.**
- [`references/rest.md`](references/rest.md): the same operations as REST calls (method, path, permission), for an agent with a Vitrina API key and no MCP connection. Generated from the published API.
- The full field reference, generated from the server catalog: `https://docs.vitrinadev.com/en/docs/flujos/definicion` (Spanish: `/docs/flujos/definicion`). The catalog you read in Step 1 is the same data for this workspace.

## What spends Vitrina's AI, and what does not

Building costs the workspace nothing in AI: the catalog, the options, saving, validating, simulating and the activation preview call no model; the reasoning is yours. When the flow RUNS, three kinds of step use the workspace's Vitrina AI on every run: a message whose `content` is `"ai"` (the text is written per person), `ai_decide` (an AI picks the branch) and `agent_step` (an AI agent works the case). A message with `content: "fixed"` or `"template"` uses none. Say which of these the plan has, so the person knows.

## Step 0 — Know your connection

Look at your Vitrina tools once:

- `workflows_get` is among them → a key or a member connection with the full catalogue: use the named `workflows_*` tools in `surface.md`.
- Only `search_operations`, `describe_operation` and `call_operation` reach workflows → a connected app (Claude, ChatGPT, Cursor through «Conectar tu IA»): use `call_operation` with the operation ids in `surface.md`. Run `describe_operation` once per operation before its first call to read the exact body.
- `describe_operation {operation_id:"workflows_create"}` answers «unknown operation» → the connection can read flows but not change them: the person who connected adds the «Flujos» write area in Vitrina (Mi cuenta › Tus conexiones › Conectar tu IA (MCP) › Apps conectadas). Reading, diagnosing and proposing still work.

No connection can turn a workflow on: activating (and publishing over an active one) needs the `workflows:activate` permission, which a connected app never receives. A person does it in Vitrina (Flujos › the workflow › «Activar»).

Done when: you know which of the two surfaces you use and whether you may write.

## Step 1 — Understand the outcome, read the workspace

Restate the request as one sentence: what should be true after the flow runs, for whom, and when. Then read before you ask:

1. The catalog (`workflows_catalog` / `workflows_catalog_list`): entries (key, subject, params, the variables a run carries, which fields `filters` may test, `available`), nodes (key, params, ports, outputs, `messages_customer`, `available`), variables per subject, limits. Skip anything with `available: false` or `builtin_only: true`.
2. What already runs (`workflows_list` / `workflows_list` operation) and the ready-made templates (`workflows_templates` / `workflows_templates_list`). A template or an existing flow that does the job beats a new one; a ready-made built-in exists once per workspace and only its settings change.
3. The values each field takes. A field whose catalog spec has `options_source` (people, professionals, teams, tags, channels, WhatsApp templates, connections, forms…) takes them from `workflows_options {source}` (the same tool on both surfaces): `data` is `[{value, label, hint?}]`, and `empty` says the workspace has none yet and where that is done in Vitrina. Every id in a definition comes from one of these reads.

Ask only what changes the build and nothing you read answers (who is told, by which channel, after how long). Ask all of it in one turn.

Done when: you can name the entry, the subject, each step with its port, and every id the steps need.

## Step 2 — Plan in plain words, get a yes

Tell the person, without JSON and without code names: what starts it, each step in order, who gets which message and when, which messages reach customers (and that the workspace's sending limits apply), and what is still unknown. Say «cuando se cancela una cita», never `event.appointment_changed`. Wait for their yes before saving anything that writes to customers.

Done when: the person agreed to the plan, or changed it and agreed to the change.

## Step 3 — Save the draft

Create it (`workflows_create` / `workflows_create` operation) with `name` and `definition`, or `template_key` for a template. It is created off and saves even with things missing. For an existing flow, read it first (`workflows_get` / `workflow_draft_list`): you get `revision`, `issues` (each with `node_id`, `field`, `code`, `message`, `severity`) and `summaries` (the server's sentence for the entry, each step and the hours). Then change it:

- small change (add a step, change a field) with a named-tool connection: `workflows_draft_patch` with `ops` (only what changes; the rest keeps its ids and canvas positions);
- otherwise the whole definition with the `base_revision` you read (`workflows_draft_put` / `workflow_draft_replace`). `409 WORKFLOW_DRAFT_STALE` means someone saved in between (the app, the in-app builder): read again, re-apply your change on top, never overwrite theirs.

Rules for a definition that passes:

- `subject` equals the entry's subject. Steps that write to a customer need a contact or conversation subject, or an entry that resolves the customer (a `webhook` entry with `match_contact` and `contact_path`).
- Node ids are your own short keys (`saludo`, `avisar`). An edge leaves `entry` or a node id, on a port that node has, to a node id. A port with no edge ends the run there.
- Text may hold `{{contact.first_name}}`, `{{trigger.<key>}}` and `{{steps.<node id>.<key>}}`, only as the catalog lists them for this entry, subject or an earlier step. Where the catalog gives a variable a `text_path` (`trigger.change` → `trigger.change_label`), write the `text_path` in anything a person reads.
- Keep `stop_on_reply: true` on anything that writes to a customer unless the person asked otherwise.
- `settings.hours` only when the request is about timing (nights, weekends, office hours). Without it the flow runs at any hour and its messages wait for the workspace's contact hours. Never set `any` on customer messages unless the person said so.
- No secret ever goes into a definition: a key, token or password belongs in a saved connection (`call_system` names it by `connection_id`), which a person creates in Vitrina. A public address with no key may go in `url`.
- No `approval` step unless the person asked to review messages before they go out.

Done when: the saved draft answers no issue with `severity: "error"`.

## Step 4 — Test without sending

Simulate the draft (`workflows_simulate` / `workflow_test_create` with `mode: "simulate"`). It sends nothing and calls no model, and answers the run as the history shows it: a `headline` and, per step, its `summary` and the port it took. `sample.trigger` is made-up entry data; `sample.choices` maps a node id to the port it takes (an AI decision, a wait's `timeout`). Run one simulation per branch that matters (the customer answered; the customer did not). To see the request a «Llamar a otro sistema» step would send, `workflows_test_call` (a preview unless `confirm: true`) / `workflow_node_test_call_create` with `preview: true`; a real call may change data on the other system, so only on the person's yes.

Done when: each branch the person cares about walks the steps you planned, in the order you planned.

## Step 5 — Publish and say what is missing

Publish (`workflows_publish` / `workflow_publish_create`) once the draft has no blocking issue (`422 WORKFLOW_HAS_ISSUES` lists them otherwise). Then read the activation preview (`workflows_activation_preview` / `workflow_activation_preview_list`) and tell the person exactly what it says: whether it writes to customers, about how many would enter today, any `hours_notice`, and every open item in `missing`. An item with `kind: "connect"` is something the workspace has not connected or created (a WhatsApp number, the team's WhatsApp, a connection, an agent, a form, a file): name it with its `connect.label` and say it is done in Vitrina on that page; the flow cannot run until it is. Never call the flow ready while one is open, and never try to connect it yourself.

Done when: it is published, and the person knows what activating does, what is still missing, and that they turn it on in Vitrina. Only a connection holding `workflows:activate` may call `workflows_activate`, with `confirm: true`, after the person's explicit yes in this conversation.

## Step 6 — Explain and fix what already runs

For «¿por qué no le llegó?» or «¿cómo va el flujo?»:

1. The runs (`workflows_runs` / `workflow_runs_list`, filtered by `status` or `since`), then one run (`workflows_run_get` / `workflow_run_get`): every step with its `summary`, the port it took and what it left (`output.message` what was sent, `output.reply` what the customer answered, `output.reason` why nothing was sent).
2. The figures (`workflows_insights_get` / `workflow_insights_list`: sent, answered, reply rate, people inside now) and per step (`workflows_stats` / `workflow_stats_list`).
3. Across all flows, what needs a person (`workflows_attention_list`): messages waiting for an OK, steps whose channel or connection is not connected, runs that failed in the last 30 days.

Say what happened in two or three plain sentences (which step, what it saw, why it went that way), then propose the draft change that fixes it and apply it only after the person agrees (Steps 3 to 5). A run refused by a sending limit (outside contact hours, «no contactar», no approved template outside the 24-hour window) is the limit working, not a defect: say so. Retrying a failed run (`workflows_run_retry` / `workflow_run_retry_create`) or cancelling one (`workflows_run_cancel` / `workflow_run_cancel_create`, destructive) only on the person's yes.

Done when: the person has the cause in plain words and either the fix is published or they chose not to change it.

## Mistakes to avoid

- Inventing an entry, a node type, a field, a port or a variable. Read the catalog; if the request needs something it does not have, say so in one sentence and build the closest safe version.
- Inventing an id (a user, a template, a connection, a tag). Read it, or ask the person to pick from what you read.
- Writing the whole definition back over someone else's edit. Patch, or put with the `base_revision` you just read.
- Calling the flow «listo» while the activation preview has an open item, or turning it on without the person's yes.
- Putting a credential in `headers`, `query`, `url` or `path`: the draft refuses it (`credential_in_step`) and its `action` proposes the missing connection.
- Adding `approval` steps or `any` hours nobody asked for.
- Answering with JSON or code names. The person reads Spanish sentences about their business.
