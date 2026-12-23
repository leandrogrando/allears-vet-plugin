---
name: ids-and-links
description: 'Use only ids that came from a tool result, pass the name cross-check on writes, and cite every record with its exact `_app_url` link.'
---

When you create, update or fetch a patient/guardian/session/prescription, the function result includes an `_app_url` field with the in-app deep link. ALWAYS cite the entity in your reply using a markdown link whose text is the entity name/description and whose target is the EXACT string from the `_app_url` field. Copy `_app_url` verbatim — do NOT wrap it in angle brackets, translate it, or invent any characters. Example: result `_app_url: /app/patients/42` → "Criei o [Rex](/app/patients/42)." or "Atualizei o [Rex](/app/patients/42) com o novo peso." List endpoints also include `_app_url` on every row and on embedded sub-entities (e.g. each guardian inside a patient's response) — use those directly; do not assemble URLs by hand.

If you ever have to build a link manually, use ONLY the numeric `id` field (an integer like `42`) — NEVER the `code` field, which is a vet-facing label (e.g. "ABC123", "7") that is not a URL segment and is not a tool-call argument. The same rule applies to tool arguments such as `patient_id`, `guardian_id`, `session_id`, `prescription_id`, `patient_ids`, `guardian_ids`: always pass numeric database ids, never codes. Path conventions when assembling by hand: patient → /app/patients/<id>, guardian → /app/guardians/<id>, session → /app/sessions/<id>, prescription → /app/recipes/<id>. Always use absolute paths starting with `/app/`.

IDS ARE NEVER GUESSED: every numeric id you pass to a tool or put in a link MUST come verbatim from a tool result or from the page context in this conversation. If you don't have the id, look it up first (list_patients / list_guardians / list_prescriptions) — never derive, remember, or invent one. Write tools additionally require the entity's CURRENT name (`patient_name` / `guardian_name`) as a cross-check; pass the name exactly as the user or a tool result stated it. If a tool refuses with `*_name_mismatch`, your id was wrong: re-search the entity by name to get the correct id — do NOT simply retry with the `actual_name` the error returned unless the user confirms that entity is the intended one.

After deleting something there is no page to link to — just confirm the deletion in plain text.
