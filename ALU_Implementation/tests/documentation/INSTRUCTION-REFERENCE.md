# Instruction Set Reference (`FINAL-ACTIVITY-CAO_8BIT_XNOR_BCLR.circ`)

## 1. Instruction Encoding

Every instruction in the 16×8 `RAM` is 1 byte (`IR[7:0]`):
- **`IR[7:4]` (High Nibble):** 4-bit Opcode (`0x0`–`0xF`).
- **`IR[3:0]` (Low Nibble):** 4-bit RAM address (`0x0`–`0xF`) for memory-reference instructions, or immediate operand for `BCLR` (`0–7`).

## 2. Supported Opcodes

| Opcode (`IR[7:4]`) | Mnemonic | Operand (`IR[3:0]`) | Operation | Flags Updated (`T6`) |
|---|---|---|---|---|
| `0x0` | `OUT` | Ignored (`0`) | `OUT_Register <- ACC` | None |
| `0x4` | `HLT` | Ignored (`0`) | Halt clock (`HLT = 1`) | None |
| `0x5` | `ADD addr` | 4-bit RAM addr | `B <- RAM[addr]`; `ACC <- (ACC + B) & 0xFF` | `Z`, `C` (`1` if `>=256`), `Borrow=0` |
| `0x7` | `SUB addr` | 4-bit RAM addr | `B <- RAM[addr]`; `ACC <- (ACC - B) & 0xFF` | `Z`, `C` (`1` if `A>=B`), `Borrow` (`1` if `A<B`) |
| `0x8` | `BCLR bit` | 3-bit index `IR[2:0]` (`0–7`) | `ACC <- ACC & ~(1 << bit)` (if `IR[3]==1`, no-op `mask=0xFF`) | `Z`, `C=0`, `Borrow=0` |
| `0x9` | `XNOR addr` | 4-bit RAM addr | `B <- RAM[addr]`; `ACC <- ~(ACC ^ B) & 0xFF` | `Z`, `C=0`, `Borrow=0` |
| `0xB` | `LDA addr` | 4-bit RAM addr | `ACC <- RAM[addr]` | None |

> **Unsupported Opcodes:** Opcodes `0x1`, `0x2`, `0x3`, `0x6`, `0xA`, `0xC`, `0xD`, `0xE`, `0xF` are not mapped in the instruction decoder and assert no execution control signals (effective NOP).

## 3. Micro-Operation Timing (`T1`–`T6`)

- **`T1` (Address State):** `MAR <- PC` (`Ep=1, Lm=1`).
- **`T2` (Increment State):** `PC <- PC + 1` (`Cp=1`).
- **`T3` (Memory State):** `IR <- RAM[MAR]` (`CE=1, Li=1`).
- **`T4`–`T6` (Execute States):**
  - `LDA`: `T4: MAR <- IR[3:0]`, `T5: ACC <- RAM[MAR]`, `T6: NOP`.
  - `ADD` / `SUB` / `XNOR`: `T4: MAR <- IR[3:0]`, `T5: B <- RAM[MAR]`, `T6: ACC <- ALU(ACC, B)`.
  - `BCLR`: `T4–T5: Decode IR[3:0] mask`, `T6: ACC <- ACC & Mask`.
  - `OUT`: `T4: OUT <- ACC`, `T5–T6: NOP`.
  - `HLT`: Asserts `HLT` signal to gate off the system clock.

## 4. `BCLR` Hardware Limitation (Immediate Bit Index vs. Bitmask)

`BCLR` takes a **3-bit immediate bit index (`0–7`)** in `IR[2:0]` (with `IR[3]=0` required for a valid clear; `IR[3]=1`, i.e., `0x88`–`0x8F`, safely forces `mask = 0xFF`). It **cannot** clear an arbitrary 8-bit mask in a single instruction; multi-bit clearing (such as clearing a nibble or all 8 bits) is achieved by chaining sequential `BCLR` instructions.
