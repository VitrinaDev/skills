# vitrina-landings over the REST API

For an agent with a Vitrina API key and no MCP connection. Generated from Vitrina’s published OpenAPI; every operation this skill names is here, nothing else.

- Base URL `https://api.vitrinadev.com/api/v1`; every call sends `Authorization: Bearer <your API key>`; bodies are JSON.
- Where the skill writes `call_operation {operation_id, params, body}`, `params` are this table’s path and query parameters and `body` is the JSON body.
- The full contract of each operation (fields, errors, examples) is in the published spec, `GET https://api.vitrinadev.com/api/v1/docs/openapi.json`, under its `operationId`.
- A key does only what its scopes allow; «Needs» names the scopes each call requires (`a or b` = either).

| Operation | Call | What it does | Needs |
|---|---|---|---|
| `landing_playbook_get` | `GET /landing-playbooks/{kind}` | The playbook to build a landing of a kind from one request | `tenant:read` or `landings:read` |
| `lead_forms_list` | `GET /lead-forms` | List the lead forms of the workspace | `tenant:read` or `landings:read` |
| `lead_forms_create` | `POST /lead-forms` | Create a lead form | `tenant:write` or `landings:write` |
| `lead_form_publish_create` | `POST /lead-forms/{id}/publish` | Publish a lead form's draft | `tenant:write` or `landings:write` |
| `landings_create` | `POST /landings` | Create a landing | `tenant:write` or `landings:write` |
| `landing_media_from_url_create` | `POST /landing-media/from-url` | Import a landing image from a public URL | `tenant:write` or `landings:write` |
| `landing_media_uploads_create` | `POST /landing-media/uploads` | Start a presigned landing image upload | `tenant:write` or `landings:write` |
| `landing_media_upload_complete_create` | `POST /landing-media/uploads/{id}/complete` | Finish a presigned landing image upload | `tenant:write` or `landings:write` |
| `tenant_sitio_videos_imports_create` | `POST /tenant/sitio-videos/imports` | Import a sales video from a public URL | `tenant:write` or `landings:write` |
| `landing_sections_create` | `POST /landings/{id}/sections` | Add a section to a landing | `tenant:write` or `landings:write` |
| `landing_readiness_list` | `GET /landings/{id}/readiness` | What still blocks publishing a landing | `tenant:read` or `landings:read` |
| `landing_catalog_list` | `GET /landing-catalog` | What a landing of a kind may hold (the catalogue) | `tenant:read` or `landings:read` |
| `landing_preview_links_create` | `POST /landings/{id}/preview-links` | Get a preview link of the landing draft | `tenant:write` or `landings:write` |
| `landing_charges_list` | `GET /landing-charges` | What the published landings cost | `tenant:read` or `landings:read` |
| `landing_publish_create` | `POST /landings/{id}/publish` | Publish the landing draft | `tenant:write` or `landings:publish` |
| `lead_form_install_list` | `GET /lead-forms/{id}/install` | Read how to install a lead form | `tenant:read` or `landings:read` |
| `lead_form_update` | `PATCH /lead-forms/{id}` | Change a lead form's draft, name or live settings | `tenant:write` or `landings:write` |
| `landing_unpublish_create` | `POST /landings/{id}/unpublish` | Take the landing off the site | `tenant:write` or `landings:publish` |
| `landing_options_list` | `GET /landing-options` | The records a landing's forms point at | `tenant:read` or `landings:read` |
| `landing_section_update` | `PATCH /landings/{id}/sections/{section_id}` | Edit, hide, anchor or restyle a section | `tenant:write` or `landings:write` |
| `landing_get` | `GET /landings/{id}` | Read a landing: its draft, published snapshot and revision | `tenant:read` or `landings:read` |
| `landing_tracking_replace` | `PUT /landings/{id}/tracking` | Set a landing's tracking ids (GA4, Meta pixel) | `tenant:write` or `landings:write` |
| `site_brand_list` | `GET /site-brand` | Read the shared site brand | `tenant:read` or `landings:read` |
| `landing_restore_previous_create` | `POST /landings/{id}/restore-previous` | Put the previous published version back live (destructive: only on the person’s yes) | `tenant:write` or `landings:publish` |
| `lead_form_get` | `GET /lead-forms/{id}` | Read a lead form: its draft, published version and live settings | `tenant:read` or `landings:read` |
| `lead_form_delete` | `DELETE /lead-forms/{id}` | Delete a lead form (destructive: only on the person’s yes) | `tenant:write` or `landings:write` |
| `lead_form_pause_create` | `POST /lead-forms/{id}/pause` | Pause a lead form | `tenant:write` or `landings:write` |
| `lead_form_resume_create` | `POST /lead-forms/{id}/resume` | Resume a paused lead form | `tenant:write` or `landings:write` |
| `lead_form_rotate_key_create` | `POST /lead-forms/{id}/rotate-key` | Replace a lead form's embed key (destructive: only on the person’s yes) | `tenant:write` or `landings:write` |
| `tenant_external_forms_qualifying_replace` | `PUT /tenant/external-forms/qualifying` | Replace the qualifying rules of forms hosted outside Vitrina | `tenant:write` |
| `tenant_external_forms_qualifying_list` | `GET /tenant/external-forms/qualifying` | Read the qualifying rules of forms hosted outside Vitrina | `tenant:read` |
| `landing_draft_update` | `PATCH /landings/{id}/draft` | Replace draft keys: theme, footer, brand, SEO, sticky button, thank-you page, custom CSS | `tenant:write` or `landings:write` |
| `landing_update` | `PATCH /landings/{id}` | Rename a landing, change its slug, lead source or project | `tenant:write` or `landings:write` |
| `site_brand_replace` | `PUT /site-brand` | Change the shared site brand | `tenant:write` or `site_brand:write` |
| `tenant_sitio_video_get` | `GET /tenant/sitio-videos/{id}` | Read a sales video record | `tenant:read` or `landings:read` |
