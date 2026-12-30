---
name: vitrina
description: "Which Vitrina skill fits your question, and whether your connection can answer it."
disable-model-invocation: true
---

# Vitrina — which skill, and are you connected?

Sixteen skills, one per question. Vitrina's MCP connection serves every one of them with the connector, and they update with it; a connection is offered only the ones whose tools it can use (`vitrina_skills_list` names them). The same skills install from the public `VitrinaDev/skills` repository.

| You want to… | Run |
|---|---|
| Fix what the agent said or did in a conversation; change its prompt, a skill or a knowledge document | `improve-vitrina-agent` |
| Teach the agent a fact, a price, a procedure (a KB document or a skill) | `write-knowledge` |
| Make sure a fixed bug stays fixed; run the suite before publishing | `test-vitrina-agent` |
| Know how the agent is doing over many conversations, and what is yours to fix vs. Vitrina's | `analyze-business` |
| See where people come from and where they drop before booking or buying | `analyze-funnel` |
| Understand or judge the Meta ads: cost per patient/customer, return, what to pause or scale, measurement health | `vitrina-ads` |
| The Monday summary: numbers vs last week, ads brief, flags, three actions | `weekly-review` |
| Compare the people on the team: tasks, chats, calls, results, with the records behind each flag; facts for a bonus or a hard conversation | `team-performance` |
| Clean the contact directory: duplicates, import, consent, RUT, tags, who is marketable | `vitrina-contacts` |
| Send something to many people: templates, audiences, campaigns, follow-ups, recontacto | `vitrina-campaigns` |
| The clinic's agenda: free slots, occupancy, bookings, waitlist, no-shows, sync | `clinic-agenda` |
| Review Finanzas: plan de cuentas, what is unclassified, classification rules, duplicate or unused accounts | `vitrina-finanzas` |
| Automate something: build, test or fix an automation («automatización»; API name: workflow; not WhatsApp Flows); why an automation did or did not run | `vitrina-automatizaciones` |
| Build a landing (VSL, página de captación) from one request, with a preview link and publishing on your yes | `vitrina-landings` |
| Connect your own system: operations, keys, webhooks, SDK | `vitrina-api-integrator` |
| Act on a Vitrina notice (a handoff to a person, a complaint, a low survey, the hourly summary), or get notified of them | `vitrina-avisos` |

Before any of them, check the connection once:
- **No Vitrina tools at all** → not connected. Connect Vitrina as a connector: in Claude chat, Customize → Connectors → add custom connector `https://api.vitrinadev.com/mcp`; in Claude Code, `claude mcp add --transport http vitrina https://api.vitrinadev.com/mcp` then `/mcp` → vitrina → Authenticate. Sign in and tick the packs the work needs (table below).
- **`ai_agents_get` and `call_operation` present** → a connector. Reading works. Before the first write of a skill, `describe_operation {operation_id:"<id>"}` for the operation it needs: if it answers with the operation, the pack is granted; if it answers `Unknown operation`, the pack is missing (or the person's role cannot do it). Say which pack, and how to add it (below). Do not retry, and do not send the user to an API key.
- **`ai_agents_save_draft` present** → an `sk_` API key (scripts, automation): full catalogue within its scopes.
- **No `ai_agents_get`** → an old connection or a role without agent access; add «Agentes de IA» if the role allows it, or ask an owner or admin.

Which pack each skill writes with (reads need none; the operation ids are in each skill's surface reference):

| Skill | Pack(s) to tick |
|---|---|
| `improve-vitrina-agent`, `write-knowledge`, `test-vitrina-agent` (publish gate, change requests) | «Agentes de IA» |
| `analyze-business`, `analyze-funnel`, `weekly-review`, `team-performance`, `vitrina-ads` | none to read; «Agentes de IA» to file change requests or resolve Mejoras |
| `vitrina-contacts` | «Contactos»; «Configuración del inbox» for custom attributes; «Conversaciones» for tags on conversations |
| `vitrina-campaigns` | «Campañas y plantillas» (templates, flows, audiences, campaigns), «Seguimientos» (follow-ups, recontacto); **plus «Mensajes a clientes» for any send, schedule or test-send** |
| `clinic-agenda` | «Agenda» (clinic agenda needs `clinic:write` in the member's role); **plus «Mensajes a clientes» to cancel an appointment** |
| `vitrina-finanzas` | «Finanzas» (rules and accounts also need an admin role in Vitrina; the Contador seat is read-only) |
| `vitrina-automatizaciones` | «Automatizaciones» (create automations and edit their drafts; a person turns them on in Vitrina) |
| `vitrina-landings` | «Landings» and «Marca del sitio»; publishing also needs «Publicar landings» or an owner or admin |
| `vitrina-avisos` | none to read the notice and the conversation; «Conversaciones» to assign or resolve and «Mensajes a clientes» to reply, only when the owner asks |

**Administering the workspace** (no dedicated skill: find the operation with `search_operations`, then `describe_operation`): roles, members, invitations and teams need «Equipo y accesos» (roles and members only where the person's role manages them; a supervisor's role manages teams only); the workspace settings, modules and sucursales need «Configuración del espacio»; a connected channel's settings, sending domains, connecting a mailbox with its password and disconnecting a channel need «Canales» (connecting WhatsApp, Instagram, Messenger, Google or Microsoft stays a browser flow in Vitrina); webhooks and API keys need «Webhooks y llaves de API» (a key you create never carries more than this connection, always expires, and is itself a connected-app key). Nobody can grant a permission they do not hold, so a refused role or member change means the person's own role is too narrow. Removing a member, deleting a role, team, webhook or key, and disconnecting a channel are destructive: say exactly what ends and ask before `confirm_destructive: true`.

**To add a pack to an existing connection (no reconnect):** Vitrina → **Mi cuenta → Tus conexiones → Conectar tu IA (MCP) → Apps conectadas → «Editar permisos»**. Only the member who connected the app can add permissions, and a pack only carries what that member's role holds. An agent that cannot do this for the user tells them these exact clicks; it takes a minute.

Reading ads needs `ads:read`, which only admin roles hold. Details, the write packs and the `sk_` scopes: `improve-vitrina-agent`'s connect reference.

Typical chains: `weekly-review` → `analyze-business` or `analyze-funnel` finds the leak → `improve-vitrina-agent` or `write-knowledge` fixes the agent's part → `test-vitrina-agent` keeps it fixed → `vitrina-ads` judges the ad's part.
