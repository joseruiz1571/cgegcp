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

| Rule | File | Blocks | CSF 2.0 | Maps to |
|---|---|---|---|---|
| Basic roles | `policy/iam.rego` | A project, bucket or service account `_iam_member` or `_iam_binding` resource granting `roles/owner`, `roles/editor` or `roles/viewer` | PR.AA-05 | `CHK-IAM-01` · AC-6 |
| Service account keys | `policy/iam.rego` | Any `google_service_account_key` | PR.AA-01 | `CHK-IAM-02` · IA-5 |
| Bucket guardrails | `policy/storage.rego` | Buckets without `public_access_prevention = "enforced"` or `uniform_bucket_level_access = true`; a `google_storage_bucket_iam_member` naming `allUsers` or `allAuthenticatedUsers` | PR.AA-05, PR.DS-01, PR.PS-01 | `CHK-STG-01/02/03` · AC-3, SC-7, CM-6 |
| Dedicated remediator | `policy/remediation.rego` | `grc-remediator` running as any identity but its own | PR.AA-05 | AC-5, AC-6 |

## Design controls

| Design choice | Where | CSF 2.0 | 800-53 |
|---|---|---|---|
| Six identities, created with zero permissions; each stage grants its own | Stage 0, each stage | PR.AA-05 | AC-6 |
| Collector writes facts, reporter writes reports, neither can do the other's job | Stages 3, 4 | PR.AA-05 | AC-5 |
| Reports bucket: retention policy locked (WORM); reporter can only create objects | Stage 3, 4 | PR.DS-01, PR.PS-04 | AU-9, AU-11 |
| Audit logs kept 365 days in `grc-audit-logs` (the `_Default` bucket keeps 30) | Stage 2 | PR.PS-04 | AU-11 |
| Every collector run stamps `run_id` and `collected_at`; document IDs are check + resource | Stage 3 | PR.PS-04, DE.CM-09 | AU-3, CA-7 |
| Remediation mode is a Terraform variable: raising it takes a pull request with the gate green, which a ruleset on `main` has required since 2026-12-03. This is a one-person project, so that pull request is self-merged; there is no second reviewer | Stage 6 | ID.RA-07, PR.PS-01 | CM-3 |
| CI holds read-only project roles through Workload Identity Federation; no keys anywhere | `labs/03-foundation` | PR.AA-01, PR.AA-05 | IA-5, AC-6 |
| A ruleset on `main` requires a pull request and all eight checks (seven gate jobs, one self-check), with no bypass | GitHub ruleset `main requires the gate` | ID.RA-07, PR.PS-01 | CM-3 |

The CSF 2.0 column in the gate rules and design controls tables pairs each row's 800-53 controls with a subcategory that NIST's CSF 2.0 informative references list for that control. The source is the CSF 2.0 Reference Tool export with its SP 800-53 Rev 5.1.1 references, downloaded from csrc.nist.gov on 2026-12-07. One pairing is a judgment and not NIST's: the locked reports bucket is mapped to PR.DS-01 (data-at-rest) because the reports are stored objects, while NIST lists AU-9 only under PR.DS-10 (data-in-use). The AU-11 half of that row is NIST's own pairing with PR.PS-04.

## Scanner findings left open

`checkov -d stages --framework terraform` reports nine findings under four rules. Each is skipped in the Terraform with a one-line reason, and the fuller reasons are here. The vendor's rule pages rate all four rules LOW (read 2026-12-07). None is fixed: each fix changes a deployed resource, and none has been tested in this project.

A scan of the whole repository (`checkov -d .`) also fails eight checks in `policy/tests/bad/main.tf`. That file is the deliberately bad plan the gate is tested against (a public bucket and a basic role), so it is meant to fail. It is never applied. `.checkov.yaml` leaves `policy/tests` out of a whole-repository scan for that reason.

| Rule | Where | Why it is left |
|---|---|---|
| `CKV_GCP_124`, function ingress | All four functions | Ingress is `ALLOW_ALL`. Access is limited one layer up: the only `run.invoker` grant on each service is `grc-scheduler`, and the project owner can also call it through `roles/owner`. Every other caller is refused. Google's ingress documentation (read 2026-12-07) lists Cloud Scheduler in the same project among the callers an internal-only service accepts at its run.app URL, which is the URL these jobs call. The tighter setting looks possible. It has not been tried here. |
| `CKV_GCP_62`, bucket access logs | Reports bucket, function source bucket | The rule wants legacy usage logs. Data Access audit logs for Cloud Storage are on instead (Stage 2, `CHK-LOG-01`), which Google's documentation recommends in most cases. Audit logs do not record anonymous access. Public access prevention is enforced on both buckets, so there is none to record. |
| `CKV_GCP_78`, object versioning | Reports bucket, function source bucket | Reports are new objects with timestamped names. The reporter and narrator can only create objects in the reports bucket. The retention lock refuses any delete or replace for the first day, and soft delete keeps a deleted object recoverable for 7 days. After the first day, `grc-builder` or the project owner could delete a report (Known limits, below). Function zips are named by content hash. Versioning would add recovery from an overwrite, and from a delete after soft delete's 7 days. It is not on. |
| `CKV_GCP_49`, a role that can act as service accounts | `grc-builder` | checkov flags `roles/cloudbuild.builds.builder` by name, in its list of roles that can act as or manage service accounts. `gcloud iam roles describe` shows the role holds no `iam.*` permission, so it cannot act as another service account or mint its tokens. Its real reach is Cloud Storage: it can create, update and delete objects in every bucket in the project (Known limits, below). The function builds run as this dedicated identity with that role. |

