# vitrina-finanzas over the REST API

For an agent with a Vitrina API key and no MCP connection. Generated from Vitrina’s published OpenAPI; every operation this skill names is here, nothing else.

- Base URL `https://api.vitrinadev.com/api/v1`; every call sends `Authorization: Bearer <your API key>`; bodies are JSON.
- Where the skill writes `call_operation {operation_id, params, body}`, `params` are this table’s path and query parameters and `body` is the JSON body.
- The full contract of each operation (fields, errors, examples) is in the published spec, `GET https://api.vitrinadev.com/api/v1/docs/openapi.json`, under its `operationId`.
- A key does only what its scopes allow; «Needs» names the scopes each call requires (`a or b` = either).

| Operation | Call | What it does | Needs |
|---|---|---|---|
| `finanzas_accounts_list` | `GET /finanzas/accounts` | Plan de cuentas: the account tree | `finanzas:read` |
| `finanzas_accounts_review_list` | `GET /finanzas/accounts/review` | Plan de cuentas: the monthly review | `finanzas:read` and `finanzas_reports:read` |
| `finanzas_rules_list` | `GET /finanzas/rules` | Reglas: the classification rules | `finanzas:read` |
| `finanzas_resultado_list` | `GET /finanzas/resultado` | Resultado: the operating result by month | `finanzas_reports:read` |
| `finanzas_resultado_items_list` | `GET /finanzas/resultado/items` | Resultado: the documents and movements behind a line | `finanzas_reports:read` |
| `finanzas_cases_list` | `GET /finanzas/cases` | The «Por resolver» inbox: open cases, biggest first | `finanzas:read` |
| `finanzas_case_get` | `GET /finanzas/cases/{id}` | One case with its proposal | `finanzas:read` |
| `finanzas_contrapartes_list` | `GET /finanzas/contrapartes` | List Contrapartes (suppliers and customers) | `finanzas:read` |
| `finanzas_contraparte_timeline_list` | `GET /finanzas/contrapartes/{id}/timeline` | A Contraparte's movements and documents, newest first | `finanzas:read` |
| `finanzas_classifications_list` | `GET /finanzas/classifications` | Classification markers for a page of documents or movements | `finanzas:read` |
| `finanzas_rules_create` | `POST /finanzas/rules` | Create a rule | `finanzas_admin:write` |
| `finanzas_rule_pending_list` | `GET /finanzas/rules/{id}/pending` | «Aplicar a pendientes»: preview | `finanzas:read` |
| `finanzas_rule_apply_create` | `POST /finanzas/rules/{id}/apply` | «Aplicar a pendientes»: apply a rule to unclassified items | `finanzas_admin:write` |
| `finanzas_case_confirm_create` | `POST /finanzas/cases/{id}/confirm` | Confirm a case’s proposal («Resolver») | `finanzas:write` |
| `finanzas_case_confirm_edited_create` | `POST /finanzas/cases/{id}/confirm-edited` | Confirm an edited proposal | `finanzas:write` |
| `finanzas_classifications_bulk_create` | `POST /finanzas/classifications/bulk` | Classify many documents or movements to one account | `finanzas:write` |
| `finanzas_classification_replace` | `PUT /finanzas/classifications/{type}/{id}` | Classify, split or reclassify a document or movement | `finanzas:write` |
| `finanzas_account_update` | `PATCH /finanzas/accounts/{id}` | Rename, move or retag an account | `finanzas_admin:write` |
| `finanzas_account_archive_create` | `POST /finanzas/accounts/{id}/archive` | Archive an account | `finanzas_admin:write` |
| `finanzas_accounts_create` | `POST /finanzas/accounts` | Add an account | `finanzas_admin:write` |
| `finanzas_classification_delete` | `DELETE /finanzas/classifications/{type}/{id}` | Unclassify a document or movement | `finanzas:write` |
| `finanzas_rule_pause_create` | `POST /finanzas/rules/{id}/pause` | Pause a rule | `finanzas_admin:write` |
| `finanzas_account_restore_create` | `POST /finanzas/accounts/{id}/restore` | Restore an archived account | `finanzas_admin:write` |
| `finanzas_automatic_actions_list` | `GET /finanzas/automatic-actions` | Hecho por Vitrina: what Vitrina applied on its own in a month | `finanzas:read` |
| `finanzas_rule_get` | `GET /finanzas/rules/{id}` | A rule | `finanzas:read` |
| `finanzas_classification_get` | `GET /finanzas/classifications/{type}/{id}` | An item’s classification and its history | `finanzas:read` |
| `finanzas_accounts_review_dismiss_create` | `POST /finanzas/accounts/review/dismiss` | Plan de cuentas: «No son la misma» | `finanzas_admin:write` |
