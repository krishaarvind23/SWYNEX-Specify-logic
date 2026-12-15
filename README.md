# Task 01: Specify Logic — Digital Controller (Simulated)

## 1. Overview & Original-to-Output Workflow
This repository specifies the combinational/synchronous logic for the simulated Digital Controller project based strictly on the supplied synthetic files (`practice-data.csv` and `data-dictionary.csv`).

**Workflow:**
1. Inspected `data-dictionary.csv` and `practice-data.csv` (16 synthetic test vectors `T01`–`T16`).
2. Derived the Boolean logic equation and full 16-row truth table from the supplied input-output mappings.
3. Defined clock, reset, and enable operating assumptions.
4. Validated the specification against normal, missing-input, and constraint-violation cases in `validation-results.csv`.

---

## 2. Data Dictionary & Signal Interface
| Field | Type / Width | Direction | Meaning / Description |
| :--- | :--- | :--- | :--- |
| `case_id` | Text (`T01`–`T16`) | Metadata | Synthetic test case identifier (preserved as text) |
| `reset` | 1-bit binary (`0`/`1`) | Input | Active-high reset (`1` forces output to `0`) |
| `enable` | 1-bit binary (`0`/`1`) | Input | Active-high controller enable (`0` disables output) |
| `input_a` | 1-bit binary (`0`/`1`) | Input | Primary logic operand A |
| `input_b` | 1-bit binary (`0`/`1`) | Input | Primary logic operand B |
| `expected_output` | 1-bit binary (`0`/`1`) | Output | Controller logic output |

---

## 3. Clock, Reset & Operating Assumptions
* **Reset Behavior (Active-High):** When `reset = 1`, `expected_output` is forced to `0` regardless of `enable`, `input_a`, or `input_b` (verified by `T09`–`T16`). Reset has the highest priority.
* **Enable Behavior (Active-High):** When `reset = 0` and `enable = 0`, the controller is disabled and `expected_output = 0` (verified by `T01`–`T04`).
* **Logic Function:** When `reset = 0` and `enable = 1`, the controller performs a logical `AND` between `input_a` and `input_b`:
  $$\text{expected\_output} = (\sim\text{reset}) \ \& \ \text{enable} \ \& \ \text{input\_a} \ \& \ \text{input\_b}$$
* **Clocking Assumption:** Because `practice-data.csv` does not include a separate `clk` column, each row represents a single steady-state evaluation cycle. In synchronous hardware implementation (Task 2), inputs are assumed to be sampled on the **rising edge of `clk` (`posedge clk`)** with synchronous active-high `reset`.
* **Missing/Invalid Data Handling:** Missing fields are never silently defaulted to `0`; any blank or non-binary (`∉ {0, 1}`) value is flagged as invalid during validation.

---

## 4. Complete Truth Table (`T01`–`T16`)
| `case_id` | `reset` | `enable` | `input_a` | `input_b` | `expected_output` | Functional Mode |
| :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| T01 | 0 | 0 | 0 | 0 | **0** | Disabled (`enable = 0`) |
| T02 | 0 | 0 | 0 | 1 | **0** | Disabled (`enable = 0`) |
| T03 | 0 | 0 | 1 | 0 | **0** | Disabled (`enable = 0`) |
| T04 | 0 | 0 | 1 | 1 | **0** | Disabled (`enable = 0`) |
| T05 | 0 | 1 | 0 | 0 | **0** | Enabled — AND low |
| T06 | 0 | 1 | 0 | 1 | **0** | Enabled — AND low |
| T07 | 0 | 1 | 1 | 0 | **0** | Enabled — AND low |
| **T08** | **0** | **1** | **1** | **1** | **1** | **Enabled — AND high (Active Output)** |
| T09 | 1 | 0 | 0 | 0 | **0** | Reset active (`reset = 1`) |
| T10 | 1 | 0 | 0 | 1 | **0** | Reset active (`reset = 1`) |
| T11 | 1 | 0 | 1 | 0 | **0** | Reset active (`reset = 1`) |
| T12 | 1 | 0 | 1 | 1 | **0** | Reset active (`reset = 1`) |
| T13 | 1 | 1 | 0 | 0 | **0** | Reset active (`reset = 1`) |
| T14 | 1 | 1 | 0 | 1 | **0** | Reset active (`reset = 1`) |
| T15 | 1 | 1 | 1 | 0 | **0** | Reset active (`reset = 1`) |
| T16 | 1 | 1 | 1 | 1 | **0** | Reset active (`reset = 1`) |

---

## 5. Setup & Limitations
* **Tools Used:** CSV data inspection, Boolean truth-table derivation, and manual/scripted vector verification on synthetic inputs only.
* **Limitations:**
  * Multi-cycle latency, propagation delay, and setup/hold timing margins are not represented in static CSV rows and will be modeled during RTL design and testbench simulation (Tasks 2–4).
  * Input vectors cover single-bit logic levels only; multi-bit bus widths are out of scope for this specification.