`semgrep` 1.188.0, run on 2026-12-08 over the whole repository with the `p/default`, `p/terraform`, `p/python`, `p/secrets` and `p/github-actions` rule packs, reports twelve findings under two rules. All twelve are rated WARNING and none is rated ERROR. Which rule packs the Academy's grader loads is not known.

| Rule | Where | Why it is left |
|---|---|---|
| `github-actions-mutable-action-tag` | Ten `uses:` lines in `drift.yml`, `gate.yml` and `guide-ci.yml` | Each action is referenced by a major-version tag such as `actions/checkout@v7`, which its owner can repoint. Pinning each one to a commit SHA is the fix. These lines are unchanged from the course repo. The gate and drift workflows sign in as the CI identity, which never applies (Blast radius, below). A repointed action could read what CI can read and could write objects in the state bucket, where CI holds `storage.objectUser`. It holds no role that changes a deployed resource. The pin looks possible. It has not been tried here. |
| `gcp-cloud-storage-logging` | Reports bucket, function source bucket | The same setting as `CKV_GCP_62` above, left for the same reason. |

## Blast radius

- **`grc-remediator`** holds two grants, both in `stages/06-enforcement/main.tf`. For acting on resources, custom role `grcBucketRemediator`: `storage.buckets.get`, `storage.buckets.getIamPolicy`, `storage.buckets.setIamPolicy`, `storage.buckets.update`. For its records, `roles/datastore.user`: it reads failing results from Firestore and writes what it did to the `remediations` collection. The role itself cannot read or delete objects or delete a bucket, and it reaches no resource type beyond buckets and Firestore documents. In `report_only` mode it changes nothing. The role is granted on the whole project, so it covers the state and reports buckets too.
- **`grc-collector`**: `cloudasset.viewer` + `datastore.user`. It can't change any resource.
- **`grc-narrator`** (optional Stage 5): `aiplatform.user` on the project, plus `storage.objectViewer` and `storage.objectCreator` on the reports bucket. It reads reports and writes the digest beside them.
- **`grc-builder`**: `cloudbuild.builds.builder` on the project, which the function builds need.
- **CI**: the read-only roles in `labs/03-foundation/ci-roles.txt`, plus `storage.objectUser` on the state bucket and `storage.objectViewer` on the function source bucket. CI never applies.

## Known limits

These were found by an outside review of this repo on 2026-12-03. Each is marked **read** (confirmed by reading the code or the role) or **reported** (the review tested it; not re-run here). None is fixed yet.

- **The gate reads its rules from the pull request it is checking** (read: `gate.yml` runs `conftest -p policy` on the branch checkout). A pull request that edits `policy/` can weaken the gate that judges it.
- **The gate rules cover fewer resource types than their names suggest** (read: `policy/iam.rego`, `policy/storage.rego`). A basic role inside a `google_project_iam_policy` document, and a public member inside a bucket `_iam_binding` or `_iam_policy`, are not matched. The basic-role and bucket rules also skip a resource whose planned actions include `delete`, which includes a replace.
- **CI can write to the state bucket** (read: `ci-roles.txt`, `gate.yml`, `drift.yml`). Plans run with `-lock=false`, so the write half of `storage.objectUser` is unused and wider than CI needs.
- **The remediator could widen its own access** (reported, not tried). `storage.buckets.setIamPolicy` would let it grant itself object roles on any bucket.
- **The build identity reaches every bucket** (read: `gcloud iam roles describe roles/cloudbuild.builds.builder`, and the grant in `stages/03-evidence-store`). `cloudbuild.builds.builder` is project-wide and includes `storage.objects.create`, `storage.objects.update` and `storage.objects.delete`.
- **The evidence store can be rewritten** (read: `stages/03-evidence-store`, `stages/06-enforcement`). The collector and the remediator both hold `datastore.user` on the whole database, Firestore writes are not audit logged, and each run overwrites the last result. History lives in the report objects in the locked bucket and in logs.
- **The retention lock protects each report for one day** (read: `gcloud storage buckets describe` shows a locked retention period of 86,400 seconds). The lock can never be shortened or removed, and nobody can delete or replace a report in its first 24 hours. After that, an account with delete permission on the bucket could remove it: the project owner, or `grc-builder` through its project-wide build role. The reporter and narrator can only create objects. Soft delete keeps a deleted object recoverable for 7 days.
- **An approval is a typed name** (read: `labs/06-loop/approve.py`). `approved_by` comes from the local gcloud account setting, and nothing checks it against an audit log.
- **Nobody independent reviews anything.** One person writes, accepts exceptions and merges.
