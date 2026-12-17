# cgegcp: a GRC evidence pipeline on Google Cloud

My capstone for **Certified GRC Engineer, GCP Specialty (CGE-GCP)** from the GRC Engineering Club Training Academy. It is a fork of [GRCEngClub/cgegcp](https://github.com/GRCEngClub/cgegcp), deployed in my own Google Cloud project and extended with a sixth check, a dated exception register and a required gate on `main`.

The pipeline collected facts about a cloud project every day, stored them as evidence, and wrote its reports from that evidence and nothing else.

**The proof to read first:** I made a bucket public on purpose. The scheduled collection caught it, the POA&M held it open until I approved the fix, the next scheduled run fixed it, and the next day's POA&M no longer listed it. [Full record](evidence/05-drill-approve-and-fix.txt).

> **Status, 2026-12-17:** no longer connected to Google Cloud. The scheduled drift check last passed on 2026-12-10 (UTC) and now skips. Everything below describes the pipeline as it ran.

## The short version

- Seven Terraform stages (0 to 6), each with its own state, build the pipeline in an empty project.
- A collector runs six checks every morning and writes one result per check and resource to Firestore.
- A reporter writes a POA&M every day, and an assessment report and an OSCAL 1.1.2 SSP every Monday, into a bucket with a locked retention policy.
- A gate tests every pull request's Terraform plan against four policy rules. While the pipeline ran, a ruleset on `main` required the pull request and all eight checks. Since 2026-12-17 it requires the pull request and `self-check`, because the seven plan checks need Google Cloud.
- A remediator fixes public buckets, but only after a person approves the fix.

## What is mine and what is the course's

The seven stages (0 to 6), the five starter checks, the four gate rules, the lab guides and the diagrams come from the course repo. I deployed them and did not write them. The gate rules in `policy/` and the lab guides are unchanged.

What I added:

| Addition | Where | Why |
|---|---|---|
| `CHK-STG-03`: public access prevention is enforced on every bucket | `functions/collector/checks.py`, `controls.json` | My discovery stage counted a bucket as missing a guardrail while my daily evidence said every bucket passed. No starter check read that setting. |
| A dated exception register | `functions/collector/exceptions.json` | Some findings should not be fixed the same day. A decision to wait is recorded with a reason, a source, a name and an end date. The finding stays a `fail`. |
| Three POA&M columns for that decision | `functions/reports/main.py` | So a report shows the decision beside the finding. |
| Remediator raised to `approve` | `stages/06-enforcement/terraform.tfvars` | The course default is `report_only`. Raised through [pull request 2](https://github.com/joseruiz1571/cgegcp/pull/2) with the gate green. |
| One open drift issue at a time | `.github/workflows/drift.yml` | The starter opened a new issue every night for the same drift. |
| A ruleset on `main` | GitHub repository settings | The gate was advisory. While the pipeline ran, a merge needed a pull request and all eight checks, with no bypass. It now needs a pull request and `self-check`, still with no bypass. |
| Scanner findings with reasons | `docs/CONTROLS.md`, `#checkov:skip` lines | checkov reports nine low-severity findings. Each is left open with a written reason, because each fix changes a deployed resource I have not tested. |
| A known-limits list | `docs/CONTROLS.md` | An outside review found claims in the starter text that were wider than the code. |

## The pipeline

| Stage | Folder | What it does | Runs as |
|---|---|---|---|
| 0 | `stages/00-foundation` | APIs as code; six pipeline identities created with zero permissions | me |
| 1 | `stages/01-discovery` | Measures what is running. Changes nothing. Outputs a gap map | me / CI (read-only) |
| 2 | `stages/02-activation` | Enables only what is missing: Data Access logs, a 365-day audit log bucket and sink | me |
| 3 | `stages/03-evidence-store` | Firestore evidence store, locked reports bucket, daily collector running six checks over Cloud Asset Inventory | `grc-collector` |
| 4 | `stages/04-reporting` | POA&M, SAR and OSCAL 1.1.2 SSP from Firestore only | `grc-reporter` |
| 5 | `stages/05-narrative` | Optional weekly Gemini digest. Describes, never decides | `grc-narrator` |
| 6 | `stages/06-enforcement` | Fixes public buckets on a ladder: report-only, approve, auto. Set to `approve` | `grc-remediator` |

The checks, gate rules and design choices, and their NIST CSF 2.0 and SP 800-53 Rev. 5 mappings, are in [`docs/CONTROLS.md`](docs/CONTROLS.md). That page also lists what each pipeline identity can reach. Diagrams from the course are in [`docs/diagrams/`](docs/diagrams/README.md).

## Tenancy

**Tenancy statement: this pipeline runs in one Google Cloud project on a personal @gmail.com account, with no Organization above it.** Nothing here needs an Organization, and no organization policy applies to the project.

## Deploy from an empty project

You need the tools and logins in [`docs/SETUP.md`](docs/SETUP.md): a project with billing and a budget, `gcloud` signed in twice (user and application default), Terraform, Python and conftest. Run everything from the repo root unless a step says otherwise. Replace `YOUR_PROJECT_ID` and `YOUR_GITHUB_USER`.

Eight steps happen outside Terraform. They are marked **(outside Terraform)**. This is the order I followed, written up afterwards. I have not rebuilt from an empty project to test it.

1. **Fork and clone** this repo, then build the Python environment.

   ```bash
   python3 -m venv .venv && .venv/bin/pip install -r labs/requirements.txt
   gcloud config set project YOUR_PROJECT_ID
   ```

2. **(outside Terraform) Create the state bucket.** Terraform cannot store its state in a bucket it has not made yet. The script also writes `project.auto.tfvars` into every stage.

   ```bash
   ./labs/03-foundation/bootstrap.sh
   ```

3. **Stage 0, foundation.** Every later stage uses the same two commands in its own folder.

   ```bash
   cd stages/00-foundation
   terraform init -backend-config=../../labs/03-foundation/backend.hcl
   terraform apply
   ```

4. **(outside Terraform) Arm the fork.** This creates the Workload Identity Federation trust for one repository and grants CI its read-only roles. No key is created.

   ```bash
   ./labs/03-foundation/arm-your-fork.sh YOUR_GITHUB_USER/cgegcp
   ```

5. **(outside Terraform) Set up the fork on GitHub.** Add the two repository variables the script prints (`GCP_PROJECT_ID`, `GCP_WIF_PROVIDER`), turn on Actions, enable the `drift` workflow, and turn on Issues so drift has somewhere to report.

6. **(outside Terraform) Turn on Data Access logs for Cloud Storage** in the console: IAM & Admin, Audit Logs, Google Cloud Storage, tick Data Read and Data Write. Stage 2 then adopts and manages that setting. This is the course's instruction (`labs/02-toolkit/README.md`).

7. **Stages 1 and 2, discovery then activation.** Apply `01-discovery`, then `02-activation`, then apply `01-discovery` once more so the stored measurement shows the gap closed. The gate cannot plan stage 2 until stage 1 has state, so the first pull request on a new fork is red on `02-activation` until this step is done.

8. **Stage 3, evidence store.** Apply `03-evidence-store`. The reports bucket's retention lock is permanent.

9. **(outside Terraform) Run the arm script again**, now that the function source bucket exists, so CI can read it. Same command as step 4.

10. **(outside Terraform) Load the control mappings** into Firestore. Run this again whenever `controls.json` changes.

    ```bash
    .venv/bin/python labs/04-evidence/seed_frameworks.py YOUR_PROJECT_ID
    ```

11. **(outside Terraform) Deal with the first real finding.** On my project, Google had granted `roles/editor` to two default service accounts when the first function was built, and `CHK-IAM-01` failed until I removed those grants. The commands are in `labs/04-evidence/README.md`.

12. **Stages 4 and 6.** Apply `04-reporting` and `06-enforcement`. Stage 5 is optional. Stage 6 starts in `report_only` on a new fork; the mode is the one line in `stages/06-enforcement/terraform.tfvars`.

13. **(outside Terraform) Add the ruleset** on `main`: require a pull request and the eight checks (`plan-and-check` for each of the seven stages, and `self-check`).

14. **Wait.** The schedule does the rest. Nothing below is run by hand.

## What runs, and when

Times are UTC.

| Job | When | What it does |
|---|---|---|
| `grc-collect-daily` | 06:00 daily | Runs the six checks and writes one result per check and resource |
| `grc-remediate-daily` | 06:30 daily | In `approve` mode, asks before fixing a public bucket |
| `grc-report-poam` | 07:00 daily | Writes the open findings to the locked bucket |
| `grc-report-sar`, `grc-report-ssp` | Mondays | Assessment report and OSCAL SSP |
| `grc-digest-weekly` | Mondays 09:00 | Optional Gemini digest |
| `drift` workflow | Scheduled for 10:00 daily. GitHub has started it later, between 18:36 and 23:40 | Plans every stage and reports a difference in an issue |
| `gate` workflow | Every pull request | Plans every stage and tests the plan against `policy/*.rego` |

To run a single check from a laptop without writing anything:

```bash
.venv/bin/python labs/02-toolkit/run_checks.py YOUR_PROJECT_ID CHK-STG-03
```

## Run history

Every run up to 2026-12-03 was started by hand while I built the pipeline. The schedule took over on 2026-12-04. As of 2026-12-08 the locked bucket holds:

| Report | Scheduled runs | Hand runs |
|---|---|---|
| POA&M | 5 (2026-12-04 to 2026-12-08) | 2 (2026-12-03) |
| SAR, SSP | 1 each (2026-12-07) | 1 each (2026-12-03) |
| Gemini digest | 1 (2026-12-07) | 1 (2026-12-03) |

The `drift` workflow ran on its schedule each day from 2026-12-04 to 2026-12-07 and found no drift.

## Accepting a finding for now

Add an entry to `functions/collector/exceptions.json` in a pull request, merge it, and apply `stages/03-evidence-store`. The fields and the three rules are in [`docs/CONTROLS.md`](docs/CONTROLS.md). The first entry is [pull request 6](https://github.com/joseruiz1571/cgegcp/pull/6): `CHK-STG-03` on the bucket Google creates for Cloud Functions source, accepted until 2027-01-02.

## Evidence

The proofs the rubric asks for, with what each one shows, are listed in [`evidence/README.md`](evidence/README.md):

- A delete refused by the locked reports bucket.
- `grc-reporter` refused a write to the evidence store.
- The gate failing a closed test pull request ([pull request 3](https://github.com/joseruiz1571/cgegcp/pull/3)).
- One POA&M line traced to its Firestore document and its asset record.
- The approve-and-fix drill on the schedule.

## What this does not prove

- **Independent review.** I write the change, accept the exception and merge the pull request. The record shows who and when.
- **Long-term retention.** The retention lock is the course's lab setting: one day. No one can delete or replace a report in its first 24 hours. After that, the project owner or `grc-builder` could delete it. Production would set this to its audit retention requirement.
- **That the evidence store was never edited.** Two service accounts can rewrite it and those writes are not logged. The reports in the locked bucket are the durable record.
- **That the remediator stays in its lane.** Its custom role is granted on the whole project and includes `storage.buckets.setIamPolicy`, so in principle it could widen its own access. This was reported by an outside review and not tried.
- **A long run history.** The schedule began 2026-12-04.

The full list is under Known limits in [`docs/CONTROLS.md`](docs/CONTROLS.md).

*Course material by the GRC Engineering Club · www.grcengclub.com*
