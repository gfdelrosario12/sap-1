# ALU Test Results Report

**Simulator:** Logisim 2.7.1 (`logisim -tty table`)  
**Testbench Circuit:** [ALU_Testbench.circ](file:///home/gladwin/Documents/pagaaral/logism%202/ALU_Implementation/tests/ALU_Testbench.circ)  
**Datapath Integration Testbench:** [CPU_ALU_Bus_Test.circ](file:///home/gladwin/Documents/pagaaral/logism%202/ALU_Implementation/tests/CPU_ALU_Bus_Test.circ)

All 12 required ALU test cases, the tri-state output-enable (`Eu=0`) test, and the Accumulator / B Register / Common Bus datapath tests were **actually simulated** using Logisim 2.7.1's CLI simulator.

---

## 1. Independent ALU Testbench Results (`ALU_Testbench.circ`)

Command executed:
```bash
logisim -tty table "ALU_Implementation/tests/ALU_Testbench.circ"
```

| Test | A (Dec / Bin) | B (Dec / Bin) | `Su` (Op) | `Eu` | Expected Result (Dec / Bin) | Actual Result (Bin / Dec) | `Zero` | `Cout` | Status |
|---:|---|---|---:|---:|---|---|---:|---:|---|
| 1 | 3 (`0011`) | 2 (`0010`) | `0` (ADD) | `1` | 5 (`0101`) | `0101` (5) | `0` | `0` | **PASS** |
| 2 | 7 (`0111`) | 2 (`0010`) | `0` (ADD) | `1` | 9 (`1001`) | `1001` (9) | `0` | `0` | **PASS** |
| 3 | 10 (`1010`) | 4 (`0100`) | `0` (ADD) | `1` | 14 (`1110`) | `1110` (14) | `0` | `0` | **PASS** |
| 4 | 15 (`1111`) | 1 (`0001`) | `0` (ADD) | `1` | 0 (`0000`) | `0000` (0) | `1` | `1` | **PASS** |
| 5 | 14 (`1110`) | 2 (`0010`) | `0` (ADD) | `1` | 0 (`0000`) | `0000` (0) | `1` | `1` | **PASS** |
| 6 | 7 (`0111`) | 3 (`0011`) | `1` (SUB) | `1` | 4 (`0100`) | `0100` (4) | `0` | `1` | **PASS** |
| 7 | 5 (`0101`) | 5 (`0101`) | `1` (SUB) | `1` | 0 (`0000`) | `0000` (0) | `1` | `1` | **PASS** |
| 8 | 3 (`0011`) | 5 (`0101`) | `1` (SUB) | `1` | 14 (`1110`) | `1110` (14) | `0` | `0` | **PASS** |
| 9 | 0 (`0000`) | 0 (`0000`) | `0` (ADD) | `1` | 0 (`0000`) | `0000` (0) | `1` | `0` | **PASS** |
| 10 | 15 (`1111`) | 15 (`1111`) | `0` (ADD) | `1` | 14 (`1110`) | `1110` (14) | `0` | `1` | **PASS** |
| 11 | 15 (`1111`) | 1 (`0001`) | `1` (SUB) | `1` | 14 (`1110`) | `1110` (14) | `0` | `1` | **PASS** |
| 12 | 0 (`0000`) | 1 (`0001`) | `1` (SUB) | `1` | 15 (`1111`) | `1111` (15) | `0` | `0` | **PASS** |
| 13 (Tri-state) | 7 (`0111`) | 2 (`0010`) | `0` (ADD) | `0` | Hi-Z (`xxxx`) | `xxxx` (Hi-Z) | `0` | `0` | **PASS** |

### Notes on `Cout` and `Zero` Flags
- **`Zero`:** `1` whenever the 4-bit internal sum/difference is `0000` (independent of `Eu`).
- **`Cout`:**
  - During **ADD** (`Su = 0`): `Cout = 1` indicates unsigned 4-bit overflow (carry out of bit 3, e.g., `15 + 1`, `14 + 2`, `15 + 15`).
  - During **SUB** (`Su = 1`): `Cout = 1` indicates `A >= B` (no borrow), and `Cout = 0` indicates `A < B` (borrow occurred, two's-complement negative result, e.g., `3 - 5 = 14`, `0 - 1 = 15`).

---

## 2. Integrated Datapath & Common Bus Test Results (`CPU_ALU_Bus_Test.circ`)

Command executed:
```bash
logisim -tty table "ALU_Implementation/tests/CPU_ALU_Bus_Test.circ"
```

| Cycle | Action Tested | `A_Out` | `B_Out` | `Common_Bus` | Status |
|---:|---|---|---|---|---|
| 0 | Clear (`CLR = 1`) | `0000` | `0000` | `xxxx` (Hi-Z) | **PASS** |
| 1 | Drive `7` (`0111`) onto Bus with `~La = 0` | `0000` | `0000` | `0111` | **PASS** |
| 2 | Rising `CLK` loads `7` into `Accumulator`; drive `11` (`1011`) with `~La = 1`, `~Lb = 0` | `0111` | `0000` | `1011` | **PASS** |
| 3 | `Accumulator` retains `7` (`~La = 1`); `B_Register` loads `11`; `ALU` executes `7 + 11 = 2` (`Su = 0, Eu = 1`) | `0111` | `1011` | `0010` | **PASS** |
| 4 | Rising `CLK` with `~La = 0` loads `ALU` result `2` into `Accumulator`; `ALU` executes `2 - 11 = 7` (`Su = 1, Eu = 1`) | `0010` | `1011` | `0111` | **PASS** |
| 5 | Rising `CLK` with `~La = 0` loads `ALU` result `7` into `Accumulator`; `Ea = 1, Eu = 0` drives `Accumulator` onto Bus | `0111` | `1011` | `0111` | **PASS** |
| 6 | Idle (`Ea = 0, Eu = 0, BusEn = 0`) -> Bus returns to Hi-Z | `0111` | `1011` | `xxxx` | **PASS** |

---

## 3. Full CPU File Verification (`FINAL-ACTIVITY-CAO_ALU.circ`)

- **Wire Geometry Check (Python XML inspection):** Passed — zero diagonal wires, zero overlapping collinear wires.
- **Logisim 2.7.1 Load & Simulation Check (`logisim -tty table`):** Loaded cleanly with zero exceptions or bit-width mismatch errors; initial state verified (`ACC_Out = 0000`, `B_Reg_Out = 0000`, `Common_Bus_Out = xxxx`).
- **Control Matrix Polarity Check (Logical Inspection of `main`):**
  - `~La` (NOR gate) = active-low load Accumulator
  - `Ea` (AND gate) = active-high Accumulator output enable
  - `Su` (AND gate) = active-high Subtract (`0` = ADD, `1` = SUB)
  - `Eu` (OR gate) = active-high ALU output enable
  - `~Lb` (NOR gate) = active-low load B Register
  - `Ea` and `Eu` are never asserted in the same T-state, preventing Common Bus contention.
