# SAP-1 Master Test Plan

**System Under Test:** [FINAL-ACTIVITY-CAO_8BIT_COMPLETED.circ](file:///home/gladwin/Documents/pagaaral/logism%202/ALU_Implementation/FINAL-ACTIVITY-CAO_8BIT_COMPLETED.circ)  
**Test Suite Size:** 76 RAM-Loaded Programs (`TEST_01`–`TEST_45`, `ARITH_01`–`ARITH_17`, `UNSUP_01`, `DUAL_01`–`DUAL_13`; plus `DUAL_14` for `8BIT_XNOR_BCLR.circ`)

---

## 1. Objectives & Scope
Validate end-to-end 8-bit operation of the SAP-1 CPU in Logisim 2.7.1 across:
- **Instruction Set (Dual-Opcode):** `LDA` (`0xB` or `0x01–0x0F`), `ADD` (`0x5` or `0x1`), `SUB` (`0x7` or `0x2`), `OUT` (`0x00` or `0xE`), `HLT` (`0x4` or `0xF`), plus unsupported opcode (`0xD0`) no-op behavior.
- **8-Bit Datapath (`0–255` / `0x00–0xFF`):** `RAM` → `Common_Bus` → `Accumulator` / `B_Register` / `ALU` → `OUT_Register` → `OUT_8bit`, `D7–D0` LEDs, and 2-digit Hex display.
- **Flags (`T6`):** `ALU_Zero` (`1` when 8-bit sum is `0x00`) and `ALU_Cout` (`1` on `ADD` overflow `≥ 256`; `1` on `SUB` when `A ≥ B`, `0` on borrow `A < B`).
- **Control & Memory:** `PC` (`4-bit`), `MAR_Register` (`4-bit`), `RAM` (`16 × 8-bit` non-destructive reads), `ring-counter` (`T1–T6`), `Master_CLR`, `OUT_Register` retention, and `HALT`.

## 2. Test Strategy
1. Load each `v2.0 raw` 16-byte RAM image directly into `RAM` via `logisim -load <file> -tty table`.
2. Reset CPU state between runs (`Master_CLR` / fresh simulation).
3. Compare observed `ACC`, `OUT_8bit`, `MAR`, `T6` `Z`/`C` flags, and `lines` against independently calculated expected values.
