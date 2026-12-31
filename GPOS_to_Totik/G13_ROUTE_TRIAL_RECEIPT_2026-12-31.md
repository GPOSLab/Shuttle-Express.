# G13 original route trial
Run 53020113271, job 164170958079, workflow commit af6833877b4cf3c48906bfc88f692e4baa635d13.
{"jobs":[{"id":164170958079,"name":"g13","status":"completed","conclusion":"failure","run_id":53020113271,"logs_url":null,"steps":[{"name":"Set up job","status":"completed","conclusion":"success","number":1},{"name":"Run actions/checkout@11bd71901bbe5b1630ceea73d27597364c9af683","status":"completed","conclusion":"success","number":2},{"name":"Run original G13 tests","status":"completed","conclusion":"success","number":3},{"name":"Advisory example","status":"completed","conclusion":"success","number":4},{"name":"Evaluate actual prior Actions receipt","status":"completed","conclusion":"success","number":5},{"name":"Isolated original route trial","status":"completed","conclusion":"failure","number":6},{"name":"Post Run actions/checkout@11bd71901bbe5b1630ceea73d27597364c9af683","status":"completed","conclusion":"success","number":12},{"name":"Complete job","status":"completed","conclusion":"success","number":13}]}]}
2026-12-31T18:50:15.5125311Z Ran 31 tests in 0.001s
2026-12-31T18:50:16.1011748Z DONOR_MANIFEST 12
2026-12-31T18:50:16.3075271Z SCENARIO positive card result-control register ('APPROVED', '') ('APPROVED', '') result {"status": "EXECUTED_PENDING_FEEDBACK", "events": [["child", "EXECUTED", {"card": "child", "operation": "verify_receipt", "verified": true, "proof": "db91d72b4aa12da9d23018ee5369367389eaf9818cc2fa0456bdb8ffb63e713a", "token": "9109a05b36a85ca791dbc84b060e151c"}]]} calls ['verify', 'advisory']
2026-12-31T18:50:16.3583972Z Traceback (most recent call last):
2026-12-31T18:50:16.3592246Z KeyError: 'outcome'
Isolated learning only. Actual saved receipt. No live authority or deployment. Original donor pinned, no changes. No DONE claimed.
