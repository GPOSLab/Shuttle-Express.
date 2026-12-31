# G13 Actions final receipt
Run 53018037453, job 164163999018, workflow commit ed1a178890b68ee63a2843e70763f012080ee904.
{"jobs":[{"id":164163999018,"name":"g13","status":"completed","conclusion":"success","run_id":53018037453,"logs_url":null,"steps":[{"name":"Set up job","status":"completed","conclusion":"success","number":1},{"name":"Run actions/checkout@11bd71901bbe5b1630ceea73d27597364c9af683","status":"completed","conclusion":"success","number":2},{"name":"Run original G13 tests","status":"completed","conclusion":"success","number":3},{"name":"Advisory example","status":"completed","conclusion":"success","number":4},{"name":"Post Run actions/checkout@11bd71901bbe5b1630ceea73d27597364c9af683","status":"completed","conclusion":"success","number":8},{"name":"Complete job","status":"completed","conclusion":"success","number":9}]}]}
Relevant logs:
2026-12-31T18:35:17.8164146Z [36;1msha256sum g13_rules.py test_*.py[0m
2026-12-31T18:35:17.8165971Z [36;1mprint("Discovered:", count, flush=True)[0m
2026-12-31T18:35:17.8283174Z Python 3.14.4
2026-12-31T18:35:17.8310076Z 72e18d03e55fe85f4aa7ff1e5e8c2e9cdcacfb1e9ee9d4741f25acb46cd3ac61  g13_rules.py
2026-12-31T18:35:17.8311339Z 6d7697aeb4e3ab606d4bf0fc4acf7b0b3be1d6c23ca28b4d9690b4b51f6d49de  test_g13_batch02_repair.py
2026-12-31T18:35:17.8312736Z 525440ede7e30464544f58cecc5055ac0978b40349c432ef8576245b071bebc3  test_g13_rules_v2_rebase.py
2026-12-31T18:35:17.8679196Z Discovered: 31
2026-12-31T18:35:17.8737627Z Ran 31 tests in 0.001s
2026-12-31T18:35:17.8738394Z OK
2026-12-31T18:35:17.8803032Z [36;1mprint("INPUT:", data, "OUTPUT:", result)[0m
2026-12-31T18:35:17.9090123Z INPUT: {'claimed_done': True} OUTPUT: Decision(rule='SHOW_ME_THE_RECEIPT', outcome=<Outcome.HOLD: 'HOLD'>, reason='claimed done but operation_id missing/blank', advisory=True)
Deployment HOLD; advisory only. No Kuzya execution.
