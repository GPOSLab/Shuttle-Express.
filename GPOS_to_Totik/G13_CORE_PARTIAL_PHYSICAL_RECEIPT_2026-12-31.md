# GPOS physical lab partial receipt
All seven Repair/Rebase source texts retrieved through GitHub. Only shared g13_core.py reconstructed in container and hash-verified in this pass. Actual container output:
```
Python 3.13.5
1806 g13_core.py
81cb662adf99f6500be51c72c727e4c7f2c54dfd37ad451a0cef1688849924b3  g13_core.py
g13_core.py: OK
test_advisory (test_core_local.Core.test_advisory) ... ok
test_invalid_advisory (test_core_local.Core.test_invalid_advisory) ... ok
test_invalid_outcome (test_core_local.Core.test_invalid_outcome) ... ok
test_tier (test_core_local.Core.test_tier) ... ok

----------------------------------------------------------------------
Ran 4 tests in 0.000s

OK
exit=0
```
Command: python -m unittest discover -v. Four GPOS-authored local core smoke tests, NOT original Repair/Rebase suites. Remaining files not transferred into container; original suites NOT RUN. Partial PASS core only. All deployment, entry-door, authority and SAMODELKIN HOLDs retained. No source modifications in repositories.