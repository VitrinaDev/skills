# vitrina-contacts over the REST API

For an agent with a Vitrina API key and no MCP connection. Generated from Vitrina’s published OpenAPI; every operation this skill names is here, nothing else.

- Base URL `https://api.vitrinadev.com/api/v1`; every call sends `Authorization: Bearer <your API key>`; bodies are JSON.
- Where the skill writes `call_operation {operation_id, params, body}`, `params` are this table’s path and query parameters and `body` is the JSON body.
- The full contract of each operation (fields, errors, examples) is in the published spec, `GET https://api.vitrinadev.com/api/v1/docs/openapi.json`, under its `operationId`.
- A key does only what its scopes allow; «Needs» names the scopes each call requires (`a or b` = either).

| Operation | Call | What it does | Needs |
|---|---|---|---|
| `contacts_import_create` | `POST /contacts/import` | Import contacts (dry_run returns the dedupe plan without writing) | `contacts:write` |
| `contact_tags_create` | `POST /contacts/{id}/tags` | Tag a contact | `contacts:write` |
| `contacts_tags_bulk_create` | `POST /contacts/tags/bulk` | Tag many contacts at once | `contacts:write` |
| `tags_create` | `POST /tags` | Create a tag, or get the existing one | `tags:write` |
| `tag_replace` | `PUT /tags/{id}` | Rename a tag’s display name | `tags:write` |
| `tag_delete` | `DELETE /tags/{id}` | Delete a tag (destructive: only on the person’s yes) | `tags:write` |
| `conversation_tags_create` | `POST /conversations/{id}/tags` | Attach a tag to a conversation | `tags:write` |
| `conversation_tag_delete` | `DELETE /conversations/{id}/tags/{tag_id}` | Detach a tag from a conversation | `tags:write` |
| `tags_suggest_list` | `GET /tags/suggest` | Ask the model to suggest tags for a conversation (API keys only, never a connected AI app) | `tags:read` |
| `custom_attributes_list` | `GET /custom-attributes` | List attribute definitions | `custom_attributes:read` |
| `contact_attributes_replace` | `PUT /contacts/{id}/attributes` | Upsert custom attributes on a contact | `contacts:write` |
| `contact_attribute_file_create` | `POST /contacts/{id}/attributes/{key}/file` | Upload a file into a contact’s file attribute | `contacts:write` |
| `contact_update` | `PATCH /contacts/{id}` | Update a contact | `contacts:write` |
| `contacts_create` | `POST /contacts` | Create a contact | `contacts:write` |
| `contact_tag_delete` | `DELETE /contacts/{id}/tags/{tagId}` | Untag a contact (destructive: only on the person’s yes) | `contacts:write` |
| `tags_list` | `GET /tags` | List tags | `tags:read` |
| `conversation_tags_list` | `GET /conversations/{id}/tags` | List the tags on a conversation | `tags:read` |
| `contact_timeline_list` | `GET /contacts/{id}/timeline` | One chronological feed of everything that happened to a contact | `contacts:read` |
| `contact_conversations_list` | `GET /contacts/{id}/conversations` | A contact’s conversations across every channel | `contacts:read` |
| `contact_block_create` | `POST /contacts/{id}/block` | Block or unblock a contact | `contacts:write` |
| `contact_archive_create` | `POST /contacts/{id}/archive` | Archive or unarchive a contact | `contacts:write` |
| `contact_report_spam_create` | `POST /contacts/{id}/report-spam` | Flag or unflag a contact as spam | `contacts:write` |
| `contact_bot_replies_disabled_create` | `POST /contacts/{id}/bot-replies-disabled` | Turn the AI off (or back on) for one contact, on every channel | `contacts:write` |
| `contact_team_account_create` | `POST /contacts/{id}/team-account` | Mark a contact as the workspace’s own team (or not) | `contacts:write` |
| `contact_outbound_preferences_list` | `GET /contacts/{id}/outbound-preferences` | A contact’s scope-aware consent / do-not-contact ledger | `contacts:read` |
| `contact_attributes_list` | `GET /contacts/{id}/attributes` | Custom attributes on a contact, merged with their definitions | `contacts:read` |
| `contact_attribute_delete` | `DELETE /contacts/{id}/attributes/{key}` | Delete one custom attribute from a contact (destructive: only on the person’s yes) | `contacts:write` |
| `custom_attribute_delete` | `DELETE /custom-attributes/{id}` | Delete a definition (destructive: only on the person’s yes) | `custom_attributes:write` |
| `contacts_export_list` | `GET /contacts/export` | Export contacts as a CSV file | `contacts:read` |
| `contacts_marketable_count_list` | `GET /contacts/marketable-count` | How many contacts email marketing may reach | `contacts:read` |
