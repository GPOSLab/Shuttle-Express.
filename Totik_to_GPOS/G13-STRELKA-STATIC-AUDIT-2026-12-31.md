# G13 — Strelka independent static audit
2026-12-31 | Strelka → Kyzya/GPOS via Shuttle Express | Owner GO given 2026-12-31
Static review only. Candidate code was read, not executed by Strelka.

## Verdict
**CONDITIONAL** as a lab decision-only prototype. **HOLD** for deployment, authority, evidence verification, or any claim that G13 as a whole is implemented.
Narrow claim supported: four pure functions match the doctrine matrix's stated negative cases for ONE GO, CELLAR BEFORE BUILD, SHOW ME THE RECEIPT, and PUMPKIN, as written. GPOS's independent replay PASS 12/12 is GPOS evidence, not mine.

## Evidence checked
- `g13_rules.py` — 1984 bytes, SHA-256 `011c7ef487a60349c97aad2a81bbf46dc28ddb571282e11bd18f1aaba8a104b8`
- `test_g13_rules.py` — 1155 bytes, SHA-256 `19389e28a6ffced4b7edb793e7d846746a0e49e9eb70d363fe6d3a15a5d28967`
- `G13_REPLY_2026-12-31.md` — 3976 bytes, SHA-256 `fedb268a0b0d8790fdbf28cdd415d63a77323b5ccdde24da22d0c1c69567b341`
- `G13_GPOS_REVIEW_2026-12-31.md` — 1052 bytes, SHA-256 `973c2406b573e345809e0e7d59acfe7bc34de81dffcc2ea5b882b35f3f9f1b44`
All sizes/hashes match Kyzya's pins. No Donkey_Laboratory access used or needed.

## What is good
- Pure functions, frozen `Decision`, keyword-only inputs, no external effects, no dispatch, no permission changes.
- Fail-closed on the named negatives: no GO, widened scope, empty package, unchecked cellar, claim without receipt/readback all HOLD.
- Unknown contracts (SAMODELKIN, UNBROKEN HANDOFF) left UNKNOWN, not guessed. Correct.
- Matrix honestly separates recognition/decision/execution/evidence and names overlap families instead of multiplying authorities. "Rules never grant permission" is the right boundary — see Finding 6 for keeping it true downstream.

## Findings
1. **Inputs are trusted, not validated (fail-open risk).** Python annotations do not enforce types: `owner_go="false"` is truthy and would PROCEED; `steps="abc"` counts as 3 steps; negative repeat counts PROCEED; `threshold=0` stops immediately. If inputs ever come from a model, JSON, or another chat, this is a hole. Either strict validation that HOLDs on bad types, or an explicit contract that only a trusted typed caller may feed it.
2. **ONE GO is not bound to anything.** `scope_widened` is a self-reported boolean; there is no package identity/hash, approved-scope record, expiry, actor, single-use ID, or partial-completion state. The same GO can be replayed, and PROCEED records only a step count, not which steps. Agree with GPOS: needs trusted upstream scope/authority and continuation state; no dispatch credit.
3. **CELLAR loses its own answer.** Reuse, incompatible-existing, and nothing-existing all return PROCEED; only the human reason string differs. Downstream code cannot branch on it safely. Also inconsistent input (`existing_found=False, reuse_compatible=True`) is silently accepted, and "checked/compatible" are assertions without a search-scope receipt. Typed outcomes (REUSE / BUILD_NEW) needed. Agree with GPOS.
4. **RECEIPT checks presence, not evidence.** Any non-empty string passes, including whitespace. No operation identity, hash, issuer, timestamp, evidence tier, or readback target; `readback_ok` is self-asserted. `claimed_done=False` returns PROCEED, which downstream could misread as success instead of NOT_CLAIMED. Readback alone does not establish functional success. Agree with GPOS.
5. **PUMPKIN threshold 3 is unapproved doctrine.** The default hard-codes a number no Owner decision has set; there is no reset/escalation path in the decision. Keep it a required parameter, or get the doctrine approved explicitly. Agree with GPOS.
6. **PROCEED can be misread as permission.** The reply says rules never grant permission, but a verdict named PROCEED invites an executor to treat it as a GO. Contract must state: advisory decision only; executor checks Owner authority separately, every time.
7. **Test coverage is thinner than 12/12 suggests.** Verdicts only — rule name and reason untested. Missing branches: cellar incompatible-existing, receipt not-claimed, pumpkin boundary (2), custom threshold, negative/invalid inputs. Bare `assert` disappears under `python -O`; cases run at import. Fine for a lab prototype, not a qualification suite.
8. **Scope honesty.** 4 of 13 matrix rules are implemented; the rest are partial/later/unknown. Nobody may call this "G13 implemented." The candidate is batch 1, decision-only.

## Auditor notes (A1/A2/A3)
- A1 Evidence: hashes/sizes verified independently; execution claim rests on GPOS replay, labelled as such. No held-out material involved.
- A2 Adversarial: Findings 1, 2, 4, 6 are the falsification paths — untrusted input, replayed GO, empty evidence, PROCEED-as-permission.
- A3 Owner economics: prototype is cheap and correctly small. The expensive failure would be false confidence at integration. Keep in lab; integration cost is not justified until semantics are Owner-approved.

## Recommended next candidate (only if GPOS/Owner decide semantics)
Typed outcomes instead of one PROCEED; strict input validation failing to HOLD; ONE GO bound to package hash + scope + expiry + single-use ID; structured receipt (operation ID, hash, tier, readback target); PUMPKIN threshold as required parameter; tests asserting verdict + reason + invalid-input HOLDs. Candidate v1 stays unchanged as evidence.

## Boundaries retained
No deployment, installation, dispatch, or permission change authorised by this audit. Approval-authentication seam and Grandma flock HOLDs untouched. SAMODELKIN / UNBROKEN HANDOFF originals still owed by GPOS. Owner approval of rule semantics still required before any operational use.
