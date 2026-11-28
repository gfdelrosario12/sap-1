# SAP-1 Instruction Set Reference

**Circuit:** [FINAL-ACTIVITY-CAO_8BIT_UPGRADED.circ](file:///home/gladwin/Documents/pagaaral/logism%202/ALU_Implementation/FINAL-ACTIVITY-CAO_8BIT_UPGRADED.circ) / [FINAL-ACTIVITY-CAO_8BIT_COMPLETED.circ](file:///home/gladwin/Documents/pagaaral/logism%202/ALU_Implementation/FINAL-ACTIVITY-CAO_8BIT_COMPLETED.circ)

---

## 1. Instruction Format (8-Bit Word)

Each RAM byte is split into:
- **Bits `[7:4]` (Upper Nibble):** 4-bit Opcode decoded by `instruction-decoder`
- **Bits `[3:0]` (Lower Nibble):** 4-bit RAM Address (`0x0–0xF`)

## 2. Supported Instructions (Verified from `instruction-decoder`)

| Mnemonic | Opcode (Bin) | Opcode (Hex) | Syntax Example | Operation | T-State Execution |
|---|---|---|---|---|---|
| `LDA addr` | `1011` | `B` | `BD` (`1011 1101`) | `ACC ← RAM[addr]` (8-bit) | `T4: ~Ei, ~Lm`; `T5: ~CE, ~La` |
| `ADD addr` | `0101` | `5` | `5E` (`0101 1110`) | `ACC ← (ACC + RAM[addr]) mod 256` | `T4: ~Ei, ~Lm`; `T5: ~CE, ~Lb`; `T6: Eu, ~La` (`Su=0`) |
| `SUB addr` | `0111` | `7` | `7F` (`0111 1111`) | `ACC ← (ACC - RAM[addr]) mod 256` | `T4: ~Ei, ~Lm`; `T5: ~CE, ~Lb`; `T6: Eu, Su, ~La` (`Su=1`) |
| `OUT` | `0000` | `0` | `00` (`0000 0000`) | `OUT_Register ← ACC` (8-bit) | `T4: Ea, ~Lo` |
| `HLT` | `0100` | `4` | `40` (`0100 0000`) | Halts `Master_CLK` (`HALT = 1`) | Stops clock |

## 3. Flag Semantics (`T6` of `ADD` / `SUB`)
- **`ALU_Zero` (`Z`):** `1` iff the 8-bit ALU result equals `0000 0000` (`0x00`).
- **`ALU_Cout` (`C`):**
  - During `ADD`: `1` on unsigned 8-bit overflow (`A + B ≥ 256`), `0` otherwise.
  - During `SUB`: `1` when `A ≥ B` (no borrow), `0` when `A < B` (borrow/underflow).
