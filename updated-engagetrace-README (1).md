# EngageTrace: Course-Context-Aware Detection of Sustained LMS Activity Declines

Code and aggregate results for the paper:

T. Oladipo, A. Chakma, S. Ramasamy Ramamurthy, and H. Kyeremateng-Boateng, "EngageTrace: Course-Context-Aware Detection of Sustained Learning Management System Activity Declines," IEEE International Conference on Intelligent Control and Information Processing (ICICIP), 2027.

EngageTrace flags a student whose weekly LMS activity has dropped and stayed low, while holding back flags in weeks when the whole course is quiet. The detector (CAP) compares each student with their own earlier weeks and with the course median in the same week.

## Download

The complete code and results are in the v1.0 release: open **Releases** on this page and download `updated-engagetrace.zip`, or go to https://github.com/Toladipo0115/updated-engagetrace/releases/tag/v1.0. The folders listed below are inside that zip.

## Contents

| Folder | Purpose |
| --- | --- |
| `research/` | Frozen validation, extension experiments, exact-cutoff and mechanism analyses, later stress tests, protocols and aggregate results. Start with `research/README.md`. |
| `legacy/` | Early controlled-evaluation and ablation scripts with their saved aggregate results. |
| `development_recovery/` | Recovery and verification code for the original development cohort, with aggregate reports only. |
| `requirements-complete.txt` | Verified Python 3.12 environment for the research code. |
| `SHA256SUMS.txt` | SHA-256 checksum of every file in this release. |

## Data

This repository does not contain the Open University Learning Analytics Dataset (OULAD), any database built from it, or any student-level file. Download OULAD from https://analyse.kmi.open.ac.uk/open-dataset and follow `research/DATA_SETUP.md`.

Cite the dataset as: J. Kuzilek, M. Hlosta, and Z. Zdrahal, "Open University Learning Analytics dataset," Scientific Data, vol. 4, 170171, 2017.

## Quick start

```bash
python3 -m venv .venv
. .venv/bin/activate
python3 -m pip install -r requirements-complete.txt
```

Then follow `research/README.md` to build the weekly activity database and run each experiment family.

## Verification

Rebuilding the weekly activity table from the public OULAD files gives 579,438 rows with content hash `e8ccef0302d04efa6eaf994741aa72be2d9286508d75e8a6240e0909c1ac6da0`, and rerunning `research/original-frozen-validation` reproduces the saved frozen-test results exactly.
