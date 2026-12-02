# EngageTrace: Course-Context-Aware Detection of Sustained LMS Activity Declines

Code and aggregate results for the paper:

T. Oladipo, A. Chakma, S. Ramasamy Ramamurthy, and H. Kyeremateng-Boateng, "EngageTrace: Course-Context-Aware Detection of Sustained Learning Management System Activity Declines," IEEE International Conference on Intelligent Control and Information Processing (ICICIP), 2027.

EngageTrace flags a student whose weekly LMS activity has dropped and stayed low, while holding back flags in weeks when the whole course is quiet. The detector (CAP) compares each student with their own earlier weeks and with the course median in the same week.

## Contents

| Folder | Purpose |
| --- | --- |
| `research/` | Frozen validation, extension experiments, exact-cutoff and mechanism analyses, later stress tests, protocols and aggregate results. Start with `research/README.md`. |
| `application/` | The working EngageTrace application: Python/SQLite service, browser dashboard, demo data and tests. Start with `application/README.md`. |
| `legacy/` | Early controlled-evaluation and ablation scripts with their saved aggregate results. |
| `development_recovery/` | Recovery and verification code for the original development cohort, with aggregate reports only. |
| `requirements-complete.txt` | Verified Python 3.12 environment for the research code. |

## Data

This repository does not contain the Open University Learning Analytics Dataset (OULAD), any database built from it, or any student-level file. Download OULAD from https://analyse.kmi.open.ac.uk/open-dataset and follow `research/DATA_SETUP.md`. The files under `application/examples/` are small synthetic demonstration data, not real students.

Cite the dataset as: J. Kuzilek, M. Hlosta, and Z. Zdrahal, "Open University Learning Analytics dataset," Scientific Data, vol. 4, 170171, 2017.

## Quick start

Research code:

```bash
python3 -m venv .venv
. .venv/bin/activate
python3 -m pip install -r requirements-complete.txt
```

Then follow `research/README.md` to build the weekly activity database and run each experiment family.

Application with demo data:

```bash
cd application
sh run_engagetrace.sh
```

On Windows, run `run_engagetrace.bat`, then open http://127.0.0.1:8000.
