# Vitrina Ads surface — routes, fields, meanings

All under `/api/v1`, tag Ads, tier beta, scope `ads:read` (writes `ads:write`). Four hand-written MCP tools; everything else via `call_operation {operation_id, params}`. Period reads take `from`/`to` (YYYY-MM-DD inclusive), `model` (default `last_touch`), `sample` (1 = deterministic sample, no add-on needed). The add-on gate answers 402 `ENTITLEMENT_NOT_ACTIVE` or 409 `ADS_KEY_NEEDS_REMINT`; `GET /ads/state` (`ads_state_list`) is never gated.

## MCP tools (defaults: last 30 days, Santiago)

| Tool | Route | Input |
|---|---|---|
| `ads_overview_get` | `/ads/overview` | `from?, to?` |
| `ads_performance_list` | `/ads/campaigns` or `/ads/scorecard` | `by: campaign|ad, from?, to?` |
| `ads_funnel_get` | `/ads/funnel` | `from?, to?` |
| `ads_monthly_return_get` | `/ads/monthly-return` | `from?, to?` (default 6 months) |

`call_operation` example: `{"operation_id":"ads_stages_list","params":{"from":"2026-09-01","to":"2026-09-30"}}`. `describe_operation {operation_id}` prints the exact params.

## Reads and what they mean

