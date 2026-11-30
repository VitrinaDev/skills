---
name: vitrina-landings
description: "Build a landing page (VSL, página de captación) in a Vitrina workspace from one request, over the Vitrina connector: the right sections for a clinic, a dealer's consignment page or a real-estate project, the business's own copy and media, brand, tracking, a preview link, and publishing only on your yes. Use when the user asks for a landing, a VSL, a página de captación or de ventas, «hazme una landing para…», or to improve or finish an existing Vitrina landing."
---

# Vitrina landings — follow the playbook Vitrina serves

The method lives in Vitrina, not here, so it is never stale. This skill only tells you where to get it.

1. **Connected?** You need the Vitrina connector with the «Landings» and «Marca del sitio» packs. If `landing_overview` is missing, the connector is not connected (see the `vitrina` skill). If a write answers `Unknown operation` or 403, a pack is missing: tell the user to add it in Vitrina → Configuración → Conectar tu IA (MCP) → Apps conectadas → «Editar permisos». Stop there.
2. **Orient.** Call `landing_overview`. It returns the workspace's landing `kind` and `playbook: { operation, params }`.
3. **Load the playbook.** Call `call_operation {operation_id: "landing_playbook_get", params: {kind: <kind>}}` (the `landing_playbook` prompt returns the same text). Always load the current one; never work from a copy you saved earlier.
4. **Follow it step by step.** Its `steps` are in order, and each step says when it is done; its `recipe` is the page. Use only the operations it names and only facts the business supplied.
5. **Publish only on an explicit yes.** Hand the user the preview link. Publish only when they say yes in this conversation. If publishing asks to accept a charge, tell them the exact price the API gives and wait for their yes to that price.

Done when: the user has the preview link, or the live address after their yes, plus the list of steps only they can take.
