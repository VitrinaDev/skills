# Two worked sessions

Example 1 writes the named tools, Example 2 the connector's `call_operation`; every call's twin is in `surface.md`. Every id below is a placeholder: in a real session each one comes from a read. Example 1 is checked end to end against a real server on every build: its definition passes with no issue and its simulation walks as written.

## Example 1 — build: «avísale al profesional cuando un paciente cambia de hora o cancela su cita»

1. Catalog (`workflows_catalog`, or `call_operation workflows_catalog_list`): the entry `event.appointment_changed` (subject `appointment`) takes `params.changes` (`cancelled`, `rescheduled`…) and carries `{{trigger.change_label}}` («se anuló», «cambió de hora»), `{{trigger.when_label}}` («jueves 3 de diciembre a las 15:30») and the whole change in words, `{{trigger.change_text}}` («pasó del martes … al jueves …») with `{{trigger.changed_by_text}}` («alguien en Medilink»); `params.upcoming_only: true` leaves out citas that already happened; the step `notify_team` takes `recipients` (one option is `appointment_professional`, the professional of that appointment), `channels` (`in_app`, `push`, `whatsapp`…), and for `whatsapp` `phone_recipients`: `all`, or `chosen` with `phone_opt_in` ids from `workflows_options {source: "professionals"}`.
2. One question, because it changes the build: «¿Les aviso a todos los profesionales también por WhatsApp, o solo a algunos?» The person says «a todos».
3. Plan, in words, and the person's yes: «Cuando un paciente anula su cita o la cambia de hora, sea desde la agenda, por el agente o con su enlace, le aviso al profesional de esa cita en Vitrina, con una notificación y por WhatsApp. No le escribe a ningún paciente y no usa IA.»
4. Create it (`workflows_create {name: "Avisar al profesional si cambia una cita", definition}`; connector: `call_operation workflows_create {body: {name, definition}}`) with:

```json
{
  "schema_version": 2,
  "subject": "appointment",
  "entry": {
    "type": "event.appointment_changed",
    "params": { "changes": ["cancelled", "rescheduled"] },
    "filters": [{ "field": "trigger.professional_id", "op": "exists" }]
  },
  "nodes": [
    {
      "id": "aviso",
      "type": "notify_team",
      "params": {
        "recipients": ["appointment_professional"],
        "channels": ["in_app", "push", "whatsapp"],
        "phone_recipients": "all",
        "template": "appointment_changed",
        "title": "Cambió una cita de tu agenda",
        "detail": "{{contact.full_name}} · {{trigger.when_label}}: {{trigger.change_label}}."
      }
    }
  ],
  "edges": [{ "id": "e1", "from": "entry", "port": "next", "to": "aviso" }],
  "settings": { "reentry": "always", "stop_on_reply": false }
}
```

5. Read the draft (`workflows_get` / `workflow_draft_list`). `issues` is empty and `summaries` reads «Cuando una cita se anula o cambia de hora» / «Avisa al profesional de la cita por Vitrina, notificación y WhatsApp». Had the detail used `{{trigger.date}}`, a `raw_variable_in_text` warning would say to write `{{trigger.when_label}}` instead: fix every warning that is about words a person reads.
6. Simulate one cancellation and one change of time (`workflows_simulate {id, sample: {trigger: {change: "cancelled"}}}`, then `"rescheduled"`). Each run ends «Terminó» after `aviso`, whose summary says what it would do: «Haría: avisar por Vitrina, notificación y WhatsApp; el WhatsApp saldría mañana a las 08:30». Team WhatsApp notices wait for the team-notice hours; the in-app notice and the push go at once.
7. The activation preview (`workflows_activation_preview`) answers `messages_customer: false` and the open items of the WhatsApp part. The WhatsApp leaves from the workspace's own WhatsApp number (the step's `whatsapp_account_id`; empty = the «WhatsApp del equipo» when one is connected, else the only number): a workspace with several numbers and none chosen gets `{kind: "connect", label: "Elige desde qué WhatsApp sale el aviso"}`, one with none `«WhatsApp sin conectar»`. While the notice template waits for Meta the item reads «Falta que Meta apruebe la plantilla del aviso» (not blocking: until then the WhatsApp only reaches a professional who wrote to that number in the last 24 hours, as plain text). Tell the person: «Dejé lista la automatización «Avisar al profesional si cambia una cita», apagada. Cuando un paciente anule o cambie su cita, el profesional recibe el aviso en Vitrina, en su teléfono y por WhatsApp desde el número de tu clínica. Al encenderlo se pide a Meta la plantilla del aviso; mientras Meta no la aprueba, el WhatsApp solo le llega a quien le escribió a ese número en las últimas 24 horas. Lo enciendes tú en automations › Avisar al profesional si cambia una cita › Activar.» This connection activates it only if it holds «Encender y pausar automatizaciones» and the person says yes here (`confirm: true`); if it may publish (the automation is off), publishing is the person's call too.

