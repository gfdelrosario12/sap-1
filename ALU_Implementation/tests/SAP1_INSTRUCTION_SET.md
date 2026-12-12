# SAP-1 Instruction Set Reference

**Circuit:** [FINAL-ACTIVITY-CAO_8BIT_UPGRADED.circ](file:///home/gladwin/Documents/pagaaral/logism%202/ALU_Implementation/FINAL-ACTIVITY-CAO_8BIT_UPGRADED.circ) / [FINAL-ACTIVITY-CAO_8BIT_COMPLETED.circ](file:///home/gladwin/Documents/pagaaral/logism%202/ALU_Implementation/FINAL-ACTIVITY-CAO_8BIT_COMPLETED.circ)

---

## 1. Instruction Format (8-Bit Word)

Each RAM byte is split into:
- **Bits `[7:4]` (Upper Nibble):** 4-bit Opcode decoded by the inline decoder + `Std_Opcode_Decoder`
- **Bits `[3:0]` (Lower Nibble):** 4-bit RAM Address (`0x0–0xF`)

## 2. Supported Instructions (Dual-Opcode Decoder: Repo Custom + Standard SAP-1)

`FINAL-ACTIVITY-CAO_8BIT_COMPLETED.circ` recognizes **both** the custom circuit opcodes and standard textbook SAP-1 opcodes simultaneously:

| Mnemonic | Repo Opcode (Bin / Hex) | Standard SAP-1 Opcode (Bin / Hex) | Syntax Examples | Operation | T-State Execution |
|---|---|---|---|---|---|
| `LDA addr` | `1011` (`B`) | `0000` (`0`, `addr ≠ 0`) | `B9` or `09` (`LDA 9h`) | `ACC ← RAM[addr]` (8-bit) | `T4: ~Ei, ~Lm`; `T5: ~CE, ~La` |
| `ADD addr` | `0101` (`5`) | `0001` (`1`) | `5A` or `1A` (`ADD Ah`) | `ACC ← (ACC + RAM[addr]) mod 256` | `T4: ~Ei, ~Lm`; `T5: ~CE, ~Lb`; `T6: Eu, ~La` (`Su=0`) |
| `SUB addr` | `0111` (`7`) | `0010` (`2`) | `7B` or `2B` (`SUB Bh`) | `ACC ← (ACC - RAM[addr]) mod 256` | `T4: ~Ei, ~Lm`; `T5: ~CE, ~Lb`; `T6: Eu, Su, ~La` (`Su=1`) |
| `OUT` | `0000` (`0`, `addr = 0`, i.e. `00`) | `1110` (`E`) | `00` or `E0` | `OUT_Register ← ACC` (8-bit) | `T4: Ea, ~Lo` |
| `HLT` | `0100` (`4`) | `1111` (`F`) | `40` or `F0` | Halts `Master_CLK` (`HALT = 1`) | Stops clock |

> **`0x0` Disambiguation:** Byte `0x00` (`0000 0000`) decodes as `OUT` (preserving all existing repo programs), while `0x01`–`0x0F` (`0000 aaaa`, `addr ≠ 0`) decodes as standard `LDA addr`. Unused opcodes (`0x3`, `0x6`, `0x8`, `0x9`, `0xA`, `0xC`, `0xD`) act as safe no-ops.

## 3. Flag Semantics (`T6` of `ADD` / `SUB`)
- **`ALU_Zero` (`Z`):** `1` iff the 8-bit ALU result equals `0000 0000` (`0x00`).
- **`ALU_Cout` (`C`):**
  - During `ADD`: `1` on unsigned 8-bit overflow (`A + B ≥ 256`), `0` otherwise.
  - During `SUB`: `1` when `A ≥ B` (no borrow), `0` when `A < B` (borrow/underflow).
