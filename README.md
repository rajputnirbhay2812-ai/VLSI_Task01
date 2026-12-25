# VLSI Design Internship — Task 01: Specify Logic

Simulated digital controller logic specification for **Swynex Technologies (Grow Curriculum V2 — Task 01)**, built from synthetic practice data (`practice-data.csv` and `data-dictionary.csv`) with a verified truth table, clock/reset assumptions, workflow documentation, and validation evidence[cite: 1, 2, 3, 4, 5].

## Repository Contents

* `data/practice-data.csv` — Original unmodified synthetic input dataset (`T01`–`T16`, 6 fields)
* `data/data-dictionary.csv` — Field definitions, examples, and text-preservation rules
* `working-truth-table.csv` — Working truth table covering all 16 input combinations
* `validation-template.csv` — Validation test cases (`T01`–`T03`) recording expected vs. observed outcomes
* `validation-test-cases.csv` — Validation test cases with expected vs. observed results and evidence references.
* `evidence/` — Readable screenshots and test logs backing each validation case
* `README.md` — Project overview, logic specification, reproducibility notes, and hygiene checks[cite: 1, 2, 3, 4, 5, 6]

## Data Dictionary & Field Constraints

| Field | Example | Meaning / Unit | Constraint |
| :--- | :--- | :--- | :--- |
| `case_id` | `T01` | Synthetic identifier; preserve as text | String (`T01`–`T16`) |
| `reset` | `0` | Reset; fictional practice value | 1-bit binary (`0` or `1`) |
| `enable` | `0` | Enable; fictional practice value | 1-bit binary (`0` or `1`) |
| `input_a` | `0` | Input a; fictional practice value | 1-bit binary (`0` or `1`) |
| `input_b` | `0` | Input b; fictional practice value | 1-bit binary (`0` or `1`) |
| `expected_output` | `0` | Expected output; fictional practice value | 1-bit binary (`0` or `1`)[cite: 4, 5] |

## Clock & Reset Assumptions

* **Logic model:** Combinational gating specification (`practice-data.csv` provides no `clk` column)[cite: 5]
* **Reset behavior:** Active-high (`reset = 1` overrides `enable`, `input_a`, and `input_b` to force `expected_output = 0`, observed across `T09`–`T16`)[cite: 5]
* **Enable behavior:** Active-high (`enable = 0` with `reset = 0` forces `expected_output = 0`, observed across `T01`–`T04`)[cite: 5]
* **Priority order:** `reset` > `enable` > (`input_a`, `input_b`)
* **Derived equation:** `expected_output = (!reset) AND enable AND input_a AND input_b`
* **Missing / invalid data:** Blank or non-binary fields are never silently replaced with `0`; they are flagged as undefined/invalid and checked in validation[cite: 1, 2]

## Truth Table

Complete Truth Table (`working-truth-table.csv`)
| case_id | reset | enable | input_a | input_b | expected_output | Functional State |
| :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| T01 | 0 | 0 | 0 | 0 | 0 | Disabled (`enable=0`) |
| T02 | 0 | 0 | 0 | 1 | 0 | Disabled (`enable=0`) |
| T03 | 0 | 0 | 1 | 0 | 0 | Disabled (`enable=0`) |
| T04 | 0 | 0 | 1 | 1 | 0 | Disabled (`enable=0`) |
| T05 | 0 | 1 | 0 | 0 | 0 | Enabled; AND condition false |
| T06 | 0 | 1 | 0 | 1 | 0 | Enabled; AND condition false |
| T07 | 0 | 1 | 1 | 0 | 0 | Enabled; AND condition false |
| T08 | 0 | 1 | 1 | 1 | 1 | Enabled; AND condition true (`1 & 1 = 1`) |
| T09 | 1 | 0 | 0 | 0 | 0 | Active-High Reset (`reset=1`) |
| T10 | 1 | 0 | 0 | 1 | 0 | Active-High Reset (`reset=1`) |
| T11 | 1 | 0 | 1 | 0 | 0 | Active-High Reset (`reset=1`) |
| T12 | 1 | 0 | 1 | 1 | 0 | Active-High Reset (`reset=1`) |
| T13 | 1 | 1 | 0 | 0 | 0 | Active-High Reset overrides enable |
| T14 | 1 | 1 | 0 | 1 | 0 | Active-High Reset overrides enable |
| T15 | 1 | 1 | 1 | 0 | 0 | Active-High Reset overrides enable |
| T16 | 1 | 1 | 1 | 1 | 0 | Active-High Reset overrides enable & inputs[cite: 5] |

## Truth Table Summary

Full 16-row mapping lives in [`working-truth-table.csv`](./working-truth-table.csv).

| Case Range | `reset` | `enable` | `input_a`, `input_b` | `expected_output` | Behavior |
| :--- | :---: | :---: | :---: | :---: | :--- |
| `T01`–`T04` | `0` | `0` | `00`, `01`, `10`, `11` | `0` | Disabled |
| `T05`–`T07` | `0` | `1` | `00`, `01`, `10` | `0` | Enabled; AND condition false |
| `T08` | `0` | `1` | `11` | `1` | Enabled; AND condition true |
| `T09`–`T16` | `1` | `0` or `1` | Any | `0` | Active-high reset override[cite: 5] |

## Reproducibility & Workflow

1. Inspect `data/practice-data.csv` and `data/data-dictionary.csv` in a local sandbox without altering the originals[cite: 2, 3].
2. Keep `case_id` formatted as text (`T01`–`T16`) and record assumptions before editing[cite: 2, 4, 5].
3. Generate and verify `working-truth-table.csv` against the Boolean equation above[cite: 1, 2, 5].
4. Run validation cases in `validation-template.csv` and save matching screenshots/logs under `evidence/`[cite: 1, 2, 6].

## Validation Summary

| `test_id` | Test Case | Expected | Observed | Status | Evidence |
| :--- | :--- | :--- | :--- | :---: | :--- |
| `T01` | Normal input | `1` for `T08` (`0,1,1,1`) | `1` verified in working table | `PASS` | `evidence/t01_normal_input.png` |
| `T02` | Missing or empty input | Flagged; no silent `0` replacement | Missing `input_a` flagged in review | `PASS` | `evidence/t02_missing_input.png` |
| `T03` | Constraint violation | Rejected/flagged for non-binary input | Out-of-range check flagged | `PENDING` | `evidence/t03_constraint_violation.log`[cite: 1, 2, 5, 6] |

## Limitations & Hygiene

* **Scope limits:** High-level functional specification only; propagation delay, setup/hold timing, metastability, and synthesis constraints are out of scope.
* **Submission hygiene:** Synthetic practice inputs only — no passwords, API keys, credentials, or real personal/production records are stored in this repository[cite: 1, 2, 3].
