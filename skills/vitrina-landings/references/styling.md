# Styling a landing: brand, theme, presets, fonts, contrast, custom CSS

What a landing looks like comes from two layers, read in this order by the page:

1. **The site brand** (`call_operation site_brand_list` / `call_operation site_brand_replace`): logo, favicon, wordmark, contact, footer, legal pages and a `theme`. It is shared by every landing of the workspace and is the default of each one.
2. **The landing's own theme** (`theme` in `call_operation landing_draft_update`): optional. It overrides the brand theme token by token, for this landing only. A landing without a theme of its own draws the brand exactly.

Use the brand for the business's identity; give a landing its own theme only when the person wants that page to look different (another service, another audience, a campaign). When the person's colours for a landing differ from the saved brand, set them as that landing's theme, leave the shared brand untouched, and tell them so (the logo, wordmark and footer still come from the brand). Before you do, say in one line that those colours differ from the business's own (name both) and recommend the business's own: a patient who arrives from an ad or from the business's site should recognise it. Then follow their answer.

Whoever chose the colours, they take roles, not grounds: the page stays light (`base: "light"`), the deep colour goes on headings, buttons and at most one dark band, the accent on small things. `base: "dark"` only when the business's own brand is dark or the person asks for a dark page in those words. The composition rule for custom blocks is in [`custom-blocks.md`](custom-blocks.md) («A light page by default»).

## Where the choices come from

`call_operation landing_options_list` → `theme` gives everything you may choose from, for this workspace's kind:

- `fonts`: the self-hosted font families; a theme names them by `key` (never a font that is not in the list).
- `presets`: complete, ready-made themes that already pass the contrast rule. The ones made for this kind come first. Today: `clinica_serena` (deep green on warm paper, classic serif titles), `dental_luminoso` (clinical blue, white grounds, geometric sans), `estetica_editorial` (powdered pink, magazine titles), `automotriz_nocturno` (graphite ground, amber accent, technical sans), `concesionario_clasico` (navy and brand red on white, sturdy sans) and `inmobiliaria_arquitectura` (stone, terracotta, contemporary serif). Any kind may use any preset. With no brand material, use the FIRST preset listed (the first made for this kind), never a later one you prefer, and tell the person the look is that Vitrina preset, not their palette.
- `required_keys`: the six tokens a theme needs to stand on its own: `primary_color`, `base` (`light` or `dark`), `display_font`, `body_font`, `radius`, `density`.
- `contrast.rule`: the rule below, as the server states it.

The JSON Schema of every token is in `call_operation landing_catalog_list` → `draft_keys.theme`.

## Tokens a theme may set

- Colours (`#RRGGBB`): `primary_color`, `surface_color`, `soft_color`, `accent_color`, `ink_color`, `muted_color`, `border_color`, `on_primary_color`.
- Fonts: `display_font`, `body_font`, `label_font`.
- Type: `font_size_base`, `heading_scale`, `heading_weight`, `heading_case`, `label_tracking`.
- Shape and space: `radius`, `button_shape`, `image_radius`, `density`, `section_space`.
- Components: `button_style`, `button_case`, `card_style`, `dock_style`, `hero_logo_size`.

`theme` is replaced whole on every write: send every token you keep. Start from the preset closest to the business, or from the brand theme, and change only what the person asked for. Colours come from the business's own logo and Instagram, never from taste.

## The contrast rule

- Colours you do **not** set are derived by the page, readable by construction.
- A text colour you **do** set (`ink_color`, `muted_color`, `on_primary_color`, and `primary_color` when `button_style` is outline) must reach 4.5:1 on the ground it sits on. On a landing with its own theme, falling short is the readiness reason `theme_contrast_low` (with `pair`, `ratio`, `min`): the draft still saves, publishing waits. Pick a darker or lighter colour, or remove that token so the page derives it.
- A border under 1.2:1, or a theme missing one of the six required keys (`theme_incomplete` with `missing`), is a readiness **warning**: it never blocks.
- The brand's own issues are reported only by `call_operation site_brand_list` → `theme_warnings`, never on a landing that draws the brand.

**Warnings are reported, never repaired.** Tell the person, in plain words, what each warning says (which colour, on what, how far off). Change the brand or a landing's theme only when the person asks for that change: the brand is the business's, and a page you «fix» silently is a page they did not choose.

## One section's own look

Only when the person asks for one section to look different (a dark band, a narrower block, another layout): `call_operation landing_section_update` with `style` (its ground, text, heading and accent colours, spacing, width, alignment, the type's layout `variant` and photo shape; top-level keys replaced, `null` removes one, `style: null` removes it). The variants each type takes are in `call_operation landing_catalog_list` → `sections[].variants`, the JSON Schema in `section_style`; a variant the type does not take is `400 section_variant_invalid` with `details.allowed`. A section `text_color` follows the contrast rule above (4.5:1), a `heading_color` 3:1.

## Custom CSS

`customCss` in `call_operation landing_draft_update` is the landing's own stylesheet, for what the theme and section styles cannot say. Target only the selector contract in `call_operation landing_catalog_list` → `custom_css` (`[data-vs-root]`, `[data-vs-section]`, `[data-vs-id]`, `[data-vs-part]`). It is checked on every save and never refused for what it says: what is dangerous is removed and the rest warned, both listed in the answer's `custom_css` with the line of the CSS you sent; the consent, legal and price lines cannot be hidden or covered. Two refusals only, nothing stored: `400 custom_css_unreadable` (the check could not read it, or nothing usable was left once checked: `details.removed` says why; the stored CSS is kept) and `400 custom_css_too_large` (once scoped under `[data-vs-root]` it would pass 20 000 characters: `details.sent_chars`, `details.stored_chars`; send fewer or shorter rules). The 20 000 apply to the CSS once Vitrina has scoped it, and every selector gains the `[data-vs-root]` prefix: keep the landing's CSS well under the limit, prefer fewer selectors with more declarations each, and move a large design into custom blocks (each with its own budget). The stored CSS is the scoped text and can be sent back unchanged. Report the removals and warnings to the person; an empty string removes the CSS.

## Custom blocks

A section drawn from the business's brand as free HTML, CSS and, when you judge the block is better for it, a script: when to use one (playbook step `design`), what the HTML may hold, the refusal reasons, the script contract, the pinned libraries, the locked parts (the form, the legal footer, the tracking), motion by default and three worked examples are in [`custom-blocks.md`](custom-blocks.md). A block matches the Vitrina sections around it by using the theme's font variables (`var(--c-font-display)` for headings, `var(--c-font-body)` for text) and the same centred column; the reference says how. **Read it before writing a block.**

## Not available yet

- Font uploads: only the families in `fonts`.
