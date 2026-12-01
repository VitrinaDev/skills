# analyze-funnel over the REST API

For an agent with a Vitrina API key and no MCP connection. Generated from Vitrina’s published OpenAPI; every operation this skill names is here, nothing else.

- Base URL `https://api.vitrinadev.com/api/v1`; every call sends `Authorization: Bearer <your API key>`; bodies are JSON.
- Where the skill writes `call_operation {operation_id, params, body}`, `params` are this table’s path and query parameters and `body` is the JSON body.
- The full contract of each operation (fields, errors, examples) is in the published spec, `GET https://api.vitrinadev.com/api/v1/docs/openapi.json`, under its `operationId`.
- A key does only what its scopes allow; «Needs» names the scopes each call requires (`a or b` = either).

| Operation | Call | What it does | Needs |
|---|---|---|---|
| `pipelines_list` | `GET /pipelines` | List pipelines | `pipelines:read` |
| `stages_list` | `GET /stages` | List stages | `stages:read` |
| `conversations_list` | `GET /conversations` | List conversations | `conversations:read` |
| `leads_summary_list` | `GET /leads/summary` | Lead pipeline summary | `leads:read` |
| `leads_funnel_list` | `GET /leads/funnel` | Lead funnel by stage | `leads:read` |
| `leads_win_rate_get` | `GET /leads/win-rate/{dimension}` | Win rate by owner, team or source | `leads:read` |
| `leads_list` | `GET /leads` | List leads | `leads:read` |
| `lead_activity_list` | `GET /leads/{id}/activity` | List a lead's activity timeline | `leads:read` |
| `insights_resultados_list` | `GET /insights/resultados` | What the AI did for the agenda (any vertical) | `analytics:read` |
| `appointments_list` | `GET /appointments` | List appointments | `appointments:read` |
| `ads_stages_list` | `GET /ads/stages` | Where the funnel leaks: M1 ads · M2 agenda · M3 clinic sale | `ads:read` |
| `clinic_insights_resultados_list` | `GET /clinic/insights/resultados` | «Tu agenda con Vitrina»: what the AI did for the diary | `clinic:read` |
| `clinic_insights_comercial_list` | `GET /clinic/insights/comercial` | Commercial numbers: presupuesto acceptance, cierres, cash, botados | `clinic_money:read` or `clinic_insights:read` |
| `lead_conversations_list` | `GET /leads/{id}/conversations` | List the conversations this opportunity spans | `leads:read` |
| `lead_interests_list` | `GET /leads/{id}/interests` | List what a lead concretely wants | `leads:read` |
| `leads_stats_list` | `GET /leads/stats` | Lead score bands | `leads:read` |
| `clinic_services_list` | `GET /clinic/services` | List the clinic's services | `clinic:read` |
| `ads_overview_list` | `GET /ads/overview` | Ad spend, attributed revenue, ROAS and outcomes for a window | `ads:read` |
| `ads_campaigns_list` | `GET /ads/campaigns` | Campaign performance for a window | `ads:read` |
| `ads_scorecard_list` | `GET /ads/scorecard` | The one per-ad scorecard (ranking, verdicts, the four returns) | `ads:read` |
| `ads_report_list` | `GET /ads/report` | Reporte: campaigns, ad sets or ads with their funnel, costs and cash return | `ads:read` |
| `lead_stage_replace` | `PUT /leads/{id}/stage` | Move a lead to another stage | `leads:write` |
| `lead_pipeline_replace` | `PUT /leads/{id}/pipeline` | Move a lead to another board | `leads:write` |
| `pipelines_create` | `POST /pipelines` | Create pipeline | `pipelines:write` |
| `pipeline_replace` | `PUT /pipelines/{id}` | Update pipeline | `pipelines:write` |
| `stages_create` | `POST /stages` | Create stage | `stages:write` |
| `stages_bulk_create` | `POST /stages/bulk` | Create stages in bulk | `stages:write` |
| `stage_replace` | `PUT /stages/{id}` | Update stage | `stages:write` |
| `stage_delete` | `DELETE /stages/{id}` | Delete stage (destructive: only on the person’s yes) | `stages:write` |
| `pipeline_template_apply_create` | `POST /pipeline-templates/{key}/apply` | Apply a pipeline template to this workspace | `pipelines:write` |
| `assignment_rules_create` | `POST /assignment-rules` | Create an assignment rule | `routing:write` |
| `assignment_rule_update` | `PATCH /assignment-rules/{id}` | Update an assignment rule | `routing:write` |
| `assignment_rules_order_replace` | `PUT /assignment-rules/order` | Reorder the assignment rules | `routing:write` |
| `appointments_config_replace` | `PUT /appointments/config` | Create or update the scheduling configuration | `schedule_config:write` |
| `appointment_types_create` | `POST /appointment-types` | Create an appointment type | `appointment_types:write` |
