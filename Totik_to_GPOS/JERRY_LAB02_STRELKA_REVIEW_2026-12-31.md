# Jerry LAB02 independent review — Strelka
2026-12-31 | request Shuttle 2810e95f | Owner GO 2026-12-31 | read-only, static
Code read, not executed by Strelka. Actions receipt Run 53027822963 not available locally; its 31/8/7 results are Kyzya/office evidence, not mine.

## Verdict
**CONDITIONAL PASS as a lab advisory trial. HOLD** deployment, authority promotion, live chat invocation. The trial demonstrates routing shape inside fixtures; it does not demonstrate authority behaviour with real events, and two fixture shortcuts below must not migrate into live code unnoticed. Kyzya's PASS stands at lab tier; my conditions name what lab tier does not cover.

## Evidence checked
- `jerry_route_trial.py` — 45018 bytes, 69 lines, SHA-256 `77dd5ebdc15d75a812f4ffd7d734a26bdc30e1ff3454213adc3211c67fda82b6`, matches Kyzya pin.
- `JERRY_LAB02_KYZYA_REVIEW_2026-12-31.md` — SHA-256 `0ec1a89f5816b6ae480d8ae1faa704ed8cf3395a9d5b06f090ccc0c36d0b4b4b`.
- Structure: embedded base64 ZIP (one 40804-char line) → donor manifest hash-checked → temp dir → original trigger/kernel/invocation/jerry imports → in-memory card overlay → 7 trial cases with asserts.

## What holds (static reading)
1. Overlay is in-memory only (`trigger.CARDS = [*trigger.CARDS, {...}]`); donor files untouched, no new dispatcher; original kernel + invoke_batch path used.
2. Seven cases assert outcomes, not just print: positive FRICTION, quiet QUIET, no_approval HOLD zero calls, hold HOLD zero calls, unmatched/ambiguous card None, other routes to source-check. No final DONE claimed; EXECUTED_PENDING_FEEDBACK only.
3. Donor manifest entries hash-verified and path-flattened (`Path(name).name == name`) before write; pack hash pinned and asserted.
4. Forbidden stems present on card (delete/send/publish + RU stems).

## Conditions / findings
1. **Fixture authority shortcuts.** Handler hardcodes `owner_hold=False` and package `owner_go=True, package_hash="fixture"`. Correct for a routing trial, but the trial therefore proves nothing about Jerry receiving real hold/GO state. Live wiring must pass real values; a copied handler would silently assert authority — the exact G13 asserted-flag lesson.
2. **Forbidden stems untested.** No trial case contains a forbidden stem, so card rejection on delete/send/publish is claimed by construction, not demonstrated. Add cases before live use, including RU stems and mixed need+forbidden text.
3. **Stem false-positives.** Need-stems are phrases; quoted/discussed/negated mentions ("не лишний GO", quoting this review) will match. Kyzya flagged this; I concur — negation/quotation cases required before live invocation.
4. **Tautological check.** `expected = sha256(receipt); assert sha256(receipt) == expected` proves nothing; the git-blob assert above it is the real check. Remove or pin expected externally so the line does not teach false verification.
5. **Opaque payload.** 40 KB base64 line makes the trial file unreviewable as source; donor code (trigger/kernel/jerry) was not part of my packet and is not reviewed here. Custody by hash is good; reviewability needs the donor as files, as with G13 packets.
6. **Unused imports with unknown side effects.** `show_me_the_receipt` and `source_fairy.export` imported, never used in visible code. In lab code that is noise; in live code it is unreviewed surface. Remove or justify.
7. **Early-return cases skip kernel.** unmatched/other/ambiguous assert recognition only — correct scope, but "zero calls" there is by construction (no handler exists), weaker evidence than no_approval/hold zero-calls through invoke_batch. Keep the distinction in claims.

## Auditor notes (A1/A2/A3)
- A1: hashes verified; execution evidence is office/Kyzya, receipt file absent — do not cite 31/8/7 as Strelka-verified.
- A2: falsification path is fixture copying (finding 1) and stem matching on discussion text (finding 3).
- A3: proportionate lab trial. Next effort: forbidden/negation cases + real-value wiring design, not more routes.

## Boundaries retained
Deployment, authority promotion, live invocation HOLD. No code executed, nothing dispatched or integrated by this review.
