# CCP1-SmogCast-PDC

CCP-1 SmogCast, Phase 1 (Analyze and Baseline)

| Member | Roll number | Phase 1 responsibility |
|---|---|---|
| Muhammad Raman Asif | F2023266042 | Serial baseline, reference tests, measurements and model (A1.3, A1.4), report |
| Ahmed Tahir | F2023266219 | Problem formulation (A1.1) |
| Saqib Nazir | F2023266020 | Dependence analysis and decomposition design (A1.2) |

CC425 / CS4172 Parallel and Distributed Computing, Fall 2026, Section V12.
Instructor: Dr. Muhammad Asim Butt.

The report is `CCP1_SmogCast_Phase1_Report.pdf` (Word source alongside). This folder holds
the verified serial baseline and everything needed to reproduce every number in it.

## One command

```bash
./scripts/run_baseline.sh 5
```

This builds with `gcc -O2 -Wall -std=c11`, records the machine in `logs/machine.txt`, runs
both instructor reference tests, measures one core memory bandwidth, times S, M, L (6 h)
and XL (1 h) five times each, and writes `results/timings.csv` and `results/summary.csv`
(minimum and median). Needs gcc and python3. It takes about 5 minutes.

## Reference test by hand

```bash
gcc -O2 -Wall -std=c11 -o smog_serial src/smog_serial.c -lm
./smog_serial 120 32 mine_S.txt && python3 tools/compare.py reference/ref_S_n120_M32.txt mine_S.txt
./smog_serial 480 4  mine_M.txt && python3 tools/compare.py reference/ref_M_n480_M4.txt  mine_M.txt
```

Both print `RESULT: PASS` (prob_sum 212270 and 468429). Our files are identical to the
reference in every printed digit.

Evidence for the dependence analysis (must FAIL): `./smog_serial 120 32 bad.txt inplace`

## Contents

| Path | What it is |
|---|---|
| `src/smog_serial.c` | Serial baseline: time loop, 5 point upwind stencil, double buffering, 48 hour peak |
| `src/smog_common.h` | Instructor generator v1.1, included unchanged |
| `scripts/run_baseline.sh` | Build, verify, measure (methodology of report Section 3.3) |
| `tools/compare.py` | Instructor oracle v1.1, unchanged |
| `tools/bw_triad.c` | One core STREAM triad bandwidth (memory roof for the model) |
| `tools/work_table.c` | Rebuilds the handout work table from `make_grid` |
| `tools/digest.py` | 8 digit fingerprint of an output file (cross machine check) |
| `tools/smog_inputs.c` | Instructor CSV writer, unchanged |
| `reference/` | Instructor reference outputs |
| `logs/` | Raw output: verification, timings, in place failure, gprof profiles, laptop runs |
| `results/` | timings.csv, summary.csv, work_table.csv, laptop timings and predictions |

## Machines used

Workspace: Intel Xeon @ 2.10 GHz, 2 cores, 260 MB L3, gcc 13.3.0. Laptop (extra data):
Intel Core Ultra 7 155H, 4 vCPU Linux VM, gcc 11.4.0. The course platform is not yet named
in the specification; timings there will replace ours.

## AI assistance (disclosure required by the CCP integrity rules)

An AI assistant (Claude, by Anthropic) was used in Phase 1. What we asked it, in order:

1. Explain the CCP handout, the v1.1 specification and the instructor kit, and list what Phase 1 requires.
2. Read Lectures 1, 2, 3 and 5 and Lab Manual 1, and follow their notation and workflow.
3. Write the serial baseline (`src/smog_serial.c`) and debug it until `compare.py` passed on S and M.
4. Write the helper tools and scripts (`run_baseline.sh`, `bw_triad.c`, `work_table.c`, `digest.py`) and run the timings and the gprof profile.
5. Draft the Phase 1 report (A1.1 to A1.4) from those measurements.

All numbers come from running this code; none were typed in by hand. Every team member is
responsible for explaining every submitted line in the oral defense.

## Sources reused

`smog_common.h`, `compare.py`, `smog_inputs.c` and the reference files are the instructor's
kit. The timing script follows `run_scaling.sh` from Lab Manual 1. No other code was copied.
