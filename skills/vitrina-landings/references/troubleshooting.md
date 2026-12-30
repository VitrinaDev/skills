# Troubleshooting

Every refusal carries a stable `code`; `details` says where. Re-read before you retry, fix one thing at a time, and tell the person in plain words what only they can fix.

## «Tool not found» and the long tool list

A connection may list hundreds of tools (about 650 for a key with landings scopes). Landings need four: `landing_overview`, `search_operations`, `describe_operation` and `call_operation`. Every name written here as `call_operation <operation id>` is an operation id: calling it as a tool answers «Tool … not found» (`-32602`). Call the tool `call_operation` with `operation_id` set to that id instead, after `describe_operation` once to read its arguments. `search_operations` finds an operation by what it does when you do not know its id.

## Refusals when writing

| Answer | Meaning | What to do |
|---|---|---|
| `409 landing_revision_conflict` | Someone (the app, a colleague, another agent) changed the landing after you read it. `details.current_revision` is the new one. | Re-read with `call_operation landing_get`, apply your change again on the new draft. Never resend the old draft over theirs. |
| `400 sitio_kind_mismatch` | A section type this kind does not hold, or one over its cap (`details.path`). | Read `call_operation landing_catalog_list` → `sections` for this kind. |
| `400 unknown_fields` | A misspelled or unknown field (`details.paths`). | Read the section's JSON Schema in `call_operation landing_catalog_list`. |
| `400 lead_form_ref_invalid` | A form section's `formId` names no lead form of this workspace, or a section other than `clinicForm` carries one (`details.paths`). | Pick a form from `call_operation lead_forms_list` (or create one) and set its id; only a clinic or general landing's form section takes it. |
| `409 landing_form_linked` | You changed a question, a text, the consent or the board of a form section that shows a lead form (`details.paths`). | Change the form (`call_operation lead_form_update`, then `call_operation lead_form_publish_create`); or remove `formId` from the section first if the person wants this landing to keep a form of its own. |
| `403 lead_form_publish_needs_publish_scope` | Publishing that lead form changes a live landing (`details.landing_ids`), which needs the «Publicar landings» area (or an owner or admin). | The person who connected adds the area in Vitrina, or an owner or admin publishes the form. |
| `400 anchor_missing` | A button points at an `#anchor` no section has yet. | Add the target section first, then set the button. |
| `400 media_not_hosted` | An image URL that is not this workspace's hosted media. | Host it first (`call_operation landing_media_from_url_create` or the upload door) and use the URL it returns. |
| `400 landing_slug_reserved` / `409 landing_slug_taken` | The address word is reserved (`gracias`, `privacidad`, `terminos`, `stock`, `preview`…) or used by another landing. | Pick another `slug`. |
| `400 landing_template_invalid` | `start: "loteo"` on a landing that is not real estate, without `subject`, or with a project that is not a loteo (`details.field`). | Use it only for a real-estate landing whose subject is a loteo; any other project starts with `start: "starter"` or `"blank"`. |
| `400 meta_pixel_not_allowed` | A browser Meta pixel on a clinic landing. | Never set one on a clinic landing: its conversions reach Meta only from the server. |
| `400 custom_css_unreadable` | The custom CSS check could not read the text, or nothing usable was left once it was checked (`details.removed` names each removal; empty when the CSS held only comments); the stored CSS was not changed. | Fix what `details.removed` names, or send simpler CSS (plain rules, `@media`, `@supports`, `@keyframes`). To remove the CSS on purpose, send an empty string. |
| `400 custom_css_too_large` | Once scoped under `[data-vs-root]` the custom CSS would pass 20 000 characters (`details.sent_chars`, `details.stored_chars`, `details.limit`); nothing was stored. | Send fewer selectors with more declarations each: the limit is on what is stored, and scoping adds a prefix to every selector. |
| `400 section_variant_invalid` | A section `style.variant` its type does not take (`details.allowed`). | Pick one of `details.allowed`, or leave `variant` out. |
| `400 custom_block_refused` | A custom block's HTML holds something outside the allow-list or a pixel or tag loader (`tracker_not_allowed`), its script shows a refused construct (`js_*`, among them `js_nonce_read`, `js_script_element`, `js_top_navigation` and `js_cookie_domain`), a library is not hosted (`library_unknown`, `details.valid_libraries`) or has no script (`libraries_without_script`), or a size cap is passed. `details.refusals` lists each `reason` and `construct`; `details.path` ends in the prop concerned (`.html`, `.css`, `.js`, `.libraries`). | Fix each one (the table in [`custom-blocks.md`](custom-blocks.md) says what to write instead) and send the block again. Tracking goes in `call_operation landing_tracking_replace`. |
| `403 landing_kind_not_allowed` | A kind this workspace does not build (`details.allowed_kind`), or another kind's playbook or catalogue. | Use the workspace's own kind, from `landing_overview`. |
| `403 landings_not_available` | This workspace builds no landings. | Say so and stop. |
| `403` with a missing scope | The connection lacks the «Landings», «Marca del sitio» or «Publicar landings» area, or the member's role cannot do it. | The person who connected adds the area in Vitrina; an owner or admin can do what a role cannot. |

## Refusals when publishing

