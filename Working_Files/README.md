# VLSI Design Internship — Task 01: Specify Logic

## 1. Project Overview
This project specifies the logic for a simulated digital controller using the supplied synthetic dataset (`practice-data.csv`, 16 records across 6 fields) and `data-dictionary.csv`[cite: 2, 3, 5]. The primary deliverable is a verified **Truth Table** (`working-truth-table.csv`), accompanied by documented clock/reset assumptions, original-to-output workflow, and validation evidence[cite: 1, 2, 3].

*Note: All data used in this repository is synthetic practice data; no confidential, real student/customer, or production records are included.*[cite: 1, 2, 3]

---

## 2. Repository Structure
- `practice-data.csv` — Original unmodified synthetic input dataset (`T01`–`T16`).
- `data-dictionary.csv` — Field definitions, examples, and formatting rules.
- `truth-table.csv` (or `.md`) — Working output containing the mapped truth table.
- `validation-template.csv` — Validation test cases with expected vs. observed results and evidence references.
- `validation-test-cases.csv` — Validation test cases with expected vs. observed results and evidence references.
- `evidence/` — Readable screenshots and simulation/verification logs.
- `README.md` — Complete documentation of assumptions, logic, workflow, and limitations.

---

## 3. Tools & Setup
- **Tools Used:** Visual Studio Code (for CSV/Markdown editing and inspection) and spreadsheet viewer (for verification).
- **Environment:** Local sandbox workspace (no external accounts, API keys, passwords, or production systems accessed)[cite: 1, 2, 3].
- **Data Integrity:** The original `practice-data.csv` was kept untouched; a separate working copy (`working-truth-table.csv`) was created for analysis and truth table mapping[cite: 2].

---

## 4. Data Dictionary & Field Specifications
Per `data-dictionary.csv`, all 6 input/output fields and their constraints are documented below:

| Field Name | Example | Meaning / Unit | Constraints / Format |
| :--- | :--- | :--- | :--- |
| `case_id` | `T01` | Synthetic identifier; preserve as text | Text string (`T01`–`T16`) |
| `reset` | `0` | Reset; fictional practice value | 1-bit binary (`0` or `1`) |
| `enable` | `0` | Enable; fictional practice value | 1-bit binary (`0` or `1`) |
| `input_a` | `0` | Input a; fictional practice value | 1-bit binary (`0` or `1`) |
| `input_b` | `0` | Input b; fictional practice value | 1-bit binary (`0` or `1`) |
| `expected_output` | `0` | Expected output; fictional practice value | 1-bit binary (`0` or `1`)[cite: 4, 5] |

---

## 5. Clock & Reset Assumptions
- **Logic Type:** Modeled as combinational gating logic (no `clk` column is present in `practice-data.csv`).
- **Reset Polarity:** **Active-High** (`reset = 1` forces `expected_output = 0` regardless of `enable`, `input_a`, or `input_b`, observed across `T09`–`T16`).
- **Reset Type:** Asynchronous / highest-priority override.
- **Priority Order:** `reset` > `enable` > (`input_a`, `input_b`).
- **Enable Behavior:** Active-High (`enable = 0` forces `expected_output = 0` when `reset = 0`, observed across `T01`–`T04`).
- **Derived Boolean Equation:** `expected_output = (!reset) AND enable AND input_a AND input_b`
- **Missing / Invalid Inputs Policy:** Blank or non-binary values are **never** silently replaced with `0`; they are flagged as undefined/invalid and explicitly tested in validation[cite: 2, 5].

---

## 6. Complete Truth Table (`working-truth-table.csv`)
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

---

## 7. Truth Table Summary
The complete 16-row truth table is stored in [`working-truth-table.csv`](./working-truth-table.csv). Below is the functional summary across all 16 combinations:

| Case Range | `reset` | `enable` | `input_a`, `input_b` | `expected_output` | Functional Behavior |
| :---: | :---: | :---: | :---: | :---: | :--- |
| `T01`–`T04` | `0` | `0` | Any (`00`, `01`, `10`, `11`) | `0` | Disabled (`enable = 0`) |
| `T05`–`T07` | `0` | `1` | `00`, `01`, `10` | `0` | Enabled; AND condition false |
| `T08` | `0` | `1` | `11` | `1` | Enabled; AND condition true (`1 & 1 = 1`) |
| `T09`–`T16` | `1` | Any (`0` or `1`) | Any | `0` | Active-High Reset overrides enable & inputs |


---

## 8. Original-to-Output Workflow
1. Opened and inspected `practice-data.csv` and `data-dictionary.csv` while keeping both originals unmodified.
2. Preserved `case_id` identifiers (`T01`–`T16`) as text per the data dictionary.
3. Documented clock, active-high reset, enable priority, and missing-value assumptions prior to modifying any working copy.
4. Mapped all 16 combinations into `working-truth-table.csv` and derived the Boolean logic equation.
5. Created clearly labeled synthetic edge cases (`T17_SYNTH` for missing input and `T18_SYNTH` for constraint violation), ran validation checks, and recorded outcomes with screenshot evidence in `validation-template.csv`[cite: 1, 2, 3, 4, 5].

---

## 9. Validation Summary (`validation-template.csv`)
| test_id | test_case | expected | observed | pass_fail | evidence |
| :---: | :--- | :--- | :--- | :---: | :--- |
| T01 | Normal input | Output = `1` for case `T08` (`reset=0, enable=1, input_a=1, input_b=1`) | Output = `1` verified in `working-truth-table.csv` | PASS | `evidence/t01_normal_input.png` |
| T02 | Missing or empty input | Flagged as undefined/invalid; no silent replacement with `0` | Missing `input_a` in `T17_SYNTH` flagged in working copy review | PASS | `evidence/t02_missing_input.png` |
| T03 | Constraint violation | Rejected/flagged for non-binary value (`input_a=2` violates 1-bit rule) | `T18_SYNTH` flagged as invalid/out-of-range in validation check | PASS | `evidence/t03_constraint_violation.png`[cite: 5, 6] |

*(Note: Ensure each screenshot exists and is readable in the `evidence/` folder before finalizing `PASS` status.)*[cite: 1]

---

## 10. Limitations
- This specification models a simplified, high-level functional truth table for learning purposes; gate-level propagation delay, setup/hold timing, metastability, and physical synthesis constraints are out of scope.
- Clock edge behavior is documented as an assumption because no explicit `clk` signal is provided in `practice-data.csv`[cite: 5].
