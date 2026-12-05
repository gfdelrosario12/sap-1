# RAM & Memory Initialization Reference (8-Bit SAP-1 CPU)

## 1. Memory Architecture (`FINAL-ACTIVITY-CAO_8BIT_XNOR_BCLR.circ`)

- **Organization:** `16 × 8-bit` single-port `RAM` (`4`-bit address bus `MAR[3:0]`, `8`-bit data bus `Common_Bus[7:0]`).
- **Address Space:** `0x0` to `0xF` (`16` bytes total).
- **Shared Instruction & Data Space (Von Neumann):** Instructions and data operands reside in the same `16`-byte RAM.
  - **Instructions (`0x0` upward):** `Reset` initializes `PC = 0x0`, so execution always begins at address `0x0` and increments sequentially (`0x0 -> 0x1 -> ...`) until `HLT` (`0x40`) stops the clock.
  - **Data Operands (High Addresses `0x8`–`0xF` or after `HLT`):** Placing operands at high addresses (`0xD`, `0xE`, `0xF`, or `0x8`–`0xC` depending on program length) prevents the sequential `PC` from accidentally fetching data bytes as instructions before `HLT`.

## 2. Logisim `v2.0 raw` File Format

All external RAM initialization `.txt` files in `ALU_Implementation/tests/` use Logisim's native `v2.0 raw` ASCII hex format:

```text
v2.0 raw
BE 5F 00 40 00 00 00 00 00 00 00 00 00 00 02 03
```

- **Line 1 (`v2.0 raw`):** Required Logisim RAM image header.
- **Subsequent Tokens:** Whitespace-separated hexadecimal bytes (`00`–`FF`), loaded sequentially into `RAM[0x0]` through `RAM[0xF]`. Unspecified trailing addresses default to `0x00`.

## 3. Distinguishing Instructions, Addresses, and Data in RAM

A byte in RAM (e.g., `0x5F` or `0x03`) has no hardware type tag; its meaning depends on whether `PC` fetches it into `IR` (`T3`) or a memory-reference instruction reads it as data (`T5`):

| Byte Location | Fetched By | Interpretation |
|---|---|---|
| `0x0` .. `HLT` address | `T3` (`PC -> MAR -> IR`) | **Instruction Byte:** `IR[7:4]` = Opcode (`0,4,5,7,8,9,B`), `IR[3:0]` = 4-bit target RAM address (or 3-bit immediate bit index `IR[2:0]` for `BCLR`). |
| Target address referenced by `LDA`/`ADD`/`SUB`/`XNOR` | `T5` (`IR[3:0] -> MAR -> ACC/B`) | **Data Operand Byte:** Unsigned 8-bit integer (`0`–`255`, `0x00`–`0xFF`). |
| Unreferenced addresses (`0x00`) | Neither `PC` nor `MAR` | **Unused / Zero Padding.** |

## 4. Non-RAM Testbench Initialization

Three standalone `.circ` testbenches under `ALU_Implementation/tests/` do **not** load external `.txt` RAM files:
- [`ALU_Testbench.circ`](../ALU_Testbench.circ): Driven by Logisim input pins (`A`, `B`, `Su`) stepped through 14 combinational vectors.
- [`CPU_ALU_Bus_Test.circ`](../CPU_ALU_Bus_Test.circ): Driven by Logisim control/data input pins and clock pulses across 7 bus-transfer steps.
- [`OUT_Register_8bit_Test.circ`](../OUT_Register_8bit_Test.circ): Driven by Logisim 8-bit input pins + `Lo` load-enable + clock across 7 output vectors (`00, 01, 0F, 2A, 55, 80, FF`).

## 5. How to Fill In RAM (Theory & Step-by-Step Design)

Because the SAP-1 CPU uses a **4-bit Program Counter (`PC`)** and a **shared 16-byte (`0x0`–`0xF`) Von Neumann RAM**, filling in RAM means packing both your **machine instructions** and your **8-bit data operands** into those 16 bytes without collisions.

### Step 1: Partition the 16-Byte Address Space (`0x0`–`0xF`)
1. **Code Region (`0x0` upward):** On `Reset`, `PC` always starts at `0x0` and increments by `1` after every instruction fetch (`T2`). Therefore, place your first instruction at `0x0`, subsequent instructions at `0x1, 0x2, ...`, and terminate with `HLT` (`0x40`).
2. **Data Region (High Addresses, e.g., `0xE`–`0xF` or `0x8`–`0xF`):** Place operands at high addresses (after `HLT`) so the `PC` never reaches them and accidentally tries to execute data as instructions.
3. **Padding:** Fill any unused addresses between `HLT` and your data bytes with `00`.

### Step 2: Convert Each Data Operand to 2-Digit Hex (`00`–`FF`)
Every data value must be an unsigned 8-bit integer (`0`–`255`), written as 2 hexadecimal digits:
- Example: `2` -> `02`, `3` -> `03`, `45` -> `2D`, `255` -> `FF`.

### Step 3: Encode Each Instruction as 1 Byte (`[Opcode][Operand]`)
Every SAP-1 instruction is **8 bits (2 hex digits)**:
- **High Nibble (`IR[7:4]`):** 4-bit Opcode (`0` = `OUT`, `4` = `HLT`, `5` = `ADD`, `7` = `SUB`, `8` = `BCLR`, `9` = `XNOR`, `B` = `LDA`).
- **Low Nibble (`IR[3:0]`):**
  - For memory-reference instructions (`LDA`, `ADD`, `SUB`, `XNOR`): the **4-bit RAM address (`0`–`F`)** where the operand lives.
  - For `BCLR`: the **3-bit bit index (`0`–`7`)** to clear in `ACC` (`0x80`–`0x87`).
  - For `OUT` and `HLT`: `0` (`0x00` and `0x40`).

### Step 4: Worked Example (`2 + 3`)
1. **Assign Data Addresses:** Put `2` (`02`) at `0xE` and `3` (`03`) at `0xF`.
2. **Write & Encode Instructions from `0x0`:**
   - `0x0`: `LDA 0xE` -> Opcode `B` + Addr `E` = **`BE`** (`ACC <- RAM[0xE]`)
   - `0x1`: `ADD 0xF` -> Opcode `5` + Addr `F` = **`5F`** (`ACC <- ACC + RAM[0xF]`)
   - `0x2`: `OUT` -> Opcode `0` + Unused `0` = **`00`** (`OUT <- ACC`)
   - `0x3`: `HLT` -> Opcode `4` + Unused `0` = **`40`** (stop clock)
3. **Assemble the 16-Byte Image (`v2.0 raw`):**
   ```text
   v2.0 raw
   BE 5F 00 40 00 00 00 00 00 00 00 00 00 00 02 03
   ```
4. **Load into Logisim:** Either save that text as a `.txt` file and use **RAM -> Load Image...**, or right-click `RAM` -> **Edit Contents...** and type the 16 hex bytes into slots `0` through `F`.

### Common Pitfalls to Avoid
- **Address Collision:** Never store data at an address `<=` your `HLT` address, and ensure `code_length + data_count <= 16`.
- **Missing `OUT`:** `ADD`, `SUB`, `XNOR`, and `BCLR` write to `ACC`, not `OUT_Register`; always place `OUT` (`00`) before `HLT` (`40`) to latch the answer onto the Binary/Hex/Decimal displays.
- **Confusing Value vs. Address:** In `5F`, `F` is RAM address `0xF` (where `03` is stored), **not** the literal number `15` (except for `BCLR`, where the low nibble is an immediate bit index `0`–`7`).
