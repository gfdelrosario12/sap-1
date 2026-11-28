# SAP-1 Master Test Plan

**System Under Test:** [FINAL-ACTIVITY-CAO_8BIT_COMPLETED.circ](file:///home/gladwin/Documents/pagaaral/logism%202/ALU_Implementation/FINAL-ACTIVITY-CAO_8BIT_COMPLETED.circ)  
**Test Suite Size:** 60 RAM-Loaded Programs (`TEST_01`–`TEST_45`, `ARITH_01`–`ARITH_14`, `UNSUP_01`)

---

## 1. Objectives & Scope
Validate end-to-end 8-bit operation of the SAP-1 CPU in Logisim 2.7.1 across:
- **Instruction Set:** `LDA` (`0xB`), `ADD` (`0x5`), `SUB` (`0x7`), `OUT` (`0x0`), `HLT` (`0x4`), plus unsupported opcode (`0xF`) no-op behavior.
- **8-Bit Datapath (`0–255` / `0x00–0xFF`):** `RAM` → `Common_Bus` → `Accumulator` / `B_Register` / `ALU` → `OUT_Register` → `OUT_8bit`, `D7–D0` LEDs, and 2-digit Hex display.
- **Flags (`T6`):** `ALU_Zero` (`1` when 8-bit sum is `0x00`) and `ALU_Cout` (`1` on `ADD` overflow `≥ 256`; `1` on `SUB` when `A ≥ B`, `0` on borrow `A < B`).
- **Control & Memory:** `PC` (`4-bit`), `MAR_Register` (`4-bit`), `RAM` (`16 × 8-bit` non-destructive reads), `ring-counter` (`T1–T6`), `Master_CLR`, `OUT_Register` retention, and `HALT`.

## 2. Test Strategy
1. Load each `v2.0 raw` 16-byte RAM image directly into `RAM` via `logisim -load <file> -tty table`.
2. Reset CPU state between runs (`Master_CLR` / fresh simulation).
3. Compare observed `ACC`, `OUT_8bit`, `MAR`, `T6` `Z`/`C` flags, and `lines` against independently calculated expected values.