## Example 2 — fix: «los pedidos llegan, pero a nadie le llega el WhatsApp de confirmación»

1. The automations (`workflows_list`): «Pedido recibido», active, entry `webhook`.
2. Its runs (`call_operation workflow_runs_list {params:{id, since:"<seven days ago>"}}`) all end without a message sent; one run (`workflow_run_get`) shows the step `confirmar` took its `error` port with the summary «No encontró al cliente con ese teléfono.» and `output.reason` saying so.
3. The calls (`workflow_webhook_endpoint_calls_list`, then `workflow_webhook_endpoint_sample_list`): the other system sends the phone at `cliente.telefono`, but the draft (`workflow_draft_list`) has `"contact_path": "telefono"`. Vitrina looked for the customer where the phone never comes.
4. Tell the person in plain words: «El sistema de pedidos manda el teléfono dentro de "cliente", y la automatización lo buscaba en otro lugar, así que no encontraba al cliente y no le escribía. Lo corrijo para que lo lea de ahí y, si aun así no aparece, que te avise.» After their yes, save the corrected definition with its `base_revision`:

```json
{
  "schema_version": 2,
  "subject": "none",
  "entry": {
    "type": "webhook",
    "params": {
      "fields": [
        { "path": "pedido.numero", "label": "Número de pedido" },
        { "path": "cliente.telefono", "label": "Teléfono del cliente" }
      ],
      "match_contact": "phone",
      "contact_path": "cliente.telefono"
    },
    "filters": []
  },
  "nodes": [
    {
      "id": "confirmar",
      "type": "send_message",
      "params": {
        "content": "fixed",
        "text": "Recibimos su pedido {{trigger.pedido_numero}}. Le avisaremos cuando salga.",
        "channel": "whatsapp",
        "kind": "service",
        "after_window": "skip"
      }
    },
    {
      "id": "avisar",
      "type": "notify_team",
      "params": {
        "recipients": ["users"],
        "user_ids": ["3f6b2a1c-8d4e-4f5a-9b7c-2e1d0c9b8a76"],
        "channels": ["in_app"],
        "title": "Pedido sin cliente en Vitrina",
        "detail": "Pedido {{trigger.pedido_numero}}: no encontré al cliente {{trigger.cliente_telefono}}."
      }
    }
  ],
  "edges": [
    { "id": "e1", "from": "entry", "port": "next", "to": "confirmar" },
    { "id": "e2", "from": "confirmar", "port": "error", "to": "avisar" }
  ],
  "settings": { "reentry": "always", "stop_on_reply": false }
}
```

5. Simulate with the fields the sample listed (`sample: {trigger: {pedido_numero: "A-1043", cliente_telefono: "+56 9 0000 0000"}}`) and check `confirmar` now takes `next`.
6. The automation is ACTIVE, so publishing this draft would reach customers at once: it needs `workflows:activate` and the person's yes (`confirm: true`). This connection does not have the area «Encender y pausar automatizaciones», so say so: «Dejé la corrección en el borrador y la probé. Para que empiece a valer, publícala tú en Vitrina: Automatizaciones › Pedido recibido › Publicar.» A stored call that failed can be run again afterwards (`workflow_webhook_endpoint_call_replay_create`), only on the person's yes: it starts a real run and writes to the customer.
