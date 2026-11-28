# SAP-1 CPU Integration Audit & Full-System Verification Report

**Final Integrated Circuit:** [FINAL-ACTIVITY-CAO_ALU_INTEGRATED.circ](file:///home/gladwin/Documents/pagaaral/logism%202/ALU_Implementation/FINAL-ACTIVITY-CAO_ALU_INTEGRATED.circ)  
**Previous ALU-Only Version (Preserved):** [FINAL-ACTIVITY-CAO_ALU.circ](file:///home/gladwin/Documents/pagaaral/logism%202/ALU_Implementation/FINAL-ACTIVITY-CAO_ALU.circ)  
**Original Authoritative Circuit (Unmodified):** [FINAL-ACTIVITY-CAO.circ](file:///home/gladwin/Documents/pagaaral/logism%202/FINAL-ACTIVITY-CAO.circ)

---

## 1. Accumulator Integration Audit

- **Main CPU Instantiation:** `main` instantiates the new `Accumulator` subcircuit at `(2440, 1020)`.
- **Data Input:** `Common_Bus` (`4-bit` Tunnel) → `Accumulator → D_in`.
- **ALU Operand A Output:** `Accumulator → A_Out` (`4-bit`) → `A_Out` Tunnel → `ALU → A`.
- **Common Bus Output:** `Accumulator → Bus_Out` (`4-bit`, tri-stated by `Ea`) → `Common_Bus` Tunnel.
- **Load Control:** `Control Matrix → ~La` (`1-bit`, active-low) → `Accumulator → ~La`.
- **Clock & Clear:** `CLK_N` (`NOT(CLK)`, falling-edge synchronized with `PC`) → `Accumulator → CLK`; `Master_CLR` → `Accumulator → CLR`.
- **Bit Widths:** All data paths (`D_in`, `A_Out`, `Bus_Out`, `Common_Bus`) are 4-bit; all control signals (`~La`, `Ea`, `CLK_N`, `CLR`) are 1-bit.

---

## 2. Old vs. New Accumulator, MAR, and IR Comparison

| Component | Original `FINAL-ACTIVITY-CAO.circ` | Updated `FINAL-ACTIVITY-CAO_ALU_INTEGRATED.circ` | Resolution |
|---|---|---|---|
| **Accumulator** | Did not exist in `FINAL-ACTIVITY-CAO.circ`. | New 4-bit `Accumulator` subcircuit (`Register` + `NOT(~La)` + `Controlled Buffer(Ea)`). | Integrated into `main` on `Common_Bus` & `ALU → A`. |
| **B Register** | Did not exist in `FINAL-ACTIVITY-CAO.circ`. | New 4-bit `B_Register` subcircuit (`Register` + `NOT(~Lb)`). | Integrated into `main` on `Common_Bus` & `ALU → B`. |
| **OUT Register** | Did not exist in `FINAL-ACTIVITY-CAO.circ`. | New 4-bit `OUT_Register` subcircuit (`Register` + `NOT(~Lo)`) + `Hex Digit Display`. | Integrated into `main` on `Common_Bus`. |
| **MAR** | Used `Controlled Buffer` (`~Lm`) in front of `D Flip-Flop`s, causing floating `xxxx` overwrite when `~Lm=1`; still wired to `RAM` `Address` at `(650,1060)→(650,1110)`. | Replaced active connection with `MAR_Reg` (`B_Register` instance with `~Lm`) and disconnected `(650,1060)→(650,1110)` and `(1090,520)` to eliminate `E00E` bus contention. | Retains address across `T2–T6`. |
| **IR** | Used `Controlled Buffer` (`~Li`) in front of 8 `D Flip-Flop`s, losing instruction on `T4`; `To Controller` and `I7..I4` were unconnected `output` pins. | Added `IR_8bit` (`Register` width=8, `en=NOT(~Li)`) + `Splitter` feeding `I4..I7` and tri-stated `NOT(~Ei)` `Controlled Buffer` onto `Common_Bus`. | Retains opcode/operand across `T4–T6`. |

---

## 3. Root Causes Found & Fixed During Integration

1. **Disconnected CPU Subsystems in `main`:** `PC`, `MAR`, `RAM`, `IR`, `Instruction Decoder`, and `Control Matrix` were originally separate islands with local `Pin`s. All local input `Pin`s were replaced with `Tunnel`s driven by the `Control Matrix` and `Master_CLR` / `Master_CLK`.
2. **Duplicate Unused `Clock`:** `main` had an extra unconnected `Clock` at `(2230,190)` alongside `Master_CLK`; removing it enabled clean single-clock stepping.
3. **RAM Output Contention & `ld` Polarity:** `RAM` (`bus="separate"`) drove `Common_Bus` at `T1` (`E00E` contention with `PC`). Added a 4-bit `Controlled Buffer` gated by `NOT(~CE)` on `RAM → Bus[3:0]`, and bypassed the extra `NOT Gate` at `(680,1190)` so `RAM` outputs data cleanly when `~CE = 0`.
4. **Clock Edge Race Condition:** `ring-counter` advances on `Master_CLK ↑`, while `PC` triggers on `Master_CLK ↓` (`NOT Gate` at `(280,240)`). Synchronized `MAR_Reg`, `IR_8bit`, `Accumulator`, `B_Register`, and `OUT_Register` to `CLK_N = NOT(CLK)` so registers sample `Common_Bus` half a cycle after `ring-counter` updates `T1..T6`.
5. **Old `MAR` Contention:** Disconnected the obsolete wire `(650,1060) → (650,1110)` and tunnel `(1090,520)` so only `MAR_Reg` drives `MAR_Addr`.

---

## 4. Complete Data-Path Mapping (`Component A → Pin A → Component B → Pin B`)

- **RAM to Accumulator:**
  - `MAR_Reg → B_Out → RAM → A` (4-bit `MAR_Addr`)
  - `RAM → D (out) → Splitter → Controlled Buffer (NOT ~CE) → Common_Bus` (4-bit)
  - `Common_Bus → Accumulator → D_in` (4-bit, loaded on `CLK_N ↑` when `~La = 0`)
- **Accumulator to ALU:** `Accumulator → A_Out → ALU → A` (4-bit)
- **B Register to ALU:** `B_Register → B_Out → ALU → B` (4-bit)
- **ALU to Accumulator:** `ALU → Result → Common_Bus → Accumulator → D_in` (4-bit, tri-stated by `Eu`, loaded when `~La = 0`)
- **Accumulator to Output:** `Accumulator → Bus_Out → Common_Bus → OUT_Register → D_in` (4-bit, tri-stated by `Ea`, loaded when `~Lo = 0`) → `OUT_Register → Q_Out → Hex Digit Display` & `OUT_Display`

---

## 5. Supported Instruction Set (Verified from `Instruction Decoder` in `main`)

| Instruction | Opcode (`I7 I6 I5 I4`) | Hex | Operation |
|---|---|---|---|
| `LDA addr` | `1011` | `0xB` | `ACC ← RAM[addr]` |
| `ADD addr` | `0101` | `0x5` | `B ← RAM[addr]; ACC ← ACC + B` |
| `SUB addr` | `0111` | `0x7` | `B ← RAM[addr]; ACC ← ACC - B` |
| `OUT` | `0000` | `0x0` | `OUT_Register ← ACC` |
| `HLT` | `0100` | `0x4` | `HALT ← 1` (stops `CLK`) |

---

## 6. End-to-End CPU Test Programs & Results

All programs below were **actually simulated** on `ALU_Implementation/FINAL-ACTIVITY-CAO_ALU_INTEGRATED.circ` using `logisim -load <prog> -tty table`.

| Test | Program (Hex Bytes from `0x0`) | Expected | Actual Simulation Output | Status |
|---|---|---|---|---|
| **Test 1 & 2** (RAM→ACC & Retention) | `B9 00 40 ...` (`0x9 = 06`) | `ACC = 6`, `OUT = 6` (retained across `OUT`, `HLT`) | `OUT_Display=0110` (6), `ACC_Out=0110` (6), Halted (`35` lines) | **PASS** (Simulated) |
| **Test 3** (`LDA → ADD → OUT → HLT`) | `B9 5A 00 40 ...` (`0x9=03, 0xA=02`) | `3 + 2 = 5`, `B = 2`, `OUT = 5` | `OUT_Display=0101` (5), `ACC_Out=0101` (5), `B_Reg_Out=0010` (2), Halted (`49` lines) | **PASS** (Simulated) |
| **Test 4** (`LDA → SUB → OUT → HLT`) | `B9 7A 00 40 ...` (`0x9=07, 0xA=03`) | `7 - 3 = 4`, `B = 3`, `OUT = 4` | `OUT_Display=0100` (4), `ACC_Out=0100` (4), `B_Reg_Out=0011` (3), Halted (`49` lines) | **PASS** (Simulated) |
| **Test 5** (Repeated Arithmetic) | `B9 5A 7B 5C 00 40 ...` (`0x9=05, 0xA=03, 0xB=02, 0xC=04`) | `5 + 3 - 2 + 4 = 10` (`1010`) | `OUT_Display=1010` (10), `ACC_Out=1010` (10), `B_Reg_Out=0100` (4), Halted (`77` lines) | **PASS** (Simulated) |
| **Test 6** (4-bit Overflow) | `B9 5A 00 40 ...` (`0x9=0F, 0xA=01`) | `15 + 1 = 0` (`0000`) | `OUT_Display=0000` (0), `ACC_Out=0000` (0), `B_Reg_Out=0001` (1), Halted (`49` lines) | **PASS** (Simulated) |
| **Test 7** (Reset & Recovery) | Pulse `Master_CLR = 1` then `0` | `PC`, `MAR_Reg`, `IR_8bit`, `ACC`, `B_Reg`, `OUT_Reg` clear to `0` | Structurally/logically verified (`CLR` wired to all registers); `ring-counter` has no `CLR` pin in original circuit (self-recovers after shifting out remaining `1`) | **Structurally Verified** (see Limitations) |
| **Test 8** (OUT Register & Display) | `OUT_Val` → `Hex Digit Display` + `OUT_Display` | `OUT_Register` latches `ACC` on `~Lo=0` and drives display | `OUT_Display` verified in Tests 1–6; `Hex Digit Display` structurally wired to `OUT_Val` | **PASS** (Simulated `OUT_Display`) / **Structurally Verified** (`Hex Digit Display`) |

---

## 7. Remaining Limitations
1. **`ring-counter` Reset:** The original `ring-counter` subcircuit has no `CLR` input pin, so after asserting `Master_CLR` mid-instruction, it completes its remaining T-states before `NOR(T1..T6)` re-seeds `T1`.
2. **Legacy `MAR` / `IR` / `Bus_In` Components:** The original disconnected `D Flip-Flop`s for `MAR` and `IR` remain visually on the canvas (disconnected from `MAR_Addr`, `Common_Bus`, and `I4..I7`) to avoid unnecessary deletion of the original template layout.
