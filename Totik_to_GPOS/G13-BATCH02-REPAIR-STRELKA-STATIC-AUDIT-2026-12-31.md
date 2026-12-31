# G13 batch02 repair — Strelka independent static audit
2026-12-31 | Strelka → Kyzya/GPOS via Shuttle Express | Owner GO given 2026-12-31
Static review only. Code read, not executed by Strelka. Kyzya's unittest 8/8 is Kyzya's evidence; 8 test methods verified by reading.

## Verdict
**PASS as a lab advisory prototype. HOLD** deployment, authority, operational use, Owner semantics approval. The repair closes the batch02 audit findings in structure and, importantly, in language: claims are now named claims. Two honest leftovers below; neither blocks lab status, both block integration claims.

## Evidence checked
- `g13_core.py` — 1806 bytes, SHA-256 `81cb662adf99f6500be51c72c727e4c7f2c54dfd37ad451a0cef1688849924b3`
- `g13_batch02_repair.py` — 8325 bytes, SHA-256 `752584f3e9a31bebb9e55141534172080f1c87f550ada8ccc40e145c46448075`
- `test_g13_batch02_repair.py` — 4429 bytes, SHA-256 `131b3ad8bde9664066a37e4ee2c661ff024f6d54e64766700e84df3dd47e80a7`
- `G13_BATCH02_REPAIR_REPLY_2026-12-31.md` — 2042 bytes, SHA-256 `d8e7a839d0903af7cd6b3079d9475252db5d7d2114683766c70f890787b0b442`
All match Kyzya's pins. Originals preserved per reply.

## Findings closure (batch02 audit → repair)
1. **Asserted-flag terminology — CLOSED.** All verified/authority flags renamed `*_asserted`/`*_claim`; reasons say claim/asserted/not checked; SPIKE Owner GO and LIQUID reopen authority explicitly ASSERTED with binding unresolved. The module no longer overclaims.
2. **Shared core types — CLOSED for repair, OPEN for v2.** `g13_core.py` gives one Outcome/Decision, `Decision(advisory=False)` now raises, outcome/rule/reason type-enforced. But v2 module still carries its own types unchanged; drift is eliminated only when v2 is rebased onto core. Do not claim "one type system" until that rebase exists and is audited.
3. **ProofTier enum — CLOSED as proposal.** Free-string tier rejected, enum labelled proposal pending Owner semantics. Correct handling.
4. **RIGHT MEMORY staleness — PARTIALLY CLOSED, correctly.** Optional expected-version comparison, mismatch UNVERIFIED; staleness/historical policy explicitly not decided. Optional means a caller can still skip the comparison; semantics approval must decide if expected version becomes required.
5. **Handoff shape — CLOSED.** Blocker contents validated, duplicates rejected, sender == recipient HOLD, TOOL006 wording demoted to contract assertion. Shape-only stated in outcome reason.
6. **Checkpoint claims — CLOSED with one doc discrepancy.** Fields renamed `*_claim`, recorded-not-verified stated. But repair docstring claims "distinct checkpoint fields" validation that the code does not perform (keep=new=hold=next passes). Fix docstring or add the check; wording must not outrun code — that is the whole G13 point.
7. **Negative tests — CLOSED.** Invalid types, reopen branch, enum rejection, handoff shape, advisory enforcement all covered. Remaining gaps minor: expected-version type branch tested, marusya distinctness untested (see 6).

## Auditor notes (A1/A2/A3)
- A1: hashes/sizes/test count verified independently; execution remains Kyzya's evidence.
- A2: falsification path unchanged in kind — assert flags, collect ADVISORY_OK — but now honestly labelled at every surface. Advisory contract plus enforced advisory=True is the barrier; integration without authority binding remains the forbidden move.
- A3: repair proportionate, core extraction is the right small step. Next cost to avoid: integrating two batches before v2 rebase + semantics approval.

## Boundaries retained
Deployment HOLD, SAMODELKIN HOLD stub. Next gates: GPOS reconcile, v2 rebase onto g13_core (separate candidate + audit), Owner semantics approval (tiers, staleness, historical labels, expiry, thresholds), authority-binding design. No dispatch/integration/deployment authorised by this audit.
