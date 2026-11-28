# SAP-1 Completed CPU Implementation & Verification Report

**Completed Project:** [FINAL-ACTIVITY-CAO_COMPLETED.circ](file:///home/gladwin/Documents/pagaaral/logism%202/ALU_Implementation/FINAL-ACTIVITY-CAO_COMPLETED.circ)  
**Verified Source (Preserved):** [FINAL-ACTIVITY-CAO_ALU_VERIFIED.circ](file:///home/gladwin/Documents/pagaaral/logism%202/ALU_Implementation/FINAL-ACTIVITY-CAO_ALU_VERIFIED.circ)  
**8-Bit Output Register Testbench:** [OUT_Register_8bit_Test.circ](file:///home/gladwin/Documents/pagaaral/logism%202/ALU_Implementation/tests/OUT_Register_8bit_Test.circ)

---

## 1. Summary of Components Added, Modified, Repaired, and Preserved

1. **Components Added:**
   - **8-bit Binary Display (`D7 D6 D5 D4 D3 D2 D1 D0`):** 8 individual Logisim `LED`s (`D7` = MSB at `(3060,1140)` down to `D0` = LSB at `(3270,1140)`) driven by an 8-bit `Splitter` on `OUT_Register → Q_Out`.
   - **2-Digit Hexadecimal Display (`00`–`FF`):** Two `Hex Digit Display` components at `(3100,1320)` (high nibble `D7..D4`) and `(3150,1320)` (low nibble `D3..D0`) driven by `OUT_Register → Q_Out`.
   - **`OUT_8bit` Output Pin:** 8-bit probe at `(3020,1400)` for observing the full 8-bit `OUT_Register` value.
   - **4-to-8 Bus Extension:** `Splitter` (`(2620,1130)`) + `Constant 0x0` (`4-bit`, `(2590,1150)`) combining `Common_Bus` (`bit 0..3`) with `0000` (`bit 4..7`) into `OUT_Register → D_in`.
   - **8-to-4 Output Splitter:** `Splitter` (`(2700,1160)`) feeding `Q_Out[3:0]` back to the existing 4-bit `OUT_Display` and `Hex Digit Display`.
2. **Components Modified:**
   - **`OUT_Register` subcircuit:** Upgraded from 4-bit to **8-bit** (`D_in[8]`, `~Lo`, `CLK`, `CLR`, `Q_Out[8]`) while keeping the exact same `<appear>` and pin coordinates.
3. **Components Repaired:**
   - None required in the existing CPU core (`FINAL-ACTIVITY-CAO_ALU_VERIFIED.circ` had zero errors); re-routed the `OUT_Register` input/output wires around `x=2560` and `x=2750` and placed the new LEDs at `x=3060..3270` so nothing overlaps `HALT` (`x=3010`).
4. **Existing Components Preserved:**
   - Verified 4-bit **`ALU`**, **`Accumulator`**, **`B_Register`**, **`MAR_Reg`**, **`PC`**, **`RAM`**, **`IR`**, **`Instruction Decoder`**, **`ring-counter`**, **`Control Matrix`**, **`Master_CLK`**, **`Master_CLR`**, **`OUT_Display`**, and the existing **`Hex Digit Display`** (`(2870,1180)`).
5. **Changes to Existing Inputs / Outputs:**
   - **Inputs:** None—`Master_CLK`, `Master_CLR`, `RAM`, and all control signals operate identically.
   - **Outputs:** All existing probes (`ACC_Out`, `B_Reg_Out`, `Common_Bus_Out`, `OUT_Display`, `ALU_Zero`, `ALU_Cout`, `MAR_Out`, `Hex Digit Display`) remain intact; the 8-bit `D7..D0` LEDs, 2-digit Hex Display, and `OUT_8bit` were added alongside them.

---

## 2. Output Register & Display Architecture

- **Data Flow:** `Accumulator → Common_Bus (4-bit) → 4-to-8 Splitter (0000 : Bus[3:0]) → OUT_Register (8-bit, ~Lo, CLK_N, CLR) → D7..D0 LEDs + 2-Digit Hex Display + Existing OUT_Display`.
- **Storage & Retention:** `OUT_Register` latches on `CLK_N ↑` only when `~Lo = 0` (`OUT` instruction at `T4`) and retains its value across subsequent `LDA`, `ADD`, `SUB`, and `HLT` instructions.

---

## 3. Testing & Validation Results

### A. Full-CPU Tests (`FINAL-ACTIVITY-CAO_COMPLETED.circ` via `logisim -load <prog> -tty table`)

| Test | Program / Case | Expected | Actual Simulation Output | Status |
|---|---|---|---|---|
| **Test 1 & 4:** `LDA` + `OUT` (`0`) | `B9 00 40 ...` (`0x9=00`) | `0000 0000` (`0`) | `OUT_8bit = 0000 0000`, `E_rows = 0` (`35` lines) | **PASS** |
| **Test 2a:** Binary `1` | `B9 00 40 ...` (`0x9=01`) | `0000 0001` (`1`) | `OUT_8bit = 0000 0001`, `E_rows = 0` (`35` lines) | **PASS** |
| **Test 2b:** Binary `15` | `B9 00 40 ...` (`0x9=0F`) | `0000 1111` (`15`) | `OUT_8bit = 0000 1111`, `E_rows = 0` (`35` lines) | **PASS** |
| **Test 3:** Register Retention | `B9 00 BA 40 ...` (`0x9=06, 0xA=09`) | `ACC=1001` (`9`), `OUT_8bit=0000 0110` (`6`) | `ACC_Out = 1001`, `OUT_8bit = 0000 0110`, `E_rows = 0` | **PASS** |
| **Test 5:** `ADD` (`3 + 2`) | `B9 5A 00 40 ...` (`0x9=03, 0xA=02`) | `0000 0101` (`5`) | `OUT_8bit = 0000 0101`, `E_rows = 0` (`49` lines) | **PASS** |
| **Test 6:** `SUB` (`7 - 3`) | `B9 7A 00 40 ...` (`0x9=07, 0xA=03`) | `0000 0100` (`4`) | `OUT_8bit = 0000 0100`, `E_rows = 0` (`49` lines) | **PASS** |
| **Test 7 & 8 & 9:** Full (`5+3-2+4`) + `OUT` + `HLT` | `B9 5A 7B 5C 00 40 ...` | `0000 1010` (`10` / `0A`) | `OUT_8bit = 0000 1010`, `E_rows = 0` (`77` lines) | **PASS** |
| **Test 10:** Existing Functionality | `OUT_Display`, `ACC_Out`, `B_Reg_Out`, `MAR_Out`, `Master_CLK`, `Master_CLR` | Unchanged operation | Zero wire overlaps (`0`), zero red wires (`0`) | **PASS** |

### B. 8-Bit `OUT_Register` & Binary Display Testbench (`OUT_Register_8bit_Test.circ`)

All 7 required 8-bit test values (`0, 1, 15, 42, 85, 128, 255`) plus `~Lo = 1` retention (`0xAA`, `0x55` ignored while holding `255`) were **actually simulated** in Logisim 2.7.1:

| Decimal | Hex | Expected Binary | Actual `Q_Out` | Status |
|---:|---|---|---|---|
| `0` | `00` | `0000 0000` | `0000 0000` | **PASS** |
| `1` | `01` | `0000 0001` | `0000 0001` | **PASS** |
| `15` | `0F` | `0000 1111` | `0000 1111` | **PASS** |
| `42` | `2A` | `0010 1010` | `0010 1010` | **PASS** |
| `85` | `55` | `0101 0101` | `0101 0101` | **PASS** |
| `128` | `80` | `1000 0000` | `1000 0000` | **PASS** |
| `255` | `FF` | `1111 1111` | `1111 1111` | **PASS** |
| Retention (`~Lo=1`) | `AA`, `55` | Hold `1111 1111` | `1111 1111` | **PASS** |

---

## 4. Remaining Limitations

1. **4-Bit Datapath vs. 8-Bit Output Register:** Because the verified `ALU`, `Accumulator`, `B_Register`, and `Common_Bus` in `FINAL-ACTIVITY-CAO_ALU_VERIFIED.circ` are **4-bit** (`0`–`15` / `0x0`–`0xF`) and were preserved intact per the project requirements, CPU-executed programs (`LDA`, `ADD`, `SUB`) produce 4-bit values zero-extended to 8 bits (`0000xxxx`) on `OUT_Register` and `D7..D0`. Full 8-bit values (`42`, `85`, `128`, `255`) are verified directly in `OUT_Register_8bit_Test.circ`.
2. **`ring-counter` Reset:** As in the original circuit, `ring-counter` has no `CLR` pin and self-recovers to `T1` after shifting out its active `1`.
