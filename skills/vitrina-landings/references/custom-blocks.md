# Custom blocks: the reference

A **custom block** is a section of type `customBlock`: free HTML, its own CSS and, when you judge the block is better for it, a script, drawn inline in the page in section order, on every landing kind. With brand material the playbook draws the visual sections (hero, benefits, proof, offer, team, fit, close) as custom blocks, so each landing looks like its business; the form, the sales video, the FAQ and every hydrated section stay Vitrina sections (playbook step `design`). The playbook's «Custom blocks» rules say what to do while writing (mobile first, contrast, hosted images, the form button, fonts, markup, scripts); this file holds the tables behind them and is not a second copy of those rules.

The machine-readable allow-list is `call_operation landing_catalog_list` → `custom_block` (elements, attributes, every refusal reason, the script contract, the libraries, the locked parts); what this workspace may use is `call_operation landing_options_list` → `custom_block` (limits, `script.available`, `libraries`, `script_network_hosts`, `frame_hosts`).

## Write, change, read back

- Create: `call_operation landing_sections_create` with `section: { id: "s-<key>", type: "customBlock", anchor?, props: { name, html, css, js?, libraries? } }` and `expected_revision`.
- Change: `call_operation landing_section_update` with `props: { html }`, `props: { css }` or `props: { js }` (each key replaced whole), under `expected_revision`. Move, hide and delete it like any section.
- **What is stored is the cleaned markup**, not your text: every `id` gets the prefix `cb_` (and so do `#id` links to it, `aria-labelledby`, `url(#id)` and the `#id` selectors of the block CSS); a link to a section anchor (`#metodo`) is kept as written; a frame gets fixed attributes (lazy loading, sandbox) and a YouTube frame becomes `youtube-nocookie.com`; a `<button>` gets `type="button"`. An SVG from a design tool may keep `xmlns` and `xmlns:xlink` (dropped) and `<use xlink:href="#id">` (stored as `href`). Read the block back with `call_operation landing_get` before you change it.
- The write's answer lists, per block, what the CSS check removed or warned (`custom_block.css.removed` / `warnings`, each with the line you sent) and whether its script changed.
- **A refused save changes nothing.** After `400 custom_block_refused` with `css_unreadable` (a block's CSS), or `400 custom_css_unreadable` (the landing's `customCss`), what was stored before is untouched: fix what the refusal names and send again. To remove CSS on purpose, send it blank (`props: { css: "" }` for a block, `customCss: ""` for the landing).

## What the HTML may hold

Structure and text (`div`, `section`, `article`, `header`, `footer`, `h1`–`h6`, `p`, lists, tables, `figure`, `blockquote`, `details`/`summary`…), images, links, buttons, inline SVG (shapes, gradients, `use`), and frames from YouTube, Vimeo and Google Maps only. On every element: `class`, `id`, `title`, `lang`, `dir`, `role`, `hidden`, `tabindex`, `aria-*` and `data-cb-*`. The exact lists per element are in the catalogue.

A block's own data attributes are `data-cb-<name>` only (any other `data-*` is refused; `data-cb-` then a lowercase letter or digit, then lowercase letters, digits, `-`, `_` or `.`; 46 characters in all): Vitrina never uses that prefix, the page keeps them, and a block script may select on them (`root.querySelectorAll('[data-cb-reveal]')`).

With no image for a spot, design the block without one (a type-led hero, a text-only card): never draw a stand-in illustration, an icon-as-photo or an emoji where a photo would go.

Every button or link in a block that leads to the form carries `data-vs-action="open-form"`, which opens Vitrina's form: never an `#anchor` to the form section, never a form of the block's own.

Anything else is **refused, never stripped**: `400 custom_block_refused` with `details.refusals`, each a `reason`, the `construct` (for example `event_handler_not_allowed` `<img onerror>`) and an `explanation` of the reason with what to write instead. Fix what each names and send the block again.

