# Number System Reference (8-Bit SAP-1 CPU)

## 1. Supported Data Representation

The extended SAP-1 processor implemented in [`FINAL-ACTIVITY-CAO_8BIT_XNOR_BCLR.circ`](../../FINAL-ACTIVITY-CAO_8BIT_XNOR_BCLR.circ) uses an **unsigned 8-bit** data bus (`Common_Bus`, `Accumulator`, `B_Register`, `ALU`, `OUT_Register`, and `RAM` data words).

| Representation | Range | Format / Display in Logisim |
|---|---|---|
| **Binary (8-bit)** | `0000 0000` – `1111 1111` | 8 discrete LEDs (`D7` MSB down to `D0` LSB) |
| **Hexadecimal (2-digit)** | `00` – `FF` | Two 7-segment `Hex Digit Display` units (`Hi` nibble `[7:4]`, `Lo` nibble `[3:0]`) |
| **Unsigned Decimal (3-digit)** | `000` – `255` | Three 7-segment displays driven by `BIN8_TO_BCD3` (`256×12` ROM) with leading zeros |
| **Address / Operand (4-bit)** | `0` – `F` (`0` – `15`) | `PC`, `MAR_Register`, and lower nibble `IR[3:0]` |

## 2. Conversion Rules

- **Binary to Unsigned Decimal:** $\sum_{i=0}^{7} b_i \cdot 2^i$, where $b_7$ is the MSB (`128`) and $b_0$ is the LSB (`1`).
- **Binary to Hexadecimal:** Split the 8-bit word into high nibble `[7:4]` and low nibble `[3:0]` (`0–9`, `A–F`).
- **Unsigned Modulo-256 Arithmetic:**
  - **Addition Overflow (`A + B >= 256`):** `ALU` outputs `(A + B) mod 256` and asserts `ALU_Cout = 1` at `T6`.
  - **Subtraction Underflow (`A < B`):** `ALU` outputs `(A - B) mod 256 = (A + 256 - B) & 0xFF`, sets `ALU_Cout = 0`, and asserts `FLAG_BORROW = 1` at `T6`.
  - **Signed vs. Unsigned Note:** There is **no signed two's-complement decimal display** on this hardware. For example, `0 - 1` produces `0xFF` (`1111 1111`, decimal `255`), which represents `-1` only under external two's-complement interpretation.

## 3. Logisim 7-Segment Display Quirks

1. **Lowercase `b` and `d`:** Logisim's built-in `Hex Digit Display` renders `0xB` as `b` and `0xD` as `d` to distinguish them from `8` and `0`.
2. **Leading Zeros in Decimal:** `BIN8_TO_BCD3` always drives all 3 digits (`000`–`255`), so `5` displays as `005` and `42` displays as `042`.

## 4. Quick Reference Table (Key Boundary & Bit-Pattern Values)

| Unsigned Dec | Hex | Binary (`D7–D0`) | 7-Seg Decimal | Notes |
|---:|---|---|---|---|
| `0` | `0x00` | `0000 0000` | `000` | Zero (`ALU_Zero = 1` after ALU op) |
| `1` | `0x01` | `0000 0001` | `001` | Bit 0 set (`LSB`) |
| `15` | `0x0F` | `0000 1111` | `015` | Lower nibble all 1s |
| `85` | `0x55` | `0101 0101` | `085` | Alternating `0101` bit pattern |
| `127` | `0x7F` | `0111 1111` | `127` | Max positive signed 8-bit / `BCLR 7` of `FF` |
| `128` | `0x80` | `1000 0000` | `128` | Bit 7 set (`MSB`) |
| `170` | `0xAA` | `1010 1010` | `170` | Alternating `1010` bit pattern |
| `240` | `0xF0` | `1111 0000` | `240` | Upper nibble all 1s |
| `254` | `0xFE` | `1111 1110` | `254` | `BCLR 0` of `FF` |
| `255` | `0xFF` | `1111 1111` | `255` | Maximum 8-bit unsigned value (`0 - 1` underflow) |
