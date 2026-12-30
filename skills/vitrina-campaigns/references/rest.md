# vitrina-campaigns over the REST API

For an agent with a Vitrina API key and no MCP connection. Generated from Vitrina’s published OpenAPI; every operation this skill names is here, nothing else.

- Base URL `https://api.vitrinadev.com/api/v1`; every call sends `Authorization: Bearer <your API key>`; bodies are JSON.
- Where the skill writes `call_operation {operation_id, params, body}`, `params` are this table’s path and query parameters and `body` is the JSON body.
- The full contract of each operation (fields, errors, examples) is in the published spec, `GET https://api.vitrinadev.com/api/v1/docs/openapi.json`, under its `operationId`.
- A key does only what its scopes allow; «Needs» names the scopes each call requires (`a or b` = either).

| Operation | Call | What it does | Needs |
|---|---|---|---|
| `whatsapp_templates_list` | `GET /whatsapp-templates` | List WhatsApp templates | `campaigns:read` or `messages:send` |
| `whatsapp_templates_categories_list` | `GET /whatsapp-templates/categories` | List the workspace’s template categories | `campaigns:read` or `messages:send` |
| `audiences_list` | `GET /audiences` | List saved audiences | `campaigns:read` |
| `audience_counts_list` | `GET /audiences/{id}/counts` | Size and reach per channel | `campaigns:read` |
| `campaigns_list` | `GET /campaigns` | List campaigns | `campaigns:read` |
| `campaign_get` | `GET /campaigns/{id}` | Fetch one campaign with its stats | `campaigns:read` |
| `campaign_recipients_list` | `GET /campaigns/{id}/recipients` | List the campaign’s recipients | `campaigns:read` |
| `email_templates_list` | `GET /email-templates` | List saved templates | `campaigns:read` |
| `whatsapp_flows_managed_list` | `GET /whatsapp-flows/managed` | List flows built in the Vitrina flow builder | `campaigns:read` |
| `followups_list` | `GET /followups` | List follow-up recipes | `followups:read` |
| `outbound_approvals_list` | `GET /outbound/approvals` | List proactive messages waiting on a person | `outbound_approvals:read` |
| `whatsapp_templates_header_media_create` | `POST /whatsapp-templates/header-media` | Upload a media-header file (image, video or PDF) | `campaigns:write` |
| `whatsapp_templates_create` | `POST /whatsapp-templates` | Submit a WhatsApp template to Meta | `campaigns:write` |
| `whatsapp_templates_sync_create` | `POST /whatsapp-templates/sync` | Force a reconcile of a channel's templates against Meta | `campaigns:write` |
| `audiences_create` | `POST /audiences` | Save an audience | `campaigns:write` |
| `audience_update` | `PATCH /audiences/{id}` | Update an audience | `campaigns:write` |
| `audience_overrides_create` | `POST /audiences/{id}/overrides` | Add or remove people by hand | `campaigns:write` |
| `audience_duplicate_create` | `POST /audiences/{id}/duplicate` | Duplicate an audience | `campaigns:write` |
| `campaigns_create` | `POST /campaigns` | Create a campaign | `campaigns:write` |
| `campaign_test_send_create` | `POST /campaigns/{id}/test-send` | Send a test of the campaign to up to five people | `campaigns:write` and `messages:send` |
| `campaign_schedule_create` | `POST /campaigns/{id}/schedule` | Schedule the campaign | `campaigns:write` and `messages:send` |
| `campaign_send_create` | `POST /campaigns/{id}/send` | Send the campaign now | `campaigns:write` and `messages:send` |
| `campaign_pause_create` | `POST /campaigns/{id}/pause` | Pause the campaign | `campaigns:write` |
| `campaign_resume_create` | `POST /campaigns/{id}/resume` | Resume a paused campaign | `campaigns:write` and `messages:send` |
| `campaign_cancel_create` | `POST /campaigns/{id}/cancel` | Cancel the campaign | `campaigns:write` |
| `followups_create` | `POST /followups` | Create a follow-up recipe | `followups:write` |
| `followup_replace` | `PUT /followups/{id}` | Edit a follow-up recipe | `followups:manage` |
| `followup_active_create` | `POST /followups/{id}/active` | Activate or deactivate a recipe | `followups:manage` |
| `followup_delete` | `DELETE /followups/{id}` | Delete a follow-up recipe (destructive: only on the person’s yes) | `followups:manage` |
| `followups_subscriptions_create` | `POST /followups/subscriptions` | Subscribe a contact to a follow-up | `followups:write` |
| `followups_subscription_cancel_create` | `POST /followups/subscriptions/{id}/cancel` | Cancel a Búsqueda with a reason | `followups:write` |
| `followups_recontacto_readiness_list` | `GET /followups/recontacto/readiness` | Can Recontacto actually send? | `followups:read` |
| `followups_recontacto_preview_list` | `GET /followups/recontacto/preview` | Preview today’s Recontacto sweep (dry run) | `followups:read` |
| `followups_recontacto_replace` | `PUT /followups/recontacto` | Update the Recontacto cadence configuration | `followups:write` |
| `followups_recontacto_run_create` | `POST /followups/recontacto/run` | Run the Recontacto sweep now | `followups:write` |
| `followups_recontacto_attempts_list` | `GET /followups/recontacto/attempts` | List Recontacto attempts (ledger and review queue) | `followups:read` |
| `followups_recontacto_stats_list` | `GET /followups/recontacto/stats` | Recontacto results by situation, rung and channel | `followups:read` |
| `followups_recontacto_attempt_approve_create` | `POST /followups/recontacto/attempts/{id}/approve` | Approve a Recontacto draft and send it | `campaigns:write` and `messages:send` and `followups:write` |
| `followups_lead_review_replace` | `PUT /followups/lead-review` | Update lead review configuration | `followups:write` |
| `whatsapp_template_get` | `GET /whatsapp-templates/{id}` | Fetch one WhatsApp template | `campaigns:read` or `messages:send` |
| `whatsapp_template_update` | `PATCH /whatsapp-templates/{id}` | Update a WhatsApp template’s local settings | `campaigns:write` |
| `whatsapp_template_delete` | `DELETE /whatsapp-templates/{id}` | Delete a WhatsApp template (destructive: only on the person’s yes) | `campaigns:write` |
| `whatsapp_template_param_binding_update` | `PATCH /whatsapp-templates/{id}/param-binding` | Set what fills each {{variable}} when Vitrina sends this template | `campaigns:write` |
| `whatsapp_template_param_meta_update` | `PATCH /whatsapp-templates/{id}/param-meta` | Set the agent-facing label/example for each {{variable}} | `campaigns:write` |
| `whatsapp_templates_category_update` | `PATCH /whatsapp-templates/categories/{id}` | Rename a template category or change its visibility | `campaigns:write` |
| `whatsapp_templates_categories_order_replace` | `PUT /whatsapp-templates/categories/order` | Reorder the template categories | `campaigns:write` |
| `whatsapp_template_usage_update` | `PATCH /whatsapp-templates/{id}/usage` | Re-file the template under another category | `campaigns:write` |
| `whatsapp_templates_category_check_create` | `POST /whatsapp-templates/category-check` | Predict whether Meta will reclassify a UTILITY draft as MARKETING (API keys only, never a connected AI app) | `campaigns:read` |
| `whatsapp_template_infer_bindings_create` | `POST /whatsapp-templates/{id}/infer-bindings` | Re-run the binder over every slot ("volver a sugerir") (API keys only, never a connected AI app) | `campaigns:write` |
| `whatsapp_flows_list` | `GET /whatsapp-flows` | Live list of a channel's WhatsApp Flows (composer picker) | `conversations:read` |
| `whatsapp_flows_managed_create` | `POST /whatsapp-flows/managed` | Create a flow in the builder | `campaigns:write` |
| `whatsapp_flows_managed_update` | `PATCH /whatsapp-flows/managed/{id}` | Update a flow (drafts and published flows, in place) | `campaigns:write` |
| `whatsapp_flows_sync_create` | `POST /whatsapp-flows/sync` | Reconcile a channel's managed flows against Meta (destructive: only on the person’s yes) | `campaigns:write` |
| `whatsapp_flows_managed_test_send_create` | `POST /whatsapp-flows/managed/{id}/test-send` | Send a flow to a phone for testing | `campaigns:write` and `messages:send` |
| `email_templates_create` | `POST /email-templates` | Save a template | `campaigns:write` |
| `email_template_update` | `PATCH /email-templates/{id}` | Update a template | `campaigns:write` |
| `email_template_duplicate_create` | `POST /email-templates/{id}/duplicate` | Duplicate a template | `campaigns:write` |
| `email_template_delete` | `DELETE /email-templates/{id}` | Delete a template (destructive: only on the person’s yes) | `campaigns:write` |
| `campaign_results_list` | `GET /campaigns/{id}/results` | The campaign’s results | `campaigns:read` |
| `campaign_reply_automations_list` | `GET /campaigns/{id}/reply-automations` | The automations this campaign’s replies start | `campaigns:read` |
| `campaigns_reply_automations_list` | `GET /campaigns/reply-automations` | The automations every campaign’s replies start | `campaigns:read` |
| `workflows_from_template_create` | `POST /workflows/from-template` | Create an automation from a ready-made one | `workflows:write` |
| `campaign_update` | `PATCH /campaigns/{id}` | Edit a campaign | `campaigns:write` |
| `campaign_delete` | `DELETE /campaigns/{id}` | Delete a campaign (destructive: only on the person’s yes) | `campaigns:write` |
| `audience_get` | `GET /audiences/{id}` | Fetch one audience | `campaigns:read` |
| `audiences_stats_list` | `GET /audiences/stats` | Sizes and reach for several audiences | `campaigns:read` |
| `audiences_overlap_list` | `GET /audiences/overlap` | Overlap of two audiences | `campaigns:read` |
| `audiences_condition_data_list` | `GET /audiences/condition-data` | Which data-dependent conditions can match anyone | `campaigns:read` or `leads:read` |
| `audience_delete` | `DELETE /audiences/{id}` | Delete an audience (destructive: only on the person’s yes) | `campaigns:write` |
| `conversation_messages_create` | `POST /conversations/{id}/messages` | Send a message to the customer | `conversations:write` and `messages:send` |
| `conversation_templates_create` | `POST /conversations/{id}/templates` | Send an approved WhatsApp template | `conversations:write` and `messages:send` |
| `conversation_flows_create` | `POST /conversations/{id}/flows` | Send a published WhatsApp Flow | `conversations:write` and `messages:send` |
| `conversation_location_create` | `POST /conversations/{id}/location` | Send a location pin to the customer | `conversations:write` and `messages:send` |
| `conversation_attachments_create` | `POST /conversations/{id}/attachments` | Send a file to the customer (multipart/form-data) | `conversations:write` and `messages:send` |
| `conversation_voice_create` | `POST /conversations/{id}/voice` | Send a voice note (multipart/form-data) | `conversations:write` and `messages:send` |
| `macro_apply_create` | `POST /macros/{id}/apply` | Run a macro as-is | `macros:read` and `conversations:write` and `messages:send` |
| `macro_run_create` | `POST /macros/{id}/run` | Send the reviewed draft and run the side-effects | `macros:read` and `conversations:write` and `messages:send` |
| `macro_prepare_list` | `GET /macros/{id}/prepare` | Resolve a macro for the composer | `macros:read` |
| `appointment_cancel_create` | `POST /appointments/{id}/cancel` | Cancel an appointment (destructive: only on the person’s yes) | `appointments:delete` and `messages:send` |
| `followups_overview_list` | `GET /followups/overview` | Recipes plus channel readiness for the settings screen | `followups:read` |
| `followup_get` | `GET /followups/{id}` | Get one follow-up recipe | `followups:read` |
| `followups_channels_list` | `GET /followups/channels` | Which channels follow-ups may use | `followups:read` |
| `followups_channels_replace` | `PUT /followups/channels` | Toggle the channels follow-ups may use | `followups:write` |
| `followups_subscriptions_list` | `GET /followups/subscriptions` | List a contact’s follow-up subscriptions | `followups:read` |
| `followups_subscription_delete` | `DELETE /followups/subscriptions/{id}` | Cancel one waiting subscription (destructive: only on the person’s yes) | `followups:write` |
| `followups_recontacto_list` | `GET /followups/recontacto` | Get the Recontacto cadence configuration | `followups:read` |
| `followups_lead_review_list` | `GET /followups/lead-review` | Get lead review config and the score calibration curve | `followups:read` |
| `followups_template_requests_list` | `GET /followups/template-requests` | List open WhatsApp template requests | `followups:read` |
| `followups_template_request_update` | `PATCH /followups/template-requests/{id}` | Dismiss a template request or mark it created | `followups:write` |
| `email_template_get` | `GET /email-templates/{id}` | Fetch one template | `campaigns:read` |
| `whatsapp_flows_managed_get` | `GET /whatsapp-flows/managed/{id}` | Fetch one managed flow | `campaigns:read` |
