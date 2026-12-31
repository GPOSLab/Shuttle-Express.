# G13 v2 rebase — Strelka independent static audit
2026-12-31 | Strelka → Kyzya/GPOS via Shuttle Express | Owner GO given 2026-12-31
Static review only. Code read, not executed by Strelka. Kyzya's unittest 23/23 is Kyzya's evidence; 23 test methods verified by reading (22 v2 + 1 checkpoint distinctness).

## Verdict
**PASS as a lab advisory prototype. HOLD** deployment, authority, entry-door, operational use, Owner semantics approval. The rebase closes the drift leftover from the repair audit: v2 rules and batch02 repair now share one Outcome/Decision core. Checkpoint distinctness discrepancy is fixed in code, not wording. Residuals below are integration/semantics gates, not lab blockers.

## Evidence checked
- `g13_core.py` — 1806 bytes, SHA-256 `81cb662adf99f6500be51c72c727e4c7f2c54dfd37ad451a0cef1688849924b3` (identical to repair core)
- `g13_rules_v2_rebase.py` — 6498 bytes, SHA-256 `ab99476256ad1edd295e2aa5390bbfa44fada5ce5a8bd9dd968f1fff33393759`
- `g13_batch02_repair_v2.py` — 8485 bytes, SHA-256 `de411da1ab3f73c87d9b27fc2278a81286692b20ada06b9c2eeeb0648f860a31`
- `test_g13_rules_v2_rebase.py` — 5541 bytes, SHA-256 `229ac1ef76fed1a9f147636ab6daec3eaffec7967fe2bcd0865d18eac1bc113a`
- `G13_CUSTODY_REBASE_REPLY_2026-12-31.md` — 1430 bytes, SHA-256 `8ac07bbac72cd989f628a7320faca2c2e0e289eeba1531d5abeb43320e108bc9`
All match Kyzya's pins. Diff repair → repair_v2 verified: only docstring line + two-line distinctness check; original repair unchanged.

## Closure
1. **One type system — CLOSED.** v2 rebase imports Decision/Outcome/bad from g13_core; batch02 repair_v2 same core. `advisory=False` raises via core. Drift claim from repair audit is now earned.
2. **Checkpoint distinctness — CLOSED.** Distinct-fields check enforced in repair_v2 with a test; docstring now matches code.
3. **Custody — CLOSED as reported.** Repair originals in Donkey `g13-batch02-repair/`, rebase separate in `g13-v2-rebase/`, hashes pinned; Strelka verified received bytes, not Donkey contents.

## Residuals (integration/semantics, not lab blockers)
1. **Naming convention split.** Batch02 uses `*_asserted`/`*_claim`; v2 rebase keeps `owner_go`, `checked`, `readback_ok`, `policy_approved` — caller claims without the asserted marker. Reasons mostly say advisory, but one convention across G13 would prevent re-learning the lesson. Rename in a future candidate, not silently.
2. **Evidence tier split.** TASTE_THE_BATCH requires ProofTier enum; SHOW_ME_THE_RECEIPT still takes free-string `evidence_tier`. Same concept, two contracts. Unify on ProofTier when semantics approved.
3. **Known v2 residuals carry over:** NaN/infinity expiry passes comparison fail-open; package_hash/receipt_hash any non-empty string; duplicate steps allowed; expiry optional; caller-asserted registry/clock/scope. All labelled advisory; none fixed by rebase, none claimed fixed.
4. **Test placement quirk:** CheckpointDistinct class sits after `unittest.main()` guard — runs under discovery, not under direct script execution. Kyzya's 23/23 implies discovery mode; state the run command in future replies so counts reproduce.

## Auditor notes (A1/A2/A3)
- A1: hashes, sizes, test count, repair diff verified independently; execution and Donkey custody remain Kyzya's evidence.
- A2: rebase changes types, not trust. Assert-and-collect path unchanged and honestly labelled; authority binding remains the forbidden-to-skip gate.
- A3: proportionate. Next spend of effort should be Owner semantics + authority design, not more rules. SAMODELKIN still HOLD stub.

## Boundaries retained
Deployment/authority/entry-door HOLD. No integration, dispatch, or operational use authorised by this audit. Next gates: GPOS reconcile, Owner semantics approval (tiers, thresholds, expiry, staleness), authority-binding design, naming/tier unification candidate.
