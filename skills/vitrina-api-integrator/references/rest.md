# vitrina-api-integrator over the REST API

For an agent with a Vitrina API key and no MCP connection. Generated from Vitrina’s published OpenAPI; every operation this skill names is here, nothing else.

- Base URL `https://api.vitrinadev.com/api/v1`; every call sends `Authorization: Bearer <your API key>`; bodies are JSON.
- Where the skill writes `call_operation {operation_id, params, body}`, `params` are this table’s path and query parameters and `body` is the JSON body.
- The full contract of each operation (fields, errors, examples) is in the published spec, `GET https://api.vitrinadev.com/api/v1/docs/openapi.json`, under its `operationId`.
- A key does only what its scopes allow; «Needs» names the scopes each call requires (`a or b` = either).

| Operation | Call | What it does | Needs |
|---|---|---|---|
| `contacts_search_list` | `GET /contacts/search` | Search contacts (paged; meta.total is the match count, not the page size) | `contacts:read` |
| `contact_get` | `GET /contacts/{id}` | Get a contact | `contacts:read` |
| `contact_merge_create` | `POST /contacts/{id}/merge` | Merge other contacts into this one (destructive: only on the person’s yes) | `contacts:write` |
| `api_keys_create` | `POST /api-keys` | Create API key (returns plaintext secret once) | `api_keys:write` |
| `api_key_rotate_create` | `POST /api-keys/{id}/rotate` | Rotate API key secret (returns new plaintext secret once) | `api_keys:write` |
| `webhooks_create` | `POST /webhooks` | Create a webhook subscription (returns the plaintext secret once) | `webhooks:write` |
| `webhook_resume_create` | `POST /webhooks/{id}/resume` | Resume an auto-paused webhook subscription | `webhooks:write` |
| `webhook_deliveries_list` | `GET /webhooks/{id}/deliveries` | List webhook delivery attempts | `webhooks:read` |
| `webhook_delivery_redeliver_create` | `POST /webhooks/{id}/deliveries/{deliveryId}/redeliver` | Redeliver one webhook delivery | `webhooks:write` |
| `webhooks_events_list` | `GET /webhooks/events` | The webhook event catalogue and the signing contract | `webhooks:read` |
| `api_keys_list` | `GET /api-keys` | List API keys | `api_keys:read` |
| `api_key_delete` | `DELETE /api-keys/{id}` | Revoke API key (destructive: only on the person’s yes) | `api_keys:write` |
| `webhooks_list` | `GET /webhooks` | List webhook subscriptions | `webhooks:read` |
| `webhook_replace` | `PUT /webhooks/{id}` | Update a webhook subscription | `webhooks:write` |
