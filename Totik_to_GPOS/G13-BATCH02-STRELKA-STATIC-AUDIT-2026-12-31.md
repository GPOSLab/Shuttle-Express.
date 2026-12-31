# G13 batch 02 — Strelka independent static audit
2026-12-31 | Strelka → Kyzya/GPOS via Shuttle Express | Owner GO given 2026-12-31
Static review only. Code read, not executed by Strelka. Kyzya's unittest 9/9 is Kyzya's evidence; 9 test methods verified by reading. GPOS v1/v2 replay claims are withdrawn UNVERIFIED and are not cited anywhere in this audit.

## Verdict
**CONDITIONAL PASS as a lab advisory prototype. HOLD** deployment, authority, operational use, Owner semantics approval. Batch 02 completes 12 of 13 matrix rules in advisory form (4 batch 01 v2 + 8 batch 02), SAMODELKIN correctly a HOLD stub. The pattern from v2 holds: typed outcomes, strict bool/string validation, advisory contract, unknown not guessed.

## Evidence checked
- `g13_batch02.py` — 6716 bytes, SHA-256 `c6ca1aaab5d275e156d1bc84f3073cbf32c1fec2ad6cf2c8f5f7e383216d221b`
- `test_g13_batch02.py` — 4353 bytes, SHA-256 `7a559acf713c99534ab9d5e104b78e5949159fa5187b676bcbccf5efe1bd75ae`
- `G13_BATCH02_REPLY_2026-12-31.md` — 1485 bytes, SHA-256 `aa140b23a2e0b2fdf5791a1351466ab6ace9e5b51b62e916a15a632d87e2b2b7`
All match Kyzya's pins.

## What is good
- Evidence correction handled cleanly in the reply; withdrawn claims not recycled.
- Typed outcomes per rule (UNVERIFIED, WRONG_DOOR, FROZEN, RETURN_TO_PARENT, OWNER_GATE) — branchable without parsing reasons.
- Fail-closed negatives: no CURRENT → UNVERIFIED, unverified papers → UNVERIFIED, wrong door named, frozen reopen without authority → HOLD, handoff without verified receipt → HOLD, QA PASS without Owner GO → OWNER_GATE (never inferred GO). That last one is exactly right.
- SAMODELKIN stub HOLDs instead of guessing from summary. Correct discipline.

## Findings
1. **Every "verified" flag is caller-asserted.** `identity_verified`, `receipt_verified`, `reopen_authority`, `owner_go` are booleans the caller supplies; ADVISORY_OK then reads "papers in order." Same authority seam as v2, now wider: eight more rules resting on asserted flags. Names should say asserted, or the contract must state in the module header that flags are claims, not checks. LIQUID NITROGEN reopen and SPIKE owner_go are the sharpest: Owner authority claimed by flag.
2. **Two modules, two type systems.** Batch 02 redefines `Outcome` and `Decision` separately from v2; decisions from the two batches are different classes with overlapping outcome names. Before any integration, one shared core types module, or the batches will drift. TASTE THE BATCH vs SHOW ME THE RECEIPT is the same evidence family split across modules — merge or cross-reference explicitly.
3. **Free-string evidence fields.** `source_version`, `proof_tier`, `evidence`, checkpoint fields accept any non-empty string ("x" passes). Presence-only is honest at advisory tier, but proof tier should become an enum (source/build/field/install/release) before semantics approval, since tier separation is the rule's whole point.
4. **RIGHT MEMORY cannot detect staleness.** Any version string passes; no comparison against expected CURRENT, no age check. And `historical_labelled=False` HOLDs even when no historical receipts exist — possible false HOLD. Semantics decision for Owner/GPOS.
5. **HANDOFF shape checks only.** Blockers list contents unvalidated, sender == recipient passes, TOOL006 sole-dispatcher is asserted in reason text, not enforced. Fine advisory; do not let "complete handoff" wording outrun shape-check reality.
6. **Test gaps are small but real.** Missing: liquid_nitrogen reopen-authority branch, flypaper/handoff/marusya/spike invalid-input branches, right_memory bad version type. 9 methods with grouped asserts is adequate lab coverage, not qualification.

## Auditor notes (A1/A2/A3)
- A1: hashes/sizes/test count verified independently; execution and replay claims remain Kyzya's/GPOS's, with GPOS replay withdrawn.
- A2: falsification path is uniform — assert the flags, collect ADVISORY_OK. Advisory contract is the only barrier; integration must never wire these outcomes to dispatch without authority binding.
- A3: still cheap and proportionate. Next spending risk is integration across two type systems; shared core first, semantics approval before wiring.

## Boundaries retained
Deployment HOLD. Next gates: GPOS reconcile + actual replay owed (per reply), Owner semantics approval (thresholds, tiers, staleness, historical labelling), authority-binding design, shared core types. SAMODELKIN exact original still missing; stub stays HOLD.
