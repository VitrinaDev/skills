# Publishing, billing and changing a live landing

## What costs money

- Drafts and preview links are free, always.
- Each **published** landing is charged per month, prorated by day: a day it was published at any moment counts. The price and the current terms come from `call_operation landing_charges_list` (`pricing`, `terms_version`); never quote a price from memory or from this text.
- Publishing needs the workspace's **landing add-on**. A person can turn it on in Vitrina (Complementos), and the first accepted publish turns it on too. Turning it on charges nothing by itself: each landing's charge starts at its own accepted publish.

## Before publishing: read the gate

`call_operation landing_charges_list` → `publish_gate.state`:

- `ready`: the workspace can publish. `ready_via` says why (`payment_method`, `invoiced`, `not_billed`, `covered`).
- `needs_enrollment`: the workspace has no way to pay yet. An owner or admin adds a card or PAC at `publish_gate.enroll_path`; until then nobody can publish a new landing.
- `suspended` or `not_offered`: publishing is not available to this workspace (Vitrina suspended the add-on, or it is not offered here, for example a demonstration space). Say so; nothing you do changes it.

`covered_by` (when not null) means no price applies to this workspace's landings: `complimentary` (granted free), `contract` (a fixed monthly contract covers it) or `not_billed` (the workspace is never billed). Tell the person that nothing is charged while that coverage lasts. The publish still needs the acceptance below: send `accept_charge: true` and `accepted_terms_version` in a covered workspace too. It records the price and terms that would apply if the coverage ends.

## The acceptance

1. Tell the person, in their language, the exact price as `call_operation landing_charges_list` gives it, that it is charged only for the days the landing stays published, and that they can unpublish whenever they want. If it is covered, say that nothing is charged now, and that this price would apply if the coverage ends.
2. Wait for their explicit yes to THAT price in this conversation. A yes to «publícala» before you told them the price is not an acceptance: tell them the price and ask again.
3. `call_operation landing_publish_create` with `expected_revision`, `accept_charge: true` and `accepted_terms_version` = the `terms_version` you showed.

Never accept a charge on the person's behalf, never reuse an acceptance from an earlier conversation, never publish to «test» a page. Republishing a landing that is already live (a newer revision) opens no new charge and needs no new acceptance. Who may accept: an owner, an admin, or a Consultor, through a connection that holds the «Publicar landings» area.

## Editing a live landing

Changes go to the draft; visitors see the published revision until you publish again. Make the change, read readiness, send the preview link, and republish on the person's yes. After a publish, the public page shows it on its next visit, usually within one or two minutes; the first visitor after a quiet period may still see the previous version for a moment.

## Going back to the previous version

Every publish that changes what is live keeps the version it replaced (one is kept, until the landing is unpublished: an unpublish forgets it). `call_operation landing_get` shows both: `published_version` and `previous_version`, each with `revision`, `first_published_at` and `first_published_by_label` (when that content was first published and by whom; a restore never changes them), `live_since` on the live one, and a `summary` without content: its sections in order and, in `changed_from_other`, which sections (`added`, `removed`, `changed`, `moved`) and page settings differ (`same_content` when none). When the person wants the page as it was before, tell them both versions (number, first published when and by whom) and what changes if they go back, in plain words, and ask. Only after their explicit yes call `call_operation landing_restore_previous_create` with `expected_published_revision` = the `published_version.revision` you showed. The previous version goes live within one or two minutes; the one live until now becomes the previous one, so the same call puts it back. It costs nothing (the landing stays published under its current charge) and it does not touch the draft: afterwards the draft still holds the newer content, so a later publish puts that back live. Refusals: 409 `landing_no_previous_version` (none kept yet), `landing_not_published` (publish it instead), `landing_published_changed` (read again and ask again), `landing_not_publishable` (the old version fails a publish check today: fix the draft and publish).

## The main landing

The workspace's first landing is its main one (served at the site root). Making another landing main (`call_operation landing_update` with `is_main: true`) needs the publish area too, and the new main must already be published while the current main is live. A dealership's stock site keeps the root: there a landing cannot be main.

## Unpublishing

`call_operation landing_unpublish_create` on the person's yes takes the landing down; its charge stops after that day. Publishing it again later is a new charge and a new acceptance. A published landing cannot be deleted: unpublish it first.
