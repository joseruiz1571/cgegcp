# Controls

Every check, gate rule and pipeline design choice, mapped to NIST CSF 2.0 and NIST SP 800-53 Rev. 5. The check mappings are data (`functions/collector/controls.json`); this page explains them. Keep it current with the code: the grader compares the two.

## Checks (detective, daily, Stage 3)

| Check | What it tests | CSF 2.0 | 800-53 | Corrected by |
|---|---|---|---|---|
| `CHK-STG-01` | No bucket binding grants `allUsers` / `allAuthenticatedUsers` | PR.AA-05, PR.DS-01 | AC-3, AC-6, SC-7 | Stage 6 remediator |
| `CHK-STG-02` | Uniform bucket-level access is on | PR.AA-05 | AC-3, AC-6 | Stage 6 (kept on during every fix) |
| `CHK-STG-03` | Public access prevention is `enforced` on every bucket, so a public grant is refused and not only detected | PR.PS-01, PR.AA-05 | CM-6, AC-3 | Manual, or a dated exception (below) |
| `CHK-IAM-01` | No service account holds Owner, Editor or Viewer on the project | PR.AA-05 | AC-6 | Manual (Lab 4) |
| `CHK-IAM-02` | No user-managed service account keys | PR.AA-01 | IA-5 | Manual; gate blocks new ones |
| `CHK-LOG-01` | Data Access logs (read + write) on for Cloud Storage | PR.PS-04 | AU-2, AU-12 | Stage 2 activation |

In a stored check result, the control mappings the video calls "Controls" are two fields: `csf` and `sp800_53`.

## CHK-STG-03 and the exception register

`CHK-STG-03` is the check this fork adds to the five starters. It came from a disagreement inside the pipeline: Stage 1 discovery counts a bucket as missing a guardrail when public access prevention is not `enforced`, but none of the five starter checks read that field, so the daily evidence said every bucket was fine while discovery said one was not. The bucket is `gcf-v2-sources-<project number>-us-central1`, which Google creates for Cloud Functions source and leaves at `inherited`.

Some findings should not be fixed straight away. Changing a bucket Google manages might break function deploys, and Google's documentation does not say either way. For those, `functions/collector/exceptions.json` records a dated decision:

| Field | Meaning |
|---|---|
| `check_id`, `resource` | The one finding this decision covers |
| `reason` | Why it is not being fixed now |
| `source_consulted` | What was read to decide, with the date read |
| `accepted_by` | Who decided (a GitHub handle, never an email address) |
| `accepted_on`, `expires_on` | ISO dates. After `expires_on` the decision no longer holds |

Three rules keep this honest:

- **A decision never overwrites a fact.** The result's `status` stays `fail`. The decision is stored beside it in `disposition`: `open`, `accepted`, or `exception_expired`.
- **Every exception ends.** An expired exception shows as `exception_expired` in the POA&M until someone fixes the finding or renews the decision.
- **The register changes only through a pull request**, so each decision has a commit, a date and a gate run. In a one-person project the person who accepts the risk is also the person who merges; the record shows who and when, not independent review.

The POA&M carries `disposition`, `exception_expires` and `exception_reason` for every open line. CM-6 is the fit because its item c asks an organization to identify, document and approve deviations from established configuration settings. The CSF and 800-53 pairings for this check follow NIST's CSF 2.0 informative references, as checked in an outside review of this repo on 2026-12-03. The CM-6 wording, and that CM-6 and AC-3 are in the Moderate baseline the SSP imports, were confirmed against NIST's OSCAL catalog the same day.

## Gate rules (preventive, every pull request)

| Rule | File | Blocks | Maps to |
|---|---|---|---|
| Basic roles | `policy/iam.rego` | Any IAM resource granting `roles/owner`, `roles/editor`, `roles/viewer` | `CHK-IAM-01` · AC-6 |
| Service account keys | `policy/iam.rego` | Any `google_service_account_key` | `CHK-IAM-02` · IA-5 |
| Bucket guardrails | `policy/storage.rego` | Buckets without `public_access_prevention = "enforced"` or `uniform_bucket_level_access = true`; any public bucket member | `CHK-STG-01/02/03` · AC-3, SC-7, CM-6 |
| Dedicated remediator | `policy/remediation.rego` | `grc-remediator` running as any identity but its own | AC-5, AC-6 |

## Design controls

| Design choice | Where | 800-53 |
|---|---|---|
| Six identities, created with zero permissions; each stage grants its own | Stage 0, each stage | AC-6 |
| Collector writes facts, reporter writes reports, neither can do the other's job | Stages 3, 4 | AC-5 |
| Reports bucket: retention policy locked (WORM); reporter can only create objects | Stage 3, 4 | AU-9, AU-11 |
| Audit logs kept 365 days in `grc-audit-logs` (the `_Default` bucket keeps 30) | Stage 2 | AU-11 |
| Every collector run stamps `run_id` and `collected_at`; document IDs are check + resource | Stage 3 | AU-3, CA-7 |
| Remediation mode is a Terraform variable: raising it takes a pull request with the gate green. This is a one-person project, so that pull request is self-merged; there is no second reviewer | Stage 6 | CM-3 |
| CI holds read-only roles through Workload Identity Federation; no keys anywhere | `labs/03-foundation` | IA-5, AC-6 |

## Blast radius

- **`grc-remediator`** holds two grants, both in `stages/06-enforcement/main.tf`. For acting on resources, custom role `grcBucketRemediator`: `storage.buckets.get`, `storage.buckets.getIamPolicy`, `storage.buckets.setIamPolicy`, `storage.buckets.update`. For its records, `roles/datastore.user`: it reads failing results from Firestore and writes what it did to the `remediations` collection. It cannot read or delete objects, delete a bucket, or touch any resource type beyond buckets and Firestore documents. In `report_only` mode it changes nothing.
- **`grc-collector`**: `cloudasset.viewer` + `datastore.user`. It can't change any resource.
- **CI**: the read-only roles in `labs/03-foundation/ci-roles.txt`, plus write access to the state lock. CI never applies.
