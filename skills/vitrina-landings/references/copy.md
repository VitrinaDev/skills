# Copy on a landing

Everything on a landing is the business's public voice. The playbook's «Copy rules» for the kind come first; this file holds what applies to every kind.

## Register

- Write in Spanish as the business writes to its customers, in ONE register for the whole page: «tú», «usted», or «vos» where the business itself writes vos. Never mix.
- Decide it from the business's own material (its website, Instagram captions, how its team writes on WhatsApp). Without a clear signal, the playbook's default for the kind applies (clinics «tú», dealerships «usted»). The playbook's examples come in both registers: use the one you chose.
- Chilean Spanish, neutral and warm: short lines, one idea per section, the customers' own words where the business gave them. No slang, no «¿/¡» in the prefilled WhatsApp message (it is chat copy).
- Every title may carry ONE `*emphasis*` span; `**bold**` only in closing lines.

## What a page never claims

- No result, guarantee, «100 %», «el mejor», «sin dolor» as an absolute, diagnosis, statistic or credential the business did not give you.
- No typed price, discount, commission, rate or «UF» figure. Prices reach the page from the workspace's own setup: a clinic's through the `{monto}` token of a bound booking page, a consignment's terms from its Oferta de consignación, a project's «desde UF» from its price list.
- No invented scarcity («10 cupos»). Scarcity only with a true reason the business gave.
- No invented review, case, testimonial, person, photo or video. Real reviews are quoted verbatim, with the name as the reviewer published it.
- Never carry copy written for another treatment or offer into a new landing (an implant page's facts on a cleaning page, its slug, its steps): from another landing or brief, use only what applies to this one, and ask the person about the rest.
- Never promise how fast the team answers («te escribimos en 5 minutos»). Say what happens: «te contactaremos para coordinar».
- Name WhatsApp on the page (the form's intro, the thank-you lede and steps) only when a lead from that form really gets a WhatsApp message: on a clinic landing whose form uses the workspace's first contact, when `call_operation landing_options_list` → `form.first_touch.ready` is true and `call_operation landing_readiness_list` shows no `first_contact_not_ready` on the form; a form whose first contact is a flow only when the person confirms that flow writes by WhatsApp and readiness shows none of its `first_contact_flow_*` warnings; a form set to «Nada», and any other kind, never. Otherwise keep it neutral («te contactaremos», «nos pondremos en contacto contigo») and say why in the hand-over. Never copy a thank-you page from another landing without this check: its words were written for that page's situation.
- On a page that will receive Meta ads, no side-by-side before/after images and no question addressed to a health condition («¿sufres de…?»): describe the outcome or the process instead.

## The consent text

Every form carries a consent text (`consent: { mode: "notice", text }`); its version is derived by the server. Use the business's own text when it has one. Otherwise propose a short one that names the business, says how it will contact the person and what for, and that the data is used only for that; show it to the person and get their OK before publishing. Readiness answers `form_consent_missing` when a visible form has none.

## What never goes on a public page

A landing is public by definition. Never put in a section, an image, a caption or the thank-you page: a patient's, buyer's or seller's name, phone, e-mail, RUT, address, condition, treatment or conversation; a screenshot of the inbox or of a chat; an internal price list or margin; a key or a link meant for staff. Reviews and cases appear only as the business published them, with its consent.