| `reason` | What was refused | Write instead |
|---|---|---|
| `script_not_allowed` | `<script>`, `<noscript>` | the script in `props.js` |
| `style_element_not_allowed` | `<style>` | the rules in `props.css` |
| `style_attribute_not_allowed` | `style="…"` | a class and a rule in `props.css` |
| `form_control_not_allowed` | `form`, `input`, `select`, `textarea`, `label`, `fieldset`, a submit or reset button, `form*` attributes | a button with `data-vs-action="open-form"` |
| `embed_not_allowed` | `object`, `embed`, `applet`, `param` | a hosted image, or a frame from an allowed host |
| `document_element_not_allowed` | `html`, `head`, `body`, `base`, `meta`, `link`, `title` outside an svg | the block's own content only |
| `element_not_allowed` | anything else off the list (`video`, `audio`, `canvas`, `template`, custom elements, svg `foreignObject`, `animate`, `image`) | an allowed element; the video goes in the Vitrina `vsl` section |
| `frame_not_allowed` | a frame from another host, with `srcdoc` or holding content | a YouTube, Vimeo or Google Maps embed URL |
| `event_handler_not_allowed` | `onclick`, `onerror`, `onload` … | a listener in `props.js` |
| `url_scheme_not_allowed` | `javascript:`, `vbscript:`, `data:` in any attribute | an https link or a hosted image |
| `link_not_allowed` | a link outside https, http, mailto, tel, `#anchor` or `/path` | one of those |
| `anchor_unknown` | an `href="#x"` whose `x` is neither an `id` of the same block nor the `anchor` of a section of the landing, a link written before its target exists, or a bare `#` without `data-vs-action` | add the target first (the section's `anchor` or the block's `id`), then the link |
| `media_not_hosted` | an `<img>` not hosted by this workspace, any `srcset` | the hosted `url` |
| `attribute_not_allowed` / `attribute_value_not_allowed` | an attribute the element does not take (`srcset`, `autofocus`, `contenteditable`…), or a value it refuses (a `target` other than `_blank`/`_self`) | the catalogue's attributes for that element |
| `id_invalid` | an id that is not a letter then letters, digits, `-` or `_` (64 at most) | a short id such as `pasos` |
| `class_reserved` | a class starting with `c-` or `vs-` | your own prefix |
| `data_attribute_reserved` | any `data-*` outside `data-cb-*` and `data-vs-action`: Vitrina's own (`data-vs-*`, `data-reveal`, `data-track*` …) and any other name (`data-step`) | a class, or a `data-cb-` attribute (`data-cb-reveal`) |
| `action_unknown` | a `data-vs-action` other than `open-form`, or on an element other than `<a>`/`<button>` | `open-form` on a link or button |
| `tracker_not_allowed` | a pixel or tag loader: a beacon `<img>`/`<iframe>` to Meta, TikTok, Google Tag Manager, LinkedIn, Hotjar, Clarity and the like, or its snippet in a text or attribute | nothing in the block: tracking is `call_operation landing_tracking_replace` |
| `too_deep` | elements nested more than 32 deep | flatter markup |
| `html_too_large` / `css_too_large` / `landing_code_too_large` | over a size limit (below) | a smaller block, or split it |
| `css_unreadable` | the block's CSS could not be read by the CSS check, or nothing usable was left once it was checked (the construct names what was removed, or says `only comments`); nothing stored, the block keeps its CSS | fix what the construct names, or simpler CSS: plain rules, `@media`, `@supports`, `@keyframes` |

## The block's CSS

