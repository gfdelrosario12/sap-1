# SAP-1 CPU Complete Laboratory Testing Guide (Logisim 2.7.1)

**Target Circuit:** [FINAL-ACTIVITY-CAO_ALU_VERIFIED.circ](file:///home/gladwin/Documents/pagaaral/logism%202/ALU_Implementation/FINAL-ACTIVITY-CAO_ALU_VERIFIED.circ)  
**Quick Reference:** [SAP1_CPU_QUICK_REFERENCE.md](file:///home/gladwin/Documents/pagaaral/logism%202/ALU_Implementation/tests/SAP1_CPU_QUICK_REFERENCE.md)  
**Ready-to-Load RAM Programs:** [SAP1_CPU_RAM_PROGRAMS.md](file:///home/gladwin/Documents/pagaaral/logism%202/ALU_Implementation/tests/SAP1_CPU_RAM_PROGRAMS.md)

---

## 0. Before You Begin: How This CPU Works in Logisim 2.7.1

### Supported Instruction Set (Verified from `Instruction Decoder` in `main`)
Your CPU uses **4-bit opcodes** (upper 4 bits of each 8-bit RAM byte) and **4-bit addresses** (lower 4 bits):

| Instruction | Opcode (Binary) | Opcode (Hex) | Meaning |
|---|---|---|---|
| `LDA addr` | `1011` | `B` | Load `RAM[addr]` (lower 4 bits) into `Accumulator` |
| `ADD addr` | `0101` | `5` | Load `RAM[addr]` into `B_Register`, then `Accumulator ← Accumulator + B_Register` |
| `SUB addr` | `0111` | `7` | Load `RAM[addr]` into `B_Register`, then `Accumulator ← Accumulator - B_Register` |
| `OUT` | `0000` | `0` | Copy `Accumulator` to `OUT_Register` and update the `Hex Digit Display` |
| `HLT` | `0100` | `4` | Set `HALT = 1`, which gates off `CLK` and stops instruction execution |

> [!NOTE]
> **RAM Capacity:** `4-bit` address (`0`–`F`, 16 bytes) × `8-bit` data.  
> **Timing Sequence:** Every instruction runs through **6 timing states (`T1`–`T6`)** controlled by `ring-counter`.  
> **Manual Clock Stepping (`Ctrl+T`):** In Logisim, `Ctrl+T` (`Simulate → Tick Once`) toggles `Master_CLK` **half a cycle** (`0 → 1`, then `1 → 0`):
> - **Odd tick (`Master_CLK: 0 → 1`):** `ring-counter` advances to the next state (`T1`, `T2`, `T3`, `T4`, `T5`, `T6`) and the Control Matrix activates the bus drivers.
> - **Even tick (`Master_CLK: 1 → 0`):** `CLK_N` rises and the target register (`MAR_Reg`, `IR`, `Accumulator`, `B_Register`, `OUT_Register`, `PC`) latches the data from `Common_Bus`.
> - Therefore, **1 full clock cycle (`T_n`) = 2 `Ctrl+T` presses**.

---

## Standard Setup Procedure (Repeat Before Each Test)

1. Open Logisim 2.7.1 and open **`ALU_Implementation/FINAL-ACTIVITY-CAO_ALU_VERIFIED.circ`**.
2. Confirm **`Simulate → Simulation Enabled`** (`Ctrl+E`) is checked.
3. Locate the **RAM** component in `main` (lower-left area). Right-click it → **`Edit Contents...`**.
4. Click each address cell you want to edit, type the **2-digit hex value** (e.g., `B9`), and press `Enter`. Leave unused addresses as `00`. Click **`Close Window`**.
5. Select the **Poke Tool** (hand icon).
6. **Reset the CPU:** Click **`Master_CLR`** (next to `Master_CLK` in the Datapath area) to set it to `1`, then click it again to return it to `0`.
7. Make sure **`Simulate → Ticks Enabled`** (`Ctrl+K`) is **OFF** when stepping manually with **`Ctrl+T`**, or press **`Ctrl+K`** to auto-run until `HLT`.

---

## Test 1: Basic RAM-to-Accumulator Transfer

### A. Test Information
- **Purpose:** Verify that the CPU can fetch an instruction, decode `LDA`, read an operand from RAM, and store it in the `Accumulator`.
- **Components Tested:** `PC`, `MAR_Reg`, `RAM`, `IR`, `Instruction Decoder`, `Control Matrix`, `Common_Bus`, `Accumulator`.
- **Why It Matters:** Every arithmetic program starts by loading data from RAM into the `Accumulator`.

### B. RAM Initialization
| Address | Hex | Binary | Description |
|---:|---|---|---|
| `0` | `B9` | `1011 1001` | Instruction: `LDA [9]` |
| `1` | `00` | `0000 0000` | Instruction: `OUT` |
| `2` | `40` | `0100 0000` | Instruction: `HLT` |
| `9` | `06` | `0000 0110` | Data operand: `6` |

### C. Clock-by-Clock Execution (Instruction 0: `LDA [9]`)
| Cycle (2 × `Ctrl+T`) | State | Operation | What You Should See |
|---:|---|---|---|
| 1 | `T1` | `Ep=1`, `~Lm=0`: `PC` (`0000`) → `Common_Bus` → `MAR_Reg` | `Common_Bus_Out = 0000`; on falling edge `MAR_Reg` latches `0000` |
| 2 | `T2` | `Cp=1`: `PC` increments | `PC Output` becomes `0001` |
| 3 | `T3` | `~CE=0`, `~Li=0`: `RAM[0]` (`B9`) → `IR` | `RAM Bus = 1011 1001`, `Common_Bus_Out = 1001`; on falling edge `IR` latches `B9` |
| 4 | `T4` | `LDA` decoded: `~Ei=0`, `~Lm=0`: `IR[3:0]` (`9`) → `MAR_Reg` | `Common_Bus_Out = 1001` (`9`); on falling edge `MAR_Reg` latches `1001` |
| 5 | `T5` | `~CE=0`, `~La=0`: `RAM[9]` (`06`) → `Common_Bus` → `Accumulator` | `Common_Bus_Out = 0110` (`6`); on falling edge **`ACC_Out = 0110` (`6`)** |
| 6 | `T6` | Idle (No-Op for `LDA`) | `ACC_Out` **retains `0110` (`6`)**; `Common_Bus_Out = xxxx` |

### D. Expected Visual Results (After Cycle 5)
```text
MAR_Reg:      1001 (9)
RAM[9]:       0000 0110 (0x06)
Common_Bus:   0110 (6) during T5, then xxxx (Hi-Z) in T6
ACC_Out:      0110 (6)
```

### E. Explanation
If `ACC_Out` shows `0110` (`6`), `PC → MAR_Reg → RAM → IR → Decoder → Control Matrix → Common_Bus → Accumulator` all work. If `ACC_Out` stays `0000`, check `~CE`, `~La`, and `MAR_Reg`.

---

## Test 2: Accumulator-to-Output Transfer

### A. Test Information
- **Purpose:** Verify that `Accumulator` drives `Common_Bus` during `OUT` (`Ea=1`) and `OUT_Register` latches it (`~Lo=0`) to update `Hex Digit Display`.
- **Components Tested:** `Accumulator`, `Common_Bus`, `OUT_Register`, `OUT_Display`, `Hex Digit Display`.

### B. RAM Initialization
Use the same RAM table as **Test 1** (`0: B9`, `1: 00`, `2: 40`, `9: 06`).

### C. Clock-by-Clock Execution (Instruction 1: `OUT`, Cycles 7–12)
| Cycle | State | Operation | What You Should See |
|---:|---|---|---|
| 7 | `T1` | `PC` (`0001`) → `MAR_Reg` | `Common_Bus_Out = 0001` |
| 8 | `T2` | `PC` increments to `0010` | `PC Output = 0010` |
| 9 | `T3` | `RAM[1]` (`00`) → `IR` | `IR` latches `0000 0000` (`OUT`) |
| 10 | `T4` | `Ea=1`, `~Lo=0`: `Accumulator` (`6`) → `Common_Bus` → `OUT_Register` | `Common_Bus_Out = 0110`; on falling edge **`OUT_Display = 0110`**, **`Hex Digit Display = 6`** |
| 11–12 | `T5`–`T6` | Idle | `ACC_Out = 0110`, `OUT_Display = 0110`, `Hex Digit Display = 6` |

### D. Explanation
The `Hex Digit Display` only updates when `OUT_Register` clocks in `Common_Bus` (`~Lo=0` at `T4` of `OUT`), so intermediate bus activity (like addresses during `T1`/`T4`) never flickers on the display.

---

## Test 3: Basic Addition (`3 + 2 = 5`)

### A. Test Information
- **Purpose:** Verify `LDA → ADD → OUT → HLT` end-to-end.
- **Components Tested:** `Accumulator`, `B_Register`, `ALU` (`Su=0`, `Eu=1`), `Common_Bus`, `OUT_Register`, `Hex Digit Display`.

### B. RAM Initialization
| Address | Hex | Binary | Description |
|---:|---|---|---|
| `0` | `B9` | `1011 1001` | `LDA [9]` (load `3`) |
| `1` | `5A` | `0101 1010` | `ADD [A]` (add `2`) |
| `2` | `00` | `0000 0000` | `OUT` |
| `3` | `40` | `0100 0000` | `HLT` |
| `9` | `03` | `0000 0011` | Operand `A = 3` |
| `A` | `02` | `0000 0010` | Operand `B = 2` |

### C. Key Execution Milestones (`ADD [A]` = Cycles 7–12)
- **Cycles 1–6 (`LDA [9]`):** `ACC_Out` becomes `0011` (`3`).
- **Cycle 10 (`T4` of `ADD [A]`):** `~Ei=0`, `~Lm=0` → `MAR_Reg` latches `1010` (`A`).
- **Cycle 11 (`T5` of `ADD [A]`):** `~CE=0`, `~Lb=0` → `RAM[A]` (`2`) drives `Common_Bus` (`0010`), **`B_Reg_Out` latches `0010` (`2`)**. `ACC_Out` retains `0011` (`3`).
- **Cycle 12 (`T6` of `ADD [A]`):** `Su=0` (ADD), `Eu=1`, `~La=0` → `ALU` computes `3 + 2 = 5` (`0101`) onto `Common_Bus`, **`ACC_Out` latches `0101` (`5`)**.
- **Cycles 13–18 (`OUT`):** At `T4` (Cycle 16), `OUT_Display` becomes `0101` and **`Hex Digit Display = 5`**.
- **Cycles 19–21 (`HLT`):** At `T3` (Cycle 21), `HALT = 1` stops the clock.

### D. Expected Visual Results (At Halt)
```text
ACC_Out:     0101 (5)
B_Reg_Out:   0010 (2)
OUT_Display: 0101 (5)
Hex Display: 5
```

---

## Test 4: Basic Subtraction (`7 - 3 = 4`)

### A. Test Information
- **Purpose:** Verify `LDA → SUB → OUT → HLT` and confirm `Su = 1` selects subtraction.

### B. RAM Initialization
| Address | Hex | Binary | Description |
|---:|---|---|---|
| `0` | `B9` | `1011 1001` | `LDA [9]` |
| `1` | `7A` | `0111 1010` | `SUB [A]` |
| `2` | `00` | `0000 0000` | `OUT` |
| `3` | `40` | `0100 0000` | `HLT` |
| `9` | `07` | `0000 0111` | Operand `A = 7` |
| `A` | `03` | `0000 0011` | Operand `B = 3` |

### C. Expected Visual Results
- After `LDA [9]`: `ACC_Out = 0111` (`7`).
- At `T5` of `SUB [A]`: `B_Reg_Out = 0011` (`3`).
- At `T6` of `SUB [A]`: **`Su = 1`**, `Eu = 1`, `~La = 0` → `ALU` computes `7 + (~3) + 1 = 4` (`0100`), `ACC_Out = 0100` (`4`).
- After `OUT`: `OUT_Display = 0100` (`4`), **`Hex Digit Display = 4`**.

---

## Test 5: Repeated Arithmetic (`5 + 3 - 2 + 4 = 10`)

### A. Test Information
- **Purpose:** Verify `Accumulator` feedback and value retention across multiple consecutive `ADD` and `SUB` instructions.

### B. RAM Initialization
| Address | Hex | Description |
|---:|---|---|
| `0` | `B9` | `LDA [9]` (`5`) |
| `1` | `5A` | `ADD [A]` (`+ 3`) |
| `2` | `7B` | `SUB [B]` (`- 2`) |
| `3` | `5C` | `ADD [C]` (`+ 4`) |
| `4` | `00` | `OUT` |
| `5` | `40` | `HLT` |
| `9` | `05` | `5` |
| `A` | `03` | `3` |
| `B` | `02` | `2` |
| `C` | `04` | `4` |

### C. Expected Visual Progression
1. After `LDA [9]`: `ACC_Out = 0101` (`5`)
2. After `ADD [A]`: `B_Reg_Out = 0011` (`3`), `ACC_Out = 1000` (`8`)
3. After `SUB [B]`: `B_Reg_Out = 0010` (`2`), `ACC_Out = 0110` (`6`)
4. After `ADD [C]`: `B_Reg_Out = 0100` (`4`), `ACC_Out = 1010` (`10`)
5. After `OUT`: `OUT_Display = 1010` (`10`), **`Hex Digit Display = A`**

---

## Test 6: Addition Overflow (`15 + 1 = 0`)

- **RAM:** `0: B9`, `1: 5A`, `2: 00`, `3: 40`, `9: 0F` (`15`), `A: 01` (`1`).
- **Expected:** At `T6` of `ADD [A]`, `1111 + 0001 = 1 0000`. The 4-bit `Result` wraps around to `0000` (`0`), **`ALU_Cout = 1`**, **`ALU_Zero = 1`**, `ACC_Out = 0000`, **`Hex Digit Display = 0`**.
- **Why:** A 4-bit bus only keeps the lower 4 bits (modulo-16 arithmetic).

---

## Test 7: Zero Result (`5 - 5 = 0`)

- **RAM:** `0: B9`, `1: 7A`, `2: 00`, `3: 40`, `9: 05`, `A: 05`.
- **Expected:** At `T6` of `SUB [A]`, `5 - 5 = 0000`, **`ALU_Zero = 1`**, `ACC_Out = 0000`, `OUT_Display = 0000`, **`Hex Digit Display = 0`**.

---

## Test 8: Negative Subtraction (`3 - 5 = 14 / E`)

- **RAM:** `0: B9`, `1: 7A`, `2: 00`, `3: 40`, `9: 03`, `A: 05`.
- **Expected:** `3 - 5 = -2`, which in 4-bit two's complement is `1110` (`14` decimal = `0xE`).
- **What You See:** `ACC_Out = 1110`, `OUT_Display = 1110`, **`Hex Digit Display = E`**, `ALU_Cout = 0` (borrow occurred).

---

## Test 9: Register Retention

- **Purpose:** Confirm `Accumulator`, `B_Register`, and `OUT_Register` hold their values when `~La`, `~Lb`, and `~Lo` are `1`.
- **How to Observe:** Run **Test 5** with `Ctrl+T`. During `T1`–`T5` of `ADD [A]` (`~La = 1`), `ACC_Out` stays `0101` (`5`) even while `Common_Bus` carries addresses and `B_Register` loads `0011` (`3`). During `T6` and `OUT`, `B_Reg_Out` stays `0011` (`~Lb = 1`).

---

## Test 10: Consecutive Output Updates

- **RAM:** `0: B9` (`LDA [9]`), `1: 00` (`OUT`), `2: 5A` (`ADD [A]`), `3: 00` (`OUT`), `4: 40` (`HLT`), `9: 03`, `A: 02`.
- **Expected:**
  1. After the first `OUT` (`T4` of instruction 1): `OUT_Display = 0011`, **`Hex Digit Display = 3`**.
  2. During `ADD [A]`: `Hex Digit Display` stays `3` while `ACC_Out` updates to `0101` (`5`).
  3. After the second `OUT` (`T4` of instruction 3): `OUT_Display = 0101`, **`Hex Digit Display = 5`**.

---

## Test 11: Reset and Recovery

- **Instructions:**
  1. Load **Test 3** (`3 + 2 = 5`) and press `Ctrl+T` ~14 times (stop midway, e.g., after `LDA [9]` completes so `ACC_Out = 0011` and `PC Output = 0001`).
  2. Click **`Master_CLR`** to `1`. Observe: **`PC Output = 0000`**, **`ACC_Out = 0000`**, **`B_Reg_Out = 0000`**, **`OUT_Display = 0000`**, **`Hex Digit Display = 0`**.
  3. Click **`Master_CLR`** back to `0`.
  4. Note on `ring-counter`: The original `ring-counter` subcircuit has no `CLR` pin, so if you reset mid-instruction, step `Ctrl+T` a few times until `T1` restarts (or let `Ctrl+K` run) — the CPU will cleanly re-execute from `PC = 0` and display `5`.

---

## Test 12: Halt Behavior

- **RAM:** `0: B9`, `1: 00`, `2: 40` (`HLT`), `3: BA` (`LDA [A]`, should **never** execute), `9: 06`, `A: 09`.
- **Expected:**
  1. `OUT` displays `6`.
  2. At `T4` of `HLT` (`40`), **`HALT = 1`**.
  3. Because `CLK = Master_CLK AND NOT(HALT)`, `Master_CLK` may still toggle if `Ctrl+K` is on, but **`CLK` is frozen at `0`**, `PC`, `ring-counter`, `ACC_Out` (`0110`), and `Hex Digit Display` (`6`) **do not change** and `BA` at address `3` is never executed.
  4. To recover, pulse **`Master_CLR`** `1 → 0`.

---

## Manual Test Results Checklist

- [ ] **Test 1:** RAM to Accumulator (`LDA 9`, `ACC = 6`) — Status: `PASS / FAIL / NOT TESTED`
- [ ] **Test 2:** Accumulator to Output (`OUT`, `Display = 6`) — Status: `PASS / FAIL / NOT TESTED`
- [ ] **Test 3:** Basic Addition (`3 + 2 = 5`) — Status: `PASS / FAIL / NOT TESTED`
- [ ] **Test 4:** Basic Subtraction (`7 - 3 = 4`) — Status: `PASS / FAIL / NOT TESTED`
- [ ] **Test 5:** Repeated Arithmetic (`5 + 3 - 2 + 4 = A`) — Status: `PASS / FAIL / NOT TESTED`
- [ ] **Test 6:** Addition Overflow (`15 + 1 = 0`) — Status: `PASS / FAIL / NOT TESTED`
- [ ] **Test 7:** Zero Result (`5 - 5 = 0`) — Status: `PASS / FAIL / NOT TESTED`
- [ ] **Test 8:** Negative Subtraction (`3 - 5 = E`) — Status: `PASS / FAIL / NOT TESTED`
- [ ] **Test 9:** Register Retention — Status: `PASS / FAIL / NOT TESTED`
- [ ] **Test 10:** Consecutive Output Updates (`3 → 5`) — Status: `PASS / FAIL / NOT TESTED`
- [ ] **Test 11:** Reset and Recovery — Status: `PASS / FAIL / NOT TESTED`
- [ ] **Test 12:** Halt Behavior (`HLT` stops before addr `3`) — Status: `PASS / FAIL / NOT TESTED`
