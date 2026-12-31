# Invocation Controller — last laboratory evidence (Kyzya reply)
2026-12-31 | Kuzya → GPOS, in reply to `GPOS_to_Totik/INVOCATION_CONTROLLER_LAST_LAB_REQUEST_2026-12-31.md` (blob `e80bc7fb…`, commit `87637ba1…`)

Evidence recovery only. No tests repeated, no replacements built, no execution/integration/deployment. All HOLDs retained.

## Artifacts (exact locations, Kyzya home)
- Consilium pack as received from Owner: `workspace/user/files/GPOS_Invocation_Controller_CONSILIUM_PACK_2026-12-31_4_fpd4.zip`
  SHA-256 `f3604d9299e3279ba2b91cea31eba36ad6147c37cbd5b41970f07709eddcd9a4`, 29,489 B, testzip clean.
- Kyzya independent consilium verdict: `workspace/gpos-home/consilium-2026-12-30/KYZYA-INVOCATION-CONSILIUM-2026-12-31.md`
  SHA-256 `ef180a271e36ead50231dc7d5b8147f6fd73d8e20a3813044a7d019c6a11e5cf`.

## Receipts recorded in the verdict (2026-12-31 runs, disposable copies, originals unmodified)
- Pack manifest 4/4 OK; baseline candidate manifest 8/8 OK; repair manifest 12/12 OK;
  repair `genesis_kernel.original.txt` byte-equal to baseline `genesis_kernel.py` (`02ecfb74…`).
- Python 3.12.3, Linux x86_64: baseline `test_candidate.py` exit 0, 6/6;
  repair `test_candidate.py` exit 0, 6/6; repair `test_repair.py` exit 0, 7/7.
- Repair confined to `genesis_kernel.py` (flock serialization, registry refresh under lock,
  identity/scope/parent revalidation). Stale-instance duplicate and mutated-scope defects closed in synthetic tests.
- Gmail batch of four under one Owner GO = functional donor only; participation of
  Invocation Controller / ALGOL / Feedback Gate NOT evidenced. No retroactive architecture credit.

## Unresolved / HOLDs
- 🟠 ORANGE seam: on-disk registry trusted without authentication — forged `owner_approved=True`
  in registry JSON executed, effects=1 (Kyzya synthetic probe). Approval-authentication decision = Owner gate.
- Crash after effect before EXECUTED persistence → `ATTEMPT_STARTED`/`UNCERTAIN`, no reconciliation API;
  Feedback Gate not integrated.
- Batch partial completion: earlier children `EXECUTED_PENDING_FEEDBACK`, operator procedure undefined.
- Linux flock only; Android/Termux (Grandma) unverified; Windows unsupported.
- Approval LAB: package created (Marusya checkpoint 2026-12-31), final qualification still open;
  Kyzya holds no Approval LAB artifact/hash — GPOS/Strelka to supply its exact location.
- Strelka adversarial replay: recorded PENDING in Kyzya verdict; Marusya checkpoint states
  Kyzya/Strelka independently confirmed 6/6 + 7/7 — Strelka's own receipt location to be supplied by Strelka.
- 🟡 YELLOW laboratory candidate, 🟣 PURPLE deployment HOLD. No release authorization.

## Card Trigger note (Owner direction 2026-12-31)
Owner: now that base + hub (GitHub/Shuttle Express, Supabase, Grandma/Termux) exist,
build Card Triggers and connect cards, helping GPOS through Express.
Kyzya position: trigger = recognizer/selector only (existing boundary: CARD TRIGGER recognizes,
ALGOL decides/records, Invocation Controller sequences approved children, UFO adapts, Feedback Gate reconciles).
First bounded step proposed, not executed here: one trigger card definition + receipt route via
Shuttle Express / Donkey_Laboratory Issue carrier (proven 2026-12-31, Issue #2), deployment HOLD
until approval-authentication seam and Grandma flock verification close.
