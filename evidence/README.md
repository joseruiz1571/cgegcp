# Evidence

Run links and outputs collected during the labs, for the capstone.

## Lab 3: policy gate

- Gate on a clean branch, stage 00 passing: https://github.com/joseruiz1571/cgegcp/actions/runs/47125767835
  (Stage 02 fails to plan in this run. It reads stage 01's state, which does not exist until Lab 4. That is a planning error, not a policy denial.)
- Gate failing on a deliberate `roles/editor` grant: https://github.com/joseruiz1571/cgegcp/actions/runs/47126045299
  `FAIL - stages/00-foundation/plan.json - main - CHK-IAM-01: google_project_iam_member.oops grants basic role roles/editor. Use a predefined or custom role.`
- The grant was reverted in the next commit. It was never applied to the project.

## Lab 4: evidence store

- Locked retention refuses a delete: [`01-retention-delete-denied.txt`](01-retention-delete-denied.txt). The account email in that file is redacted; nothing else in it is changed. The redaction covers that file and `05-drill-approve-and-fix.txt`. The same address is the author email on four merge commits made in the GitHub web interface up to 2026-12-03 (pull requests 1, 2, 5 and 6). I have since turned on GitHub's email privacy setting, so later merges use a noreply address. The earlier commits are left as they are, because changing them would mean rewriting history.
- Gate fully green once stage 01 state exists: https://github.com/joseruiz1571/cgegcp/actions/runs/47128581368

## Lab 5: reports and separation of duties

- `grc-reporter` cannot write to the evidence store: [`02-reporter-write-denied.txt`](02-reporter-write-denied.txt). The transcript shows the token belongs to `grc-reporter` before the write is refused.
- SSP validated against the NIST OSCAL 1.1.2 SSP schema with `labs/05-reports/validate_ssp.py`: `VALID`

## Lab 6: enforcement

- Preventive gate denies a loose bucket and a service account key (CHK-STG-01, CHK-STG-02, CHK-IAM-02): [`03-gate-failed.txt`](03-gate-failed.txt)
- A POA&M line traced to its Firestore document and its asset record: [`04-poam-line-traced.txt`](04-poam-line-traced.txt).
- Remediator raised from `report_only` to `approve` through a pull request with the gate green: https://github.com/joseruiz1571/cgegcp/pull/2. This is a one-person project, so the pull request was self-merged with no second reviewer.
- Remediation behind a human approval, on the schedule: [`05-drill-approve-and-fix.txt`](05-drill-approve-and-fix.txt). A bucket made public on purpose was caught by the 2026-12-04 collection and stayed open in three daily POA&Ms while the remediator asked for approval twice. It was approved on 2026-12-06, fixed by `grc-remediator` at the next scheduled run (two audit log entries), and is absent from the 2026-12-07 POA&M. The approver's email is redacted. The file ends with what the approval record does not prove.
