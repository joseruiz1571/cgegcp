# Evidence

Run links and outputs collected during the labs, for the capstone.

## Lab 3: policy gate

- Gate on a clean branch, stage 00 passing: https://github.com/joseruiz1571/cgegcp/actions/runs/47125767835
  (Stage 02 fails to plan in this run. It reads stage 01's state, which does not exist until Lab 4. That is a planning error, not a policy denial.)
- Gate failing on a deliberate `roles/editor` grant: https://github.com/joseruiz1571/cgegcp/actions/runs/47126045299
  `FAIL - stages/00-foundation/plan.json - main - CHK-IAM-01: google_project_iam_member.oops grants basic role roles/editor. Use a predefined or custom role.`
- The grant was reverted in the next commit. It was never applied to the project.

## Lab 4: evidence store

- Locked retention refuses a delete: [`01-retention-delete-denied.txt`](01-retention-delete-denied.txt). The account email in the output is redacted; nothing else is changed.
- Gate fully green once stage 01 state exists: https://github.com/joseruiz1571/cgegcp/actions/runs/47128581368

## Lab 5: reports and separation of duties

- `grc-reporter` cannot write to the evidence store: [`02-reporter-write-denied.txt`](02-reporter-write-denied.txt)
- SSP validated against the NIST OSCAL 1.1.2 SSP schema with `labs/05-reports/validate_ssp.py`: `VALID`

## Lab 6: enforcement

- Preventive gate denies a loose bucket and a service account key (CHK-STG-01, CHK-STG-02, CHK-IAM-02): [`03-gate-failed.txt`](03-gate-failed.txt)
- Remediator raised from `report_only` to `approve` through a reviewed pull request: https://github.com/joseruiz1571/cgegcp/pull/2