| Answer | Meaning | What to do |
|---|---|---|
| `402 landing_charge_not_accepted` | The call did not carry the person's acceptance. `details` holds the price, `terms_version` and `covered_by`: null means publishing starts a charge; any other value means nothing is charged while the coverage lasts, but the acceptance is still required. | Tell the person the price, ask, and resend with `accept_charge: true` and `accepted_terms_version` only after their yes. |
| `409 landing_terms_changed` | The terms (or the price) changed since you showed them. | Show the new ones and ask again. |
| `402 landing_billing_enrollment_required` | The workspace has no payment method and is not invoiced. | An owner or admin adds a card or PAC at `details.publish_gate.enroll_path`. |
| `403 landing_publish_not_enabled` | Publishing is not available: suspended by Vitrina, or not offered to this workspace (`details.reason`). | Say so; nothing to retry. |
| `402 landing_workspace_inactive` | The workspace is deactivated or closed. | The owner settles it with Vitrina first. |
| `409 landing_not_publishable` | Readiness still has reasons. | Read `call_operation landing_readiness_list` and clear them. |

## Readiness reasons

`call_operation landing_readiness_list` → `reasons` block publishing; `warnings` never do. `call_operation landing_catalog_list` → `reason_codes` explains each for this kind. The usual ones:

- `form_consent_missing`: a visible form has no consent text. Write one (see [`copy.md`](copy.md)) and get the person's OK.
- `form_missing` / `form_hidden`: the landing has no form section of its kind, or it is hidden. Add or show it: the form stays a Vitrina section whatever custom code the page holds (see [`custom-blocks.md`](custom-blocks.md), «Locked parts»).
- `locked_part_targeted` (a warning): custom CSS or a block's CSS or script names the consent, submit, legal, price, pay or cookie-banner hook. Remove that code.
- `video_not_ready` / `video_missing`: the sales video or the film (or its vertical cut) is still processing, failed, or was deleted. Poll `call_operation tenant_sitio_video_get`; a failed one is imported again. A loteo template's film is imported when the landing is created and is usually ready a few minutes later.
- `section_not_rendered_yet`: the published page does not draw this section type yet (today `film` and `photoStory`). Tell the person; hide or remove the section to publish now, or keep the draft until Vitrina's page shows it. Never rebuild it as a custom block to get around it.
- `photo_story_too_few_photos`: a visible photo story holds fewer than 2 photos. Add hosted photos the developer gives, or hide the section.
- `text_unknown_placeholder`: a `{token}` the kind does not fill. Only the tokens the catalogue lists.
- `form_pipeline_invalid`: the form's board or stage is gone. Leave both out to use the default board (on a section that shows a lead form, change the form's `destination`).
- `lead_form_not_published` / `lead_form_missing`: the form section shows a lead form that was never published, or that was deleted. Publish it (`call_operation lead_form_publish_create`), or create or pick another one and set its id on the section.
- `booking_without_form`, `booking_landing_invalid`, `booking_cannot_charge` (clinic): the booking step needs a form before it, an active «Reserva online» page, and a way to charge its deposit. The last one is the person's: they connect a payment account in Vitrina.
- `consignment_offer_missing` (consignment): the dealer sets up its Oferta de consignación in Vitrina.
- `landing_subject_missing`, `project_inactive`, `visit_without_form`, `visit_hours_missing` (real estate): the landing needs an active project, the visit picker a form before it and a sala de ventas with hours.
- `theme_contrast_low`: a text colour the landing's own theme set is under 4.5:1 (see [`styling.md`](styling.md)).

Warnings (they never block; report each one to the person as it is, and never «repair» one by changing copy, colours or the brand on your own):

- `project_facts_not_rendered_yet` (on a real-estate hero): the project's live comuna, available units and «desde UF» are not on the published page yet; the hero shows its own text. Say so; nothing to fix.
- `first_contact_not_ready` (on the form): leads from this form will not get the workspace's automatic WhatsApp first message. `reason` says why (`no_whatsapp`: no number connected; `no_template`: no approved first-contact template; `source_off`: first contact switched off) and `fix` where a person fixes it in Vitrina. Tell the person in those words; do not rewrite the consent text or the thank-you page to hide it. A form whose «Primer contacto» is a flow gets it only when that flow falls back to the workspace's first contact; a form set to «Nada» never gets it.
- `first_contact_flow_missing`, `first_contact_flow_not_active`, `first_contact_flow_not_for_this_form` (on a form whose first contact is a flow): the flow is gone, paused or its form path is off, or it no longer starts from this form, so the form uses the workspace's first contact meanwhile. `first_contact_flow_silent`: the flow writes to nobody. `first_contact_flow_not_ready`: the flow needs attention. Each has a `message`; report it as it is.
- `theme_incomplete` and a border that does not show: see [`styling.md`](styling.md).

A reason only the person can clear goes into the hand-over, with where in Vitrina it is done. Hide a section (`call_operation landing_section_update` with `hidden: true`) only when the person agrees.

## «Custom code switched off by Vitrina»

A landing whose `custom_code_off` is set (in `landing_overview`, `call_operation landing_get` and `call_operation landing_readiness_list`, with `since` and `reason`) had its custom code switched off by Vitrina staff: the page and its preview are served without its custom blocks (their HTML, CSS and script) and without its `customCss`. Every other section, the form and the footer keep serving. Publishing does not turn it back on, and no connection or member of the workspace can.

- Tell the person, in plain words, that Vitrina switched the custom code of this landing off on that date, and relay `reason` as it is written.
- Only Vitrina support turns it back on: the person contacts them, usually after fixing what `reason` names.
- Do not work around it: never rebuild the blocks as other sections, move their code into another landing or a duplicate (a duplicate keeps the switch), or restyle the page to look like them. You may still edit the blocks in the draft if the person asks (to fix what `reason` names); they stay off the page until Vitrina turns the code back on.

## «I published, but the page did not change»

The public page reads the published landing on its next visit and keeps it for a short time: a change shows within one or two minutes of a visit, and the first visitor after a quiet period can still see the previous version once. Check `call_operation landing_get` → `published_revision` equals the revision you published; if it does, wait a minute and reload. A change made after the last publish is only in the draft: it needs another publish (no new charge for a landing that is already live).