| Operation id | Returns |
|---|---|
| `ads_overview_list` (+`grain=day`) | `current`/`previous`: `spend`, `spend_available` (false ⇒ spend/roas/clicks are null = unknown), `clicks`, `revenue`, `roas`, `outcomes`, `patient_return{patient_first_value, patient_later_value, patients}`, `conversational.started` (Meta: conversations, cost_per_conversation) vs `conversational.vitrina` (conversations, replied, appointments, closed, cost_per_conversation), `meta_send`, `gaps` |
| `ads_campaigns_list` (`limit≤500`, `series=1`) | per campaign: `campaign_external_id`, `spend`, `outcome_count/value`, `roas`, `people`, `appointments_booked`, `cost_per_appointment`, `paying_patients`, `cost_per_paying_patient`, `patient_return`, `top_ad`, `website.booking_drafts`; `totals`, `best_campaign{rule, reason}` |
| `ads_scorecard_list` | every ad: spend, cash, people, bookings, attended, accepted, `cost_per_person`, rank, verdict, `best_ad_external_id`, `basis` (accepted|cash), `evidence.thin` |
| `ads_creatives_list` (`window` 7d|14d|28d|lifetime, `limit≤100`) | `composite_score`, `top_performer_likelihood`, `fatigue_state`, `attributed_revenue`, `roas` |
| `ads_booking_rate_list` | AI booking rate on ad conversations the AI handled alone: overall, per campaign, per ad, per hour; `low_volume` |
| `ads_funnel_list` | people cohort by first contact in window: `steps[]` contacted→booked→attended→quote_presented→accepted→paid, each `ads`, `ads_returned`, `other`, `total`, `conversion`; `credit_known` |
| `ads_stages_list` | `m1{conversations, spend, cost_per_conversation}` · `m2{ad_conversations, answered, answered_rate, median_first_response_minutes, booked, attended, booked_rate, attended_rate}` · `m3{quote_presented, accepted, paid, paid_rate, budget_cohorts}` · `reference` (healthy writing→booking 10–15 %) · `weakest` |
| `ads_first_reply_list` (`level` campaign|ad_set|ad; one of `campaign_id`/`ad_set_id`/`ad_id`) | how fast the workspace answers the conversations ads opened (any vertical): `totals` and `rows[]` (`external_id`: Meta's campaign / ad set / ad id) each `{conversations, answered, unanswered, pending, median_seconds, under_5_min, under_5_min_rate}`; `waited_longest[]` (`seconds`, `by{kind ai_agent|member|integration, name}`). First reply = the first message after the person's first message by the team, the AI agent's own answer, or an integration's non-template send; never automated sends, AI internals or failed deliveries; wall clock; unanswered never counts as zero |
| `ads_cohorts_list` (≤366 d) | per arrival month: `spend`, `patients`, `cost_per_new_patient`, `m0..m5`, `to_date`; `comparison`, `days_to_first_payment{median,p25,p75}`, `pipeline_uncollected` |
| `ads_monthly_return_list` | per month `first_value`, `later_value`, `spend`, `measured` (null months = unmeasured) |
| `ads_report_list` (`level` campaign|ad_set|ad) | the «Informe» table: `spend`, `funnel{conversations, replied, appointments, attended, closes}`, `cost_per{conversation, appointment, attended, close}`, `cash`, `return`, `accepted_*`, `patient_return`, `meta{conversations_started, cost_per_conversation}`; `tail` (non-ad conversations), `totals`, `reconciliation`. Clinics also get `funnel.quote_accepted_value` (CLP of the accepted presupuestos of those conversations), `funnel.treatment_started` («Iniciaron tratamiento»: people whose first performed prestación or first payment above the $4.990 evaluation in the clinic software follows the ad conversation, once per person; `null` = no clinic software) with `cost_per.treatment_started`; all three are `null` for every other family. Every family gets, on ad sets, `ad_set_patient_return` (the ad set's counted payments; `patient_return` stays unset there; `null` when payments aren't connected). All on the default read, not behind `steps=1`. `cohort=new|all` counts by contact cohort instead: the people an ad reached in the window, with everything they did and paid up to today (`cohort.as_of`); `new` keeps only people whose first contact was that ad conversation; rows and totals add `maturing` / `matures_on` (30 days). Absent = the window's own figures. `steps=1` also gives every placed row ONE `verdict` (`key`, `label` «Ponle más plata» · «Funciona» · «Funciona, se está agotando» · «Vigilar» · «Muy nuevo» · «Pausar» · «Pierde plata», a one-sentence `reason`, `judged_on` cash from 5 payments of its own, `judged_from` for «Muy nuevo») and its one `action` (`budget`, `creative`, `pause` or `null`; quote these, never a different advice); `retorno` (`null` without payments: say «sin pagos», never 0×); `rates[]` per step (`both` = people in the step AND its base, `rate` = both ÷ base, `average`, `low` = the ▾); `weakest_step`; `comparison`; and on the report `workspace_rates` and `verdict_rules` (the thresholds). Ad rows carry `creative` (`image_url` full size, `thumbnail_url` square, `width`/`height`/`aspect`, `format` image|video|carousel, `state` stored|live|missing, `missing_reason`): show `image_url`, never the row's `thumbnail_url` (Meta's link, it expires) |
| `ads_ad_detail_list` (`ad_id`, the report's filters and `cohort`) | ONE ad for the period: `verdict` and its one `action` for the caller's `seat` (`kind: request` from a clinic seat — a request to the agency, never a Meta write; `meta` from an agency seat; `target` is the campaign or ad set that holds the budget, never the ad), `money{spend, collected, to_collect, retorno}`, `funnel[]` in the family's `step_keys` (each `count` is the ad's report row count, `rate_of` + `workspace_avg`), `weekly.weeks[]` (contacts per week with `from`/`to`; `comment` when the verdict is «se está agotando»), `campaign_type{type: whatsapp|website|instant_form|other, lead_steps}`, `people{total, shown[]}` (who needs work first, then a payer; personal data), `item` (what it sells) |
| `ads_attributed_sales_list` (`campaign_id` required, `ad_id?`) | credited conversions and people with payments (names need `contacts:read` + `clinic:read`) |
| `ads_people_list` (`metric`, one of `campaign_id|ad_id|unplaced`, `limit` default 1000) | the people behind one number — personal data, large; ask before pulling |
| `ads_conversion_source_list` | where bookings, sales, payments come from |
| `ads_feed_list` (`stage`, `only_ads`, `campaign_id`, `since`, `before`, `limit≤50`), `ads_feed_journey_list {id}` | outcomes one by one; a journey's `join_method` (ctwa_referral, click_id, link_token, anonymous_id) |
| `ads_changes_list` (`from`, `to`) | the changes made in the Meta ad account (budget, pause, new ad) and who made them: the agency, Vitrina or a person; read-only; `months` is the count per month |
| `ads_health_list {days}` | `trust{traceable_pct_by_value, instrumentation.tracking_healthy}`, `utm`, `attribution_coverage` |
| `ads_measurement_list` | `open`/`recent` incidents, each with `action.path` (the screen that fixes it) |
| `ads_conversion_sync_status_list` | Envío a Meta: state not_started|on|partial|off|blocked, datasets (WhatsApp, website pixel, Instagram), one lane per stage with Meta event, value, on/off, wiring verdict, 7-day deliveries |
| `ads_meta_send_list`, `ads_meta_send_comparison_list` | when sending started; equal windows before/after: booking rate, spend, citas, first-time payers |
| `ads_briefing_list {screen, from, to | window, wait=1}` | `lead` sentence, `lines[]`, `facts[]`, `source` |
| `ads_experiments_list`, `ads_experiments_current_list`, `ads_experiment_readout_list {id}` | A/B arms (control/test, `optimization_event`), readout = cost per paying patient / per accepted quote per arm |
| `ads_actions_list {screen: resumen|campanas|atribuidos|creativos|salud|envio, from, to}` (from/to required) → `ads_action_preview_create` / `ads_action_execute_create` / `ads_action_dismiss_create` `{key}`, `ads_actions_executions_list`, `ads_actions_execution_rollback_create {id}` | the only sanctioned way to change something (budget, pause, send setup); `ads:write` |
| `ads_goal_*` | the monthly goal |
| Integrations: `GET /integrations/meta-ads` (+ `/ads`, `/pages`) | the Meta connection (`integrations:read` or `ads:read`) |

## How an ad reaches a conversation

- Click-to-WhatsApp: Meta's `referral` is kept on the conversation (ad id, headline, body); REST `GET /conversations` exposes it as `ad_origin{platform, kind, ad_external_id, ad_name, campaign_name}` and filters with `fromAd=true`. The MCP `conversations_list` has no such filter — use `call_operation conversations_list {fromAd:true, fromDate, toDate}`.
- `conversation.source` / `lead.source` **never** say "ad" (closed vocabulary: conversation, marketplace, manual, import, ai_agent, website, form, portals). Ad origin lives only in `ad_origin`.
- Imported history: an ad touch matches a contact within 24 h before / 2 min after the first message. Website and booking page: `contact.first_touch`, `appointment.attribution` (UTMs, fbclid/gclid).
- Ads «lead_created» = a contact's first conversation (skipped if they ever paid); it is not a CRM lead.
- Declared source («¿Cómo nos conociste?»): contact attribute `declared_source` from the harness tool; taxonomy facebook, instagram, tiktok, google, friend_family, … ; tenant setting `declared_source.ask`.

## Envío a Meta (conversions)

Facts queue per stage (lead_created, appointment_booked, checkout_started, deposit_paid, appointment_attended, quote_presented, closed_won, first_payment, returning_first_payment, payment_received) and go to Meta CAPI. Website lane: Lead, Schedule, InitiateCheckout, Purchase; clinic events as opaque custom events without value; **new-patient Purchase** = first payment with the accepted plan value (capped at the tenant p95); returning patients = custom event without value; instalments are not exported; WhatsApp lane uses Meta's 14 standard names (LeadSubmitted, QualifiedLead, …). No health words ever reach Meta; opted-out contacts are attributed but never exported. Changes only via `ads_actions_list {screen:"envio"}`.

## Vocabulary and rules

- personas = wrote; pacientes/clientes = paid. llegaron = first message from an ad; volvieron = later ad-opened conversation. Return counts payments within 12 months of an ad conversation.
- ~50 outcomes before a ranking means anything; accepted value is sent once.
- Entry services (`clinic_service.is_entry`) are the only bookings that count as first visits: `clinic_services_entry_proposals` / `clinic_services_set_entry {service_ids, is_entry}`.
- Add-on: CLP 99.000/month; sandbox workspaces always get the sample.

## Size traps

`ads_people_list` (1000 rows of personal data), `ads_scorecard_list` / `by:"ad"` on large accounts, `ads_report_list?level=ad`, `series=1` on campaigns/creatives/overview, `ads_conversion_sync_status_list` (per-day series per lane), `ads_attributed_sales_list` (`people[]`), `ads_briefing_list wait=1` (~8 s). Results are pretty-printed JSON; when one overflows, the harness saves it to a file — read the file.