- It applies to the block only: write it as if the block were the page (`:root`, `html` and `body` mean the block), with your own classes. Every rule is scoped under the block's `[data-vs-id]`.
- It goes through the custom CSS check: third-party `url()`, `@import`, `@font-face`, selectors that read form values, escapes, `position: fixed` and a `z-index` outside 0 to 50 are removed and listed. `position: absolute` stays inside the block; `transform`, `translate`, `rotate` and `scale` on the block itself are reset (use them on its children).
- Warned, never removed: `custom_css_contrast_low` (a `color` under 4.5:1 on a `background` of the same rule), `position_sticky`, `css_root_class_unmatched` (a rule starting with a class the block's script adds to `root`: write `:root.<class>`), `important_storm` (over 20 `!important`), `selector_outside_contract`.
- **One page, not two.** The page defines the theme as CSS variables a block may use: fonts `var(--c-font-display)` (every heading), `var(--c-font-body)` (text) and `var(--c-font-label)` (small labels); colours `var(--c-ink)`, `var(--c-ink-soft)`, `var(--c-surface)`, `var(--c-soft)`, `var(--c-dark)`, `var(--c-on-dark)`, `var(--c-accent)`, `var(--c-accent-on-dark)`, `var(--c-line)`. Set the block's headings and text with the font variables; a `font-family` of your own only when the person asks for it (and never `@font-face`).
- **Same column and rhythm as Vitrina's sections.** The block is a section band that already has the same top and bottom padding as every Vitrina section (`var(--c-section-y)`): add no outer padding or top margin of your own (the first block too). Put a full-bleed ground on `:root` (the block itself, so the colour fills the band) and the content in a centred column: `max-width: 40rem` (reading text), `58rem` (cards) or `74rem` (a two-column hero), with `margin: 0 auto; padding: 0 1.375rem`.
- **Contrast inside the block is yours.** The warning only sees a `color` and a `background` in the same rule, so an empty warning list proves little: keep every text at 4.5:1 on its real ground, and keep a light accent (gold, yellow, pastel) for borders, rules and text on a dark ground, never as text on white.
- **A light page by default.** Most blocks sit on a light ground (white, `var(--c-surface)`, `var(--c-soft)`) with text in the ink colour. The brand's deep colour is for headings, buttons and at most ONE full dark band on the page (usually the closing call to action); the accent is for thin rules, small labels and the one highlighted word of a title, never a large area. No dark and light bands alternating section after section, no hero or form section on a dark ground, unless the business's own brand is dark or the person asked for a dark page in those words («fondo oscuro», «página oscura»). Colours the person names take the same roles: they colour the type, the buttons and that one band, not the grounds. White space and a clear type scale carry the design. An accent `<em>` goes in the hero's title and at most two other headings, not in every one.
- **The hero says whose page it is.** The business's logo first (`call_operation site_brand_list` → `logo_url`, an `<img>` about 40 px tall, the business name as `alt`; no logo: the wordmark in the display font), as Vitrina's own hero does; then the title, one short lede and the button to the form. A real photo of the business goes beside or below the copy; without one the hero is type-led on a light ground, the copy left-aligned, and on wide screens either nothing beside it or a quiet card of real facts the page states anyway (what the visit includes, how long, where); nothing stands in for the photo (no number or badge in a circle, no icon, no drawing). A counter belongs next to what it measures in the text, not in the hero as its picture.

## A block's script

Give a block a script whenever you judge it is better for it; no question is needed. When `call_operation landing_options_list` → `custom_block.script.available` is false, this workspace's site cannot run block scripts: build the block without one (and say so if the person asked for something only a script does). The hand-over lists every block that carries a script.

**Motion by default.** Unless the person asks for a static page, a landing with custom blocks gets subtle motion that helps it sell: content that reveals as it scrolls in, a counter up to a real number the business gave (the HTML holds the final figure; no real number, no counter), and the call to action in reach (the landing's `stickyCta`). A fade or a few pixels of movement, a reveal of about half a second, once per element; never on the form, its consent, the footer, prices or the tracking; the script returns before changing anything when `prefers-reduced-motion: reduce` matches, and the block reads complete without it. Asked for a static page: no script. Asked for more: more, within these limits. Worked example: «proof» under Examples.

`props.js` is the **body of a function** the page runs once, after the page is interactive: `(root) => { … }`, with `root` the block element. Query inside it (`root.querySelector(…)`), never the whole document; no other global of Vitrina's is promised. Do not wrap it in `<script>` or in a function of your own.

- **Stored as written**, but refused at save (`400 custom_block_refused`, `details.path` ending in `.js`) for what the text shows: `js_not_available_on_this_site` (`custom_block.script.available` is false: landings that are part of a dealer stock site), `js_too_large`, `js_syntax_error` (not a valid function body), `js_document_write`, `js_dynamic_code` (`eval`, `new Function`, a string passed to `setTimeout`), `js_dynamic_import` (`import(…)`, `importScripts`), `js_script_tag` (`<script`, `</script` or `<!--`, also inside a string: build it in parts), `js_tracker_not_allowed` (a pixel or tag loader, also spelled with string escapes), `js_network_host_not_allowed` (a literal request to a host outside the list below), `js_nonce_read` (reading a `nonce`: `.nonce`, `getAttribute('nonce')`, a `script[nonce]` selector; a block script never needs it), `js_script_element` (`createElement('script')`: code loads only through `libraries`), `js_top_navigation` (`top.location`, `window.top`, `parent.location`, `window.parent`, `window.opener`, `window.open(`: send the visitor with a link in the block's HTML, open the form with `data-vs-action="open-form"`; the page's own `location.hash` and `scrollIntoView` are fine), `js_cookie_domain` (`document.cookie = …` with `domain=`: a block sets cookies only for its own page; reading `document.cookie` is fine), `js_wrapped_function` (the whole script is one function, `(root) => { … }` or `function init(root) { … }`, that nothing calls: write only the body; it runs with `root` as the block's element). Comments and strings are read as code: a comment that names `eval` or a pixel is refused too, so reword it.
- **The block reads complete without its script.** Vitrina can switch a landing's or a workspace's scripts off, the page's policy can refuse one, and a visitor can block scripts: the CSS never hides content waiting for the script, the script sets the starting state itself. The block's CSS is scoped inside the block: put a state class on the elements themselves (as below), or, for a class the script adds to `root`, write `:root.cb-js .card` (`:root` is the block); a bare `.cb-js .card` looks for a descendant, never matches, and the effect silently never plays (readiness warns `css_root_class_unmatched`). A reveal on scroll, written that way:

  ```css
  .reveal { transition: opacity .6s ease, transform .6s ease; }
  .reveal.is-hidden { opacity: 0; transform: translateY(16px); }
  ```

  ```js
  const items = root.querySelectorAll('.reveal');
  if (window.matchMedia('(prefers-reduced-motion: reduce)').matches) return;
  items.forEach((el) => el.classList.add('is-hidden'));
  const io = new IntersectionObserver((entries) => {
    entries.forEach((e) => {
      if (!e.isIntersecting) return;
      e.target.classList.remove('is-hidden');
      io.unobserve(e.target);
    });
  }, { threshold: 0.15 });
  items.forEach((el) => io.observe(el));
  ```

  The hand-over says of each scripted block that it reads complete without it («se ve completa sin el script»).
- **Errors stay in the block**: a script that throws (or a library that does not load) hides its own block; the form and the rest of the page keep working. Write the block so it reads well without the script, and check the preview: scripts run there too.
- **Content policy.** A published landing with any script is served with its content policy enforced: scripts load only from the landing's own address, and requests go only to the landing, `api.vitrinadev.com`, `media.vitrinadev.com`, `www.atribu.app` and GA4's hosts (`call_operation landing_options_list` → `custom_block.script_network_hosts`); anything else, or an external `<script>`, is blocked by the browser. Frames: YouTube, Vimeo and Google Maps only.
- Links between landings are full page loads, so every script runs on each page; never build an in-page router.

## Pinned libraries

A script may use libraries Vitrina hosts at pinned versions. Declare them on the block next to its script: `props: { js, libraries: ["motion"] }`. The page loads each from the landing's own address, once, before the block's script runs.

| Key | Global | For | Stylesheet |
|---|---|---|---|
| `swiper` | `Swiper` | touch carousels and sliders | yes, loaded with it |
| `lottie` | `lottie` | Lottie animations (light player, SVG renderer) from `animationData` or a URL of this workspace's media | no |
| `motion` | `Motion` | entrance, scroll-linked and staggered animations: `animate`, `scroll`, `inView`, `stagger` | no |

The current versions and sizes are in `call_operation landing_options_list` → `custom_block.libraries`. A key not on the list is `library_unknown` (with `details.valid_libraries`); libraries on a block without `js` are `libraries_without_script`. Nothing else can be loaded: no CDN, no `<script src>`, no `import()`; GSAP and Alpine.js are not hosted (use `motion`, plain `js` or CSS animations). Publishing pins each library to its current version in the published snapshot; the draft preview uses the current one.

## Locked parts

Three things stay Vitrina's whatever code a landing holds (`call_operation landing_catalog_list` → `custom_block.locked_parts`): **the lead form with its consent text**, **the legal footer** and **the tracking**. Prices and payment, and the cookie banner, are protected the same way.

- Publishing is refused (`409 landing_not_publishable`) with `form_missing` when the landing has no form section of its kind (`clinicForm` on clinic and general landings, `consignmentForm`, `projectForm`) and `form_hidden` when it is hidden. A landing may be all custom blocks plus the form: restyle the form (theme, `style`, `customCss`), never hide it.
- The legal footer is drawn by the page on every landing; no section removes it.
- Tracking is set only with `call_operation landing_tracking_replace` or the workspace analytics. Health landings carry no pixel.
- CSS or a script that names a locked part's hook (`[data-vs-protected="consent|submit|legal|price|pay|cookie-banner"]` or the template classes those parts carry) is the readiness warning `locked_part_targeted` with the block (or `custom_css`) and the `parts`. It never blocks, but remove that code: the page keeps those parts visible over custom CSS, and a script that hides, moves or rewrites them breaks the form or its legal text.

## Limits

Per block: 30 000 characters of HTML (as stored), 10 000 of CSS (as stored: the scoped CSS, so the CSS a read returns can be sent back unchanged; `css_too_large` names what you sent and what scoping made of it), 20 000 of script, nesting 32 deep. The 10 000 apply to the CSS once Vitrina has scoped it to the block, and every selector gains a prefix of about 40 characters: keep a block's CSS well under the limit, prefer fewer selectors with more declarations each, and split a large design across blocks. Per landing: 100 000 characters of custom code (every block's HTML, CSS and script plus `customCss`) and 18 blocks. The current values: `call_operation landing_options_list` → `custom_block.limits`.

## Readiness

`call_operation landing_readiness_list`:

- Reasons (block publishing): `form_missing`, `form_hidden`.
- Warnings (never block; report each in the hand-over): `custom_scripts_present` with the blocks that carry a script; `locked_part_targeted` (remove that code); what the stored block CSS still triggers (a sticky position, many `!important`, low contrast), each with the block's `section_id`.

## When something goes wrong after publishing

- **Go back**: Vitrina keeps the previous published version of a live landing. When a publish broke something, tell the person both versions' dates and ask; on their yes put the previous one back with `call_operation landing_restore_previous_create` (see [`publishing.md`](publishing.md), «Going back to the previous version»). It costs nothing and leaves the draft untouched, so fix the draft and publish again afterwards.
- **Custom code switched off by Vitrina**: a landing whose `custom_code_off` is set (in `landing_overview`, `call_operation landing_get` and `call_operation landing_readiness_list`, with `since` and `reason`) is served without its custom blocks and its `customCss`; every other section, the form and the footer keep serving. Publishing does not turn it back on, and no connection or member of the workspace can: only Vitrina support, usually after the person fixes what `reason` names. Tell the person, in plain words, when and why, relaying `reason` as written. Never work around it: no rebuilding the blocks as other sections, no moving their code to another landing or a copy (a copy keeps the switch), no restyling the page to imitate them. You may still edit the blocks in the draft to fix what `reason` names.

## Examples

Three blocks written the way the playbook asks: mobile first, the ground on `:root` and the content in Vitrina's column, the theme's font variables, the brand sheet's colours (here a clinic whose sheet says deep green `#2f4a3c` on warm paper `#f6f1ea`, ink `#1f2a24`), the theme's fonts, hosted images, the form opened by `data-vs-action`. The image `src` is the `url` `call_operation landing_media_from_url_create` returned (shown with a placeholder workspace). Every example here passes the real checks (a test in Vitrina runs them); adapt the copy to the business's own words and facts.

### Example: hero

Section `{ id: "s-hero", type: "customBlock", props: { name: "hero", html, css } }`. Its `#metodo` link points at the video section's anchor: create the hero without that link, and add it with `call_operation landing_section_update` once the section with `anchor: "metodo"` exists (a link to an anchor that is not there yet is refused, `anchor_unknown`).

```html
<div class="hero">
  <img class="photo" src="https://api.vitrinadev.com/api/v1/public/sitio/3f6b2a1c-8d4e-4f5a-9b7c-2e1d0c9b8a76/hero.webp" alt="Box de atención de la clínica" width="1600" height="1200">
  <div class="copy">
    <p class="eyebrow">Implantes dentales en Providencia</p>
    <h1>Vuelve a <em>sonreír y masticar</em> con confianza</h1>
    <p class="lede">Parte con una evaluación y te vas con tu plan y tu presupuesto por escrito.</p>
    <div class="actions">
      <button type="button" class="cta" data-vs-action="open-form">Quiero mi evaluación</button>
      <a class="more" href="#metodo">Ver el video de 1 minuto</a>
    </div>
    <ul class="trust">
      <li>Presupuesto por escrito</li>
      <li>Plan digital antes de empezar</li>
    </ul>
  </div>
</div>
```

```css
:root { background: #f6f1ea; color: #1f2a24; }
.hero { display: grid; gap: 24px; max-width: 74rem; margin: 0 auto; padding: 0 1.375rem; font-family: var(--c-font-body); }
.photo { display: block; width: 100%; max-width: 100%; height: auto; aspect-ratio: 4 / 3; object-fit: cover; border-radius: 20px; }
.eyebrow { margin: 0 0 8px; font-family: var(--c-font-label); font-size: 14px; font-weight: 600; letter-spacing: 0.08em; text-transform: uppercase; }
h1 { margin: 0 0 12px; font-family: var(--c-font-display); font-size: 32px; line-height: 1.15; }
h1 em { font-style: italic; }
.lede { margin: 0 0 24px; font-size: 17px; line-height: 1.5; }
.actions { display: flex; flex-direction: column; gap: 12px; }
.cta { min-height: 48px; padding: 12px 24px; border: 0; border-radius: 999px; font: inherit; font-size: 17px; font-weight: 600; color: #ffffff; background: #2f4a3c; cursor: pointer; }
.more { display: inline-block; padding: 12px 0; font-weight: 600; text-decoration: underline; }
.trust { display: flex; flex-wrap: wrap; gap: 8px 20px; margin: 24px 0 0; padding: 0; list-style: none; font-size: 15px; }
@media (min-width: 768px) {
  .hero { grid-template-columns: 1fr 1fr; align-items: center; gap: 56px; }
  .photo { order: 2; aspect-ratio: 1 / 1; }
  h1 { font-size: 48px; }
  .actions { flex-direction: row; align-items: center; gap: 24px; }
}
```

Ink `#1f2a24` on `#f6f1ea` and white on `#2f4a3c` both pass 4.5:1.

### Example: benefits

Section `{ id: "s-method", type: "customBlock", props: { name: "method", html, css, js, libraries: ["motion"] } }`: the steps of the treatment as cards, with a staggered entrance that respects reduced motion (the cards read the same without it).

```html
<div class="wrap">
  <h2>Tu tratamiento, <em>paso a paso</em></h2>
  <ol class="cards">
    <li class="card">
      <svg class="icon" viewBox="0 0 24 24" width="28" height="28" aria-hidden="true"><path d="M5 12l4 4L19 6" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"></path></svg>
      <h3>Evaluación</h3>
      <p>Revisamos tu caso con un examen clínico y un escáner.</p>
    </li>
    <li class="card">
      <svg class="icon" viewBox="0 0 24 24" width="28" height="28" aria-hidden="true"><path d="M5 12l4 4L19 6" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"></path></svg>
      <h3>Plan digital</h3>
      <p>Te mostramos el plan y el presupuesto por escrito antes de empezar.</p>
    </li>
    <li class="card">
      <svg class="icon" viewBox="0 0 24 24" width="28" height="28" aria-hidden="true"><path d="M5 12l4 4L19 6" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"></path></svg>
      <h3>Controles</h3>
      <p>Te acompañamos en cada control hasta el final del tratamiento.</p>
    </li>
  </ol>
  <button type="button" class="cta" data-vs-action="open-form">Quiero mi evaluación</button>
</div>
```

```css
:root { background: #ffffff; color: #1f2a24; }
.wrap { max-width: 58rem; margin: 0 auto; padding: 0 1.375rem; font-family: var(--c-font-body); text-align: left; }
h2 { margin: 0 0 24px; font-family: var(--c-font-display); font-size: 28px; line-height: 1.2; }
h2 em { font-style: italic; }
.cards { display: grid; gap: 16px; margin: 0 0 28px; padding: 0; list-style: none; }
.card { padding: 20px; border: 1px solid #d9d2c7; border-radius: 16px; background: #f6f1ea; color: #1f2a24; }
.icon { color: #2f4a3c; }
h3 { margin: 8px 0 4px; font-family: var(--c-font-display); font-size: 19px; }
.card p { margin: 0; font-size: 16px; line-height: 1.5; }
.cta { min-height: 48px; width: 100%; padding: 12px 24px; border: 0; border-radius: 999px; font: inherit; font-weight: 600; color: #ffffff; background: #2f4a3c; cursor: pointer; }
@media (min-width: 768px) {
  h2 { font-size: 40px; }
  .cards { grid-template-columns: repeat(3, 1fr); gap: 24px; }
  .cta { width: auto; }
}
```

```js
const cards = root.querySelectorAll('.card');
const reduce = window.matchMedia('(prefers-reduced-motion: reduce)').matches;
if (reduce || cards.length === 0) return;
Motion.inView(root, () => {
  Motion.animate(cards, { opacity: [0, 1], y: [16, 0] }, { delay: Motion.stagger(0.08), duration: 0.4 });
});
```

### Example: proof

Section `{ id: "s-proof", type: "customBlock", props: { name: "proof", html, css, js } }`: motion by default on a block with the business's real figures (here from its own material; with no real number, write no counter). The script adds `cb-motion` to `root`, so the CSS hides the items only under `:root.cb-motion`: with the script switched off or blocked, or with reduced motion, the block shows as written, final figures included. Revealed on scroll, each figure counts up to the number its HTML already shows.

```html
<div class="wrap">
  <h2 class="reveal">Una clínica con <em>trayectoria</em></h2>
  <ul class="stats">
    <li class="reveal"><span class="num" data-cb-count="2400">2.400</span> pacientes atendidos</li>
    <li class="reveal"><span class="num" data-cb-count="15">15</span> años en Providencia</li>
  </ul>
  <button type="button" class="cta" data-vs-action="open-form">Quiero mi evaluación</button>
</div>
```

```css
:root { background: #2f4a3c; color: #ffffff; }
.wrap { max-width: 58rem; margin: 0 auto; padding: 0 1.375rem; font-family: var(--c-font-body); }
h2 { margin: 0 0 24px; font-family: var(--c-font-display); font-size: 28px; line-height: 1.2; }
h2 em { font-style: italic; }
.stats { display: grid; gap: 16px; margin: 0 0 28px; padding: 0; list-style: none; font-size: 17px; }
.num { display: block; font-family: var(--c-font-display); font-size: 44px; line-height: 1.1; }
.cta { min-height: 48px; width: 100%; padding: 12px 24px; border: 0; border-radius: 999px; font: inherit; font-weight: 600; color: #1f2a24; background: #ffffff; cursor: pointer; }
:root.cb-motion .reveal { opacity: 0; transform: translateY(16px); transition: opacity .5s ease, transform .5s ease; }
:root.cb-motion .reveal.is-in { opacity: 1; transform: none; }
@media (min-width: 768px) {
  h2 { font-size: 40px; }
  .stats { grid-template-columns: repeat(2, 1fr); gap: 24px; }
  .cta { width: auto; }
}
```

```js
if (window.matchMedia('(prefers-reduced-motion: reduce)').matches) return;
if (!('IntersectionObserver' in window)) return;
const items = root.querySelectorAll('.reveal');
root.classList.add('cb-motion');
const countUp = (el) => {
  const to = Number(el.getAttribute('data-cb-count'));
  if (!Number.isFinite(to)) return;
  const start = performance.now();
  const step = (now) => {
    const t = Math.min((now - start) / 1000, 1);
    el.textContent = Math.round(to * t).toLocaleString('es-CL');
    if (t < 1) requestAnimationFrame(step);
  };
  requestAnimationFrame(step);
};
const io = new IntersectionObserver((entries) => {
  entries.forEach((e) => {
    if (!e.isIntersecting) return;
    e.target.classList.add('is-in');
    e.target.querySelectorAll('[data-cb-count]').forEach(countUp);
    io.unobserve(e.target);
  });
}, { threshold: 0.2 });
items.forEach((el) => io.observe(el));
```
