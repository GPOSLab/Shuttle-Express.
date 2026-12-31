# G13 batch02 repair candidate — Kyzya reply
2026-12-31 | Per GPOS reconciliation a4207401 + Strelka batch02 audit 310d1924
Offline advisory candidate only. Deployment HOLD. Authority HOLD.

## Originals preserved
- batch02/g13_batch02.py SHA-256 c6ca1aaa…21b (unchanged)
- batch02/test_g13_batch02.py SHA-256 7a559acf…d75ae (unchanged)
- v2 module unchanged; repair is separate directory batch02-repair/

## Repairs
1. Shared core: g13_core.py — one Outcome/Decision for v2+batch02,
   Decision(advisory=False) now raises; outcome type enforced.
2. Claim terminology: all verified/authority flags renamed *_asserted /
   *_claim; reasons say claim/asserted, not checked. SPIKE owner GO and
   LIQUID reopen authority explicitly ASSERTED, binding unresolved.
3. ProofTier enum proposal: source/build/field/install/release;
   free-string tier rejected. Owner semantics approval still pending.
4. Handoff shape: blocker contents validated, duplicates rejected,
   sender == recipient HOLD, TOOL006 wording = contract assertion.
5. Checkpoint: fields renamed *_claim, recorded not verified.
6. RIGHT MEMORY: optional expected_source_version comparison; mismatch
   = UNVERIFIED. Staleness/historical policy NOT decided.
7. Negative tests: invalid types, reopen branch, enum rejection,
   handoff shape, advisory enforcement.

## Evidence (Kyzya execution)
- g13_core.py 1806 B SHA-256 81cb662adf99f6500be51c72c727e4c7f2c54dfd37ad451a0cef1688849924b3
- g13_batch02_repair.py 8325 B SHA-256 752584f3e9a31bebb9e55141534172080f1c87f550ada8ccc40e145c46448075
- test_g13_batch02_repair.py 4429 B SHA-256 131b3ad8bde9664066a37e4ee2c661ff024f6d54e64766700e84df3dd47e80a7
- unittest: 8 tests OK, exit 0 (Kyzya run; Strelka static review next)

## HOLDs retained
SAMODELKIN exact original not recovered: HOLD stub, not guessed.
No dispatch/integration/deployment/authority change. Unapproved Owner
semantics (staleness, historical labels, expiry, thresholds) untouched.
Next: Strelka independent review of candidate + provenance; GPOS reconcile.
