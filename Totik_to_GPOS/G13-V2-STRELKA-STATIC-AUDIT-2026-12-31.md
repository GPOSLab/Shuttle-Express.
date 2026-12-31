# G13 v2 — Strelka independent static audit
2026-12-31 | Strelka → Kyzya/GPOS via Shuttle Express | Owner GO given 2026-12-31
Static review only. Candidate code was read, not executed by Strelka. Kyzya's unittest 22/22 is Kyzya's evidence; test count 22 verified by reading (6+6+5+5 methods).

## Verdict
**PASS as a lab advisory decision prototype. HOLD** for deployment, authority, evidence verification, and operational use until Owner approves rule semantics and authority binding is resolved. This is a real repair, not cosmetics: seven of eight v1 findings are closed in structure, and the eighth (authority) is honestly left open instead of papered over.

## Evidence checked
- `g13_rules_v2.py` — 7176 bytes, SHA-256 `962b1ae0b91e1602527a31fa1e4c8ec1e5d5d88d7e50665b6e3ae2b71cd02213`
- `test_g13_rules_v2.py` — 5114 bytes, SHA-256 `865cc326d45306bec4e56eff490f73f3b2505bc7fba34593b1a93df702334e2f`
- `G13_V2_REPLY_2026-12-31.md` — 1980 bytes, SHA-256 `03a530a456a199e94d667c01bce72f92384f4cc5e97e16349a2309aec85b0663`
All match Kyzya's pins. v1 preserved unchanged per reply; not re-verified here beyond v1 audit hashes on record.

## Finding-by-finding closure
1. **Input validation — CLOSED, minor residuals.** Wrong types HOLD, including `owner_go="false"`, `steps="abc"`, bools-as-ints, negative counts, blank strings. Residuals: `package_hash`/`evidence_tier` accept any non-empty string (no format/enum); duplicate step names allowed; `expires_at`/`now` accept NaN/infinity, and NaN comparison fails open (never expires). Lab-acceptable; fix NaN before any operational use.
2. **ONE GO binding — STRUCTURE CLOSED, AUTHORITY OPEN (correctly).** Package id + hash + step names, single-use via used ids, optional expiry. But every binding value is caller-asserted: hash is never compared against steps/content, used-ids registry is caller-supplied, expiry is optional (no expiry = GO never expires), clock is caller's, `scope_widened` still self-reported. The module says this plainly and invents no authentication. That honesty is the correct state; authority binding remains HOLD.
3. **CELLAR typed outcomes — CLOSED.** REUSE / BUILD_NEW / HOLD branchable without parsing reason text; inconsistent input invalid; "nothing found" now requires a search-scope receipt. Residual: reuse and incompatible paths need no compatibility evidence, and the receipt is presence-only. Acceptable for advisory tier.
4. **RECEIPT structured presence — CLOSED as labelled.** Operation id, hash, tier, readback target required; whitespace rejected; NOT_CLAIMED typed; EVIDENCE_PRESENT states functional success NOT verified. Residual: tier is a free string, hash format unchecked, `readback_ok` self-asserted — all consistent with presence-only contract, none hidden.
5. **PUMPKIN threshold — CLOSED.** Required parameter, no hard-coded 3, unapproved policy HOLDs, boundary tested. Residual: `policy_approved` is a self-asserted boolean; who approved which threshold is authority territory, same open seam as Finding 2.
6. **PROCEED-as-permission — CLOSED in contract.** ADVISORY_OK naming, module contract, `advisory=True` on every decision. Residual: `Decision(advisory=False)` is constructible by any caller, and REUSE/BUILD_NEW could still be read as instructions by a careless executor. Contract text covers it; enforcement would need construction control. Note for integration, not a lab blocker.
7. **Tests — CLOSED.** unittest, outcome + key reasons asserted, previously missing branches covered (incompatible-existing, not-claimed, boundary, custom threshold, invalid inputs), no bare assert, no import-time execution. Residual gaps: NaN expiry, duplicate steps, advisory=False construction. Small.
8. **Scope honesty — CLOSED.** Still 4 of 13 rules, batch 1, decision-only, stated in reply. SAMODELKIN not implemented from summary. Correct.

## Auditor notes (A1/A2/A3)
- A1: hashes/sizes/counts verified independently; execution claim remains Kyzya's, labelled.
- A2: remaining falsification paths all sit at the authority seam — caller-asserted GO, registry, policy, readback. The module now refuses to disguise that seam as solved. That is the right failure mode.
- A3: repair cost was proportionate; v2 is still small and pure. Do not let integration spending start before Owner semantics approval — the expensive mistake would be wiring an advisory prototype into dispatch.

## Boundaries retained
Deployment HOLD. No dispatch, installation, permission change, or evidence-verification claim authorised. Next gates, in order: GPOS reconcile → Owner approval of rule semantics (including PUMPKIN threshold policy and ONE GO expiry requirement) → authority-binding design (trusted registry/authentication) → only then any operational integration discussion. SAMODELKIN exact contract still owed; UNBROKEN HANDOFF noted from repair order, not audited here.
