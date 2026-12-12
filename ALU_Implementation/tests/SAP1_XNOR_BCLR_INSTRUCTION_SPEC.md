# SAP-1 `XNOR` & `BCLR` Instruction Specification

**Extended Circuit:** [FINAL-ACTIVITY-CAO_8BIT_XNOR_BCLR.circ](file:///home/gladwin/Documents/pagaaral/logism%202/ALU_Implementation/FINAL-ACTIVITY-CAO_8BIT_XNOR_BCLR.circ)

---

## 1. Complete Opcode Table (8-Bit Instruction: `[7:4]` Opcode, `[3:0]` Operand — Dual-Opcode Enabled)

| Mnemonic | Repo Opcode (Bin / Hex) | Standard SAP-1 Alias (Bin / Hex) | Operand `[3:0]` | Operation | Status |
|---|---|---|---|---|---|
| `OUT` | `0000` (`0`, `addr = 0`, i.e. `00`) | `1110` (`E`) | Unused (`0`) | `OUT_Register ← ACC` | Dual-Opcode |
| `HLT` | `0100` (`4`) | `1111` (`F`) | Unused (`0`) | Stops `Master_CLK` | Dual-Opcode |
| `ADD addr` | `0101` (`5`) | `0001` (`1`) | RAM addr `0x0–0xF` | `ACC ← (ACC + RAM[addr]) mod 256` | Dual-Opcode |
| `SUB addr` | `0111` (`7`) | `0010` (`2`) | RAM addr `0x0–0xF` | `ACC ← (ACC - RAM[addr]) mod 256` | Dual-Opcode |
| **`BCLR bit`** | **`1000`** (`8`) | — | **Immediate bit `0–7` (`8–15` no-op)** | **`ACC ← ACC & ~(1 << bit)`** | **Preserved** |
| **`XNOR addr`** | **`1001`** (`9`) | — | **RAM addr `0x0–0xF`** | **`ACC ← ~(ACC ^ RAM[addr])`** | **Preserved** |
| `LDA addr` | `1011` (`B`) | `0000` (`0`, `addr ≠ 0`) | RAM addr `0x0–0xF` | `ACC ← RAM[addr]` | Dual-Opcode |

---

## 2. `XNOR addr` (`0x9`) — Bitwise Exclusive NOR

- **Encoding:** `1001 aaaa` (`0x90`–`0x9F`, where `aaaa` is the 4-bit RAM address `0x0–0xF`).
- **T-State Execution:**
  - `T1–T3`: Standard fetch (`Ep, ~Lm`; `Cp`; `~CE, ~Li`).
  - `T4`: `~Ei = 0, ~Lm = 0` (`MAR ← IR[3:0]`).
  - `T5`: `~CE = 0, ~Lb = 0` (`B_Register ← RAM[MAR]`).
  - `T6`: `Eu = 1, ~La = 0, Op_XNOR = 1` (`ACC ← ~(ACC ^ B_Register)`).
- **Flags:** `ALU_Zero` evaluates all 8 bits of the `XNOR` result (`1` iff `0x00`).

---

## 3. `BCLR bit` (`0x8`) — Clear Selected Bit

- **Encoding:** `1000 0bbb` (`0x80`–`0x87` for bit `0`–`7`; `0x88`–`0x8F` has `bit[3] = 1` and is safely treated as an invalid bit position with mask `0xFF`, leaving `ACC` unchanged).
- **T-State Execution:**
  - `T1–T3`: Standard fetch.
  - `T4`: `~Ei = 0, ~Lb = 0` (`B_Register ← 0000 || IR[3:0]`, passing the immediate bit position to `ALU` via `Common_Bus` without touching `MAR` or `RAM`).
  - `T5`: Idle.
  - `T6`: `Eu = 1, ~La = 0, Op_BCLR = 1` (`ACC ← ACC & mask(B[3:0])`).
- **Flags:** `ALU_Zero` evaluates all 8 bits of the `BCLR` result (`1` iff `0x00`).
