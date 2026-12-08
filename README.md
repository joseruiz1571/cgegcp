# cgegcp: a GRC evidence pipeline on Google Cloud

**Tenancy statement: this pipeline runs in one Google Cloud project on a personal @gmail.com account, with no Organization above it.** Nothing here needs an Organization, and no organization policy applies to the project.

This is my capstone for **Certified GRC Engineer, GCP Specialty (CGE-GCP)** from the GRC Engineering Club Training Academy. It is a fork of [GRCEngClub/cgegcp](https://github.com/GRCEngClub/cgegcp), deployed in my own project and extended.

The pipeline collects facts about a cloud project every day, stores them as evidence, and writes its reports from that evidence and nothing else.

## What is mine and what is the course's

The seven stages (0 to 6), the five starter checks, the gate rules and the lab guides come from the course repo. I deployed them and did not write them.

What I added:

| Addition | Where | Why |
|---|---|---|
| `CHK-STG-03`: public access prevention is enforced on every bucket | `functions/collector/checks.py` | My discovery stage counted a bucket as missing a guardrail while my daily evidence said every bucket passed. No starter check read that setting. |
| A dated exception register | `functions/collector/exceptions.json` | Some findings should not be fixed the same day. A decision to wait is recorded with a reason, a source, a name and an end date. The finding stays a `fail`. |
| Three POA&M columns for that decision | `functions/reports/main.py` | So a report shows the decision beside the finding. |
| One open drift issue at a time | `.github/workflows/drift.yml` | The starter opened a new issue every night for the same drift. |
| A ruleset on `main` | GitHub repository settings | The gate was advisory. Now a merge needs a pull request and all eight checks. |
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

Each stage is its own Terraform root with its own state. The checks and their control mappings are in [`docs/CONTROLS.md`](docs/CONTROLS.md). Diagrams from the course are in [`docs/diagrams/`](docs/diagrams/README.md).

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

12. **Stages 4 and 6.** Apply `04-reporting` and `06-enforcement`. Stage 5 is optional. Stage 6 starts in `report_only`; the mode is the one line in `stages/06-enforcement/terraform.tfvars`.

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
| `drift` workflow | Scheduled for 10:00 daily. GitHub started it between 18:36 and 18:50 on 2026-12-04 to 2026-12-06 | Plans every stage and reports a difference in an issue |
| `gate` workflow | Every pull request | Plans every stage and tests the plan against `policy/*.rego` |

To check a single check from a laptop without writing anything:

```bash
.venv/bin/python labs/02-toolkit/run_checks.py YOUR_PROJECT_ID CHK-STG-03
```

## Accepting a finding for now

Add an entry to `functions/collector/exceptions.json` in a pull request, merge it, and apply `stages/03-evidence-store`. The fields and the three rules are in [`docs/CONTROLS.md`](docs/CONTROLS.md). The first entry is [pull request 6](https://github.com/joseruiz1571/cgegcp/pull/6).

## Evidence

The proofs the rubric asks for, with what each one shows, are listed in [`evidence/README.md`](evidence/README.md).

## What this does not prove

- **Independent review.** I write the change, accept the exception and merge the pull request. The record shows who and when.
- **That the evidence store was never edited.** Two service accounts can rewrite it and those writes are not logged. The reports in the locked bucket are the durable record.
- **A long run history.** Every run up to 2026-12-03 was started by hand while building. Scheduled runs began 2026-12-04, so the scheduled history is only as long as the days since then.

The full list is under Known limits in [`docs/CONTROLS.md`](docs/CONTROLS.md).

*Course material by the GRC Engineering Club · www.grcengclub.com*
