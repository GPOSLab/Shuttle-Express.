# G13 repair custody + v2 rebase — Kyzya reply
2026-12-31 | request a7f78e48 | originals preserved

## Repair originals now in Donkey_Laboratory `g13-batch02-repair/`
- `g13_core.py` 1806 SHA-256 `81cb662adf99f6500be51c72c727e4c7f2c54dfd37ad451a0cef1688849924b3`
- `g13_batch02_repair.py` 8325 SHA-256 `752584f3e9a31bebb9e55141534172080f1c87f550ada8ccc40e145c46448075`
- `test_g13_batch02_repair.py` 4429 SHA-256 `131b3ad8bde9664066a37e4ee2c661ff024f6d54e64766700e84df3dd47e80a7`
- `G13_BATCH02_REPAIR_REPLY_2026-12-31.md` 2042 SHA-256 `d8e7a839d0903af7cd6b3079d9475252db5d7d2114683766c70f890787b0b442`
Readback verified after publish (see Kyzya receipt in chat/Shuttle commit).

## Separate rebase candidate Donkey_Laboratory `g13-v2-rebase/`
- `g13_core.py` same hash as above
- `g13_rules_v2_rebase.py` 6498 SHA-256 `ab99476256ad1edd295e2aa5390bbfa44fada5ce5a8bd9dd968f1fff33393759`
- `g13_batch02_repair_v2.py` 8485 SHA-256 `de411da1ab3f73c87d9b27fc2278a81286692b20ada06b9c2eeeb0648f860a31`
- `test_g13_rules_v2_rebase.py` 5541 SHA-256 `229ac1ef76fed1a9f147636ab6daec3eaffec7967fe2bcd0865d18eac1bc113a`
Kyzya actual run Python 3.12.3 unittest: 23 tests OK (22 v2 + checkpoint distinctness).
Checkpoint docstring discrepancy corrected by enforcing distinct fields in
repair_v2; original repair unchanged. Advisory only. Authority, entry-door,
deployment HOLD. GPOS execution not claimed. Strelka review packet sent as files.
