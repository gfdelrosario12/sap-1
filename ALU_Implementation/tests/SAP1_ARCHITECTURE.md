# SAP-1 8-Bit CPU Architecture

**Final Presentation Circuit:** [FINAL-ACTIVITY-CAO_8BIT_COMPLETED.circ](file:///home/gladwin/Documents/pagaaral/logism%202/ALU_Implementation/FINAL-ACTIVITY-CAO_8BIT_COMPLETED.circ)  
**Verified 4-Bit Baseline (Preserved):** [FINAL-ACTIVITY-CAO_ALU_VERIFIED.circ](file:///home/gladwin/Documents/pagaaral/logism%202/ALU_Implementation/FINAL-ACTIVITY-CAO_ALU_VERIFIED.circ)

---

## 1. System Overview

The SAP-1 (Simple-As-Possible) computer is an **8-bit data, 4-bit address** stored-program CPU implemented in Logisim 2.7.1:
- **Data Path (8-bit, `0–255` / `0x00–0xFF`):** `RAM` (`16 × 8-bit`) → `Common_Bus` (`8-bit`) → `Accumulator` (`8-bit`), `B_Register` (`8-bit`), `ALU` (`8-bit` + `ALU_Zero` + `ALU_Cout`), `OUT_Register` (`8-bit`) → `OUT_8bit`, `D7–D0` binary LEDs, and 2-digit `Hex Digit Display`.
- **Address Path (4-bit, `0x0–0xF`):** `PC` (`4-bit`) → `MAR_Register` (`4-bit`) → `RAM` Address (`4-bit`).
- **Control & Timing:** `ring-counter` (`T1–T6`), `instruction-decoder` (`LDA`, `ADD`, `SUB`, `OUT`, `HLT`), `Control Matrix`, `Master_CLK`, and `Master_CLR`.

---

## 2. Subcircuit & Component Widths

| Block | Subcircuit / Component | Width | Role |
|---|---|---|---|
| Program Counter | `tryhalfadder` (×4) | 4-bit | Holds next instruction address (`0x0–0xF`); drives `Common_Bus` via `Bit Extender (4→8)` + `Controlled Buffer` when `Ep=1` |
| Memory Address Register | `MAR_Register` | 4-bit | Latches `Common_Bus[3:0]` when `~Lm=0` |
| Memory | `RAM` | 4-bit addr, 8-bit data | 16-byte program & data memory (`str` tied to `0x0`) |
| Instruction Register | `IR` (in `main`) | 8-bit | `[7:4]` opcode → `instruction-decoder`; `[3:0]` operand addr → `Common_Bus` via `Bit Extender (4→8)` + `Controlled Buffer` when `~Ei=0` |
| Accumulator | `Accumulator` | 8-bit | Stores `ACC`; feeds `ALU.A`, `OUT_Register.D_in`, and `Common_Bus` (`Ea=1`) |
| B Register | `B_Register` | 8-bit | Latches operand from `Common_Bus` (`~Lb=0`); feeds `ALU.B` |
| ALU & Flags | `ALU` | 8-bit | `ADD` (`Su=0`) & `SUB` (`Su=1`, two's complement); 8-bit `Comparator` (`ALU_Zero`), 8-bit `Adder` `cout` (`ALU_Cout`) |
| Output & Displays | `OUT_Register`, `D7–D0`, Hex | 8-bit | Latches `ACC_Out` when `~Lo=0`; drives `OUT_8bit`, `D7–D0` LEDs, and 2-digit Hex display |
