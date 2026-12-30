# vitrina-ads over the REST API

For an agent with a Vitrina API key and no MCP connection. Generated from Vitrina’s published OpenAPI; every operation this skill names is here, nothing else.

- Base URL `https://api.vitrinadev.com/api/v1`; every call sends `Authorization: Bearer <your API key>`; bodies are JSON.
- Where the skill writes `call_operation {operation_id, params, body}`, `params` are this table’s path and query parameters and `body` is the JSON body.
- The full contract of each operation (fields, errors, examples) is in the published spec, `GET https://api.vitrinadev.com/api/v1/docs/openapi.json`, under its `operationId`.
- A key does only what its scopes allow; «Needs» names the scopes each call requires (`a or b` = either).

| Operation | Call | What it does | Needs |
|---|---|---|---|
| `ads_state_list` | `GET /ads/state` | The tenant's Vitrina Ads entitlement and delegated-key state | `ads:read` |
| `ads_creatives_list` | `GET /ads/creatives` | Top-performing ads (cohort-normalized creative scoring) | `ads:read` |
| `ads_stages_list` | `GET /ads/stages` | Where the funnel leaks: M1 ads · M2 agenda · M3 clinic sale | `ads:read` |
| `ads_cohorts_list` | `GET /ads/cohorts` | What a new ad patient costs and pays, by month of arrival | `ads:read` |
| `ads_health_list` | `GET /ads/health` | Attribution trust, UTM quality and attribution coverage | `ads:read` |
| `ads_measurement_list` | `GET /ads/measurement` | Measurement incidents: what stopped measuring, since when | `ads:read` |
| `ads_conversion_sync_status_list` | `GET /ads/conversion-sync/status` | What reaches Meta, stage by stage («Enviar a Meta») | `ads:read` |
| `ads_briefing_list` | `GET /ads/briefing` | The briefing: ≤3 sentences about a screen’s figures | `ads:read` |
| `ads_actions_list` | `GET /ads/actions` | The suggested actions for one Ads screen | `ads:read` |
| `ads_action_preview_create` | `POST /ads/actions/{key}/preview` | Preview an action before confirming it | `ads:write` |
| `ads_action_execute_create` | `POST /ads/actions/{key}/execute` | Confirm and run a previewed action (destructive: only on the person’s yes) | `ads:write` |
| `ads_overview_list` | `GET /ads/overview` | Ad spend, attributed revenue, ROAS and outcomes for a window | `ads:read` |
| `ads_campaigns_list` | `GET /ads/campaigns` | Campaign performance for a window | `ads:read` |
| `ads_scorecard_list` | `GET /ads/scorecard` | The one per-ad scorecard (ranking, verdicts, the four returns) | `ads:read` |
| `ads_booking_rate_list` | `GET /ads/booking-rate` | The AI booking rate by conversation, per campaign, ad and hour | `ads:read` |
| `ads_funnel_list` | `GET /ads/funnel` | The period’s people funnel (a cohort, not event counts) | `ads:read` |
| `ads_first_reply_list` | `GET /ads/first-reply` | How fast the workspace answers the people ads bring | `ads:read` |
| `ads_monthly_return_list` | `GET /ads/monthly-return` | What the ad patients paid, month by month, against ad spend | `ads:read` |
| `ads_report_list` | `GET /ads/report` | Reporte: campaigns, ad sets or ads with their funnel, costs and cash return | `ads:read` |
| `ads_ad_detail_list` | `GET /ads/ad-detail` | The ad drawer: one ad’s action, funnel against your average, contacts per week, campaign type and people | `ads:read` |
| `ads_attributed_sales_list` | `GET /ads/attributed-sales` | One campaign’s attributed conversions (the drill-down) | `ads:read` |
| `ads_people_list` | `GET /ads/people` | Who is behind an Ads number (name, RUT, phone) | `ads:read` |
| `ads_conversion_source_list` | `GET /ads/conversion-source` | Where bookings, sales and payments come from | `ads:read` |
| `ads_feed_list` | `GET /ads/feed` | The live feed of recorded outcomes | `ads:read` |
| `ads_feed_journey_list` | `GET /ads/feed/{id}/journey` | One feed row’s journey | `ads:read` |
| `ads_changes_list` | `GET /ads/changes` | What changed in the ad account: budgets, pauses and new ads | `ads:read` |
| `ads_meta_send_list` | `GET /ads/meta-send` | When the workspace started sending its outcomes to Meta | `ads:read` |
| `ads_meta_send_comparison_list` | `GET /ads/meta-send/comparison` | The funnel before vs after sending outcomes to Meta | `ads:read` |
| `ads_experiments_list` | `GET /ads/experiments` | The optimisation experiment: offer and history | `ads:read` |
| `ads_experiments_current_list` | `GET /ads/experiments/current` | The experiment in flight, with its status | `ads:read` |
| `ads_experiment_readout_list` | `GET /ads/experiments/{id}/readout` | The experiment readout, per arm | `ads:read` |
| `ads_action_dismiss_create` | `POST /ads/actions/{key}/dismiss` | Hide an action for a few days | `ads:write` |
| `ads_actions_executions_list` | `GET /ads/actions/executions` | The actions journal («Lo que hice») | `ads:read` |
| `ads_actions_execution_rollback_create` | `POST /ads/actions/executions/{id}/rollback` | Undo an executed action (destructive: only on the person’s yes) | `ads:write` |
| `conversations_list` | `GET /conversations` | List conversations | `conversations:read` |
