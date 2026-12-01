## Trace 1
| Link | What you found |
| --- | --- |
| Intent | Brief prompt: "Classify each document with a confidence score; auto-route confident ones, send the rest to people." |
| Requirement | 003-FR-004: auto-route only non-Other documents at or above their type's threshold; the rest go to human review with a reason |
| Scenario | 003-US1-AS1: claim forms at 0.96 and 0.72 against a 0.90 threshold |
| Feature | features/document-triage.feature, "Confidence determines who routes a claim form" (0.96, 0.90 and 0.72) |
| Code | src/document-triage.js, triageDocument: confidence < threshold sends the document to human-review |
| Evidence | npm run test:bdd -- --tags @003-US1-AS1: 3 scenarios (3 passed) |
| Not proven by the evidence | That a document sent to human review carries a reason, and that Operations can change a type's threshold (003-FR-005) |


## Trace 2
| Link | What you found |
| --- | --- |
| Intent | Brief prompt: "Time prior-authorization requests and appeals; flag expedited ones; alert at half the window." |
| Requirement | 003-FR-014: System MUST start a deadline clock at receipt for every confirmed or suggested prior-authorization request, appeal or grievance; also 003-FR-016: System MUST alert the on-call queue when expedited documents arrive outside business hours |
| Scenario | 003-US4-AS3: An expedited appeal received at 11:40 p.m. on a Saturday; its clock starts at the original receipt time and the on-call queue is notified |
| Feature | features/document-triage.feature, "An expedited weekend appeal keeps its original clock" (expedited appeal received at 2026-11-21T23:40:00Z) |
| Code | tests/document-triage.test.js, triageDocument: clockStartsAt equals receivedAt and priority is expedited for urgent weekend appeals |
| Evidence | npm run test:bdd -- --tags @003-US4-AS3: 1 scenario (1 passed) |
| Not proven by the evidence | That the on-call queue is notified when an expedited appeal arrives outside business hours; the test only checks that the clock starts at receipt and the document is marked expedited |

## Gaps
Scenario with no automated evidence: 003-US4-AS2.
Why it matters: if supervisor is not alerted a human might miss reviewing it.
Unconfirmed capability: that supervisor is alerted somehow.
Who could confirm it: "Engineering lead".
