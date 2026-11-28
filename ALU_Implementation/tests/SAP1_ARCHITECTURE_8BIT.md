# SAP-1 8-Bit Architecture Reference

**Upgraded Circuit:** [FINAL-ACTIVITY-CAO_8BIT_UPGRADED.circ](file:///home/gladwin/Documents/pagaaral/logism%202/ALU_Implementation/FINAL-ACTIVITY-CAO_8BIT_UPGRADED.circ)  
**Verified 4-Bit Source (Preserved):** [FINAL-ACTIVITY-CAO_ALU_VERIFIED.circ](file:///home/gladwin/Documents/pagaaral/logism%202/ALU_Implementation/FINAL-ACTIVITY-CAO_ALU_VERIFIED.circ)

---

## 1. Why the 8-Bit Upgrade Was Needed

In the original SAP-1 circuit (`FINAL-ACTIVITY-CAO_ALU_VERIFIED.circ` and `FINAL-ACTIVITY-CAO_TESTED.circ`), `RAM` (`16 × 8-bit`) and `OUT_Register` (`8-bit`) were already 8 bits wide, but `Accumulator`, `B_Register`, `ALU`, and `Common_Bus` were **4-bit**. A splitter at the RAM output (`Splitter (890,1110)`) discarded bits `[7:4]`, and a constant `0x0` padded `OUT_Register[7:4]`, limiting all arithmetic and register storage to `0–15`.

In [FINAL-ACTIVITY-CAO_8BIT_UPGRADED.circ](file:///home/gladwin/Documents/pagaaral/logism%202/ALU_Implementation/FINAL-ACTIVITY-CAO_8BIT_UPGRADED.circ), the entire data path (`RAM` → `Common_Bus` → `Accumulator` / `B_Register` / `ALU` → `OUT_Register` → `D7–D0` & 2-digit Hex Display) is **8 bits wide** (`0–255` / `0x00–0xFF`), while the address path (`PC`, `MAR_Register`, `IR[3:0]`, `RAM Address`) remains **4 bits wide** (`16` addresses `0x0–0xF`).

---

## 2. Component Width Table

| Component | Original Width | Upgraded Width | Notes |
|---|---|---|---|
| `RAM` (`main` & `RAM`) | 4-bit addr, 8-bit data | **4-bit addr, 8-bit data** | Retained; `str` tied to `0x0` to prevent destructive reads |
| `PC` | 4-bit | **4-bit** | Zero-extended to 8 bits via `Bit Extender` + `Controlled Buffer` when `Ep=1` |
| `MAR_Register` | 4-bit (`B_Register`) | **4-bit** (dedicated `MAR_Register`) | Receives `Common_Bus[3:0]` via `Splitter (2280,1340)` |
| `Instruction Register` | 8-bit | **8-bit** | `[7:4]` opcode → `instruction-decoder`; `[3:0]` zero-extended when `~Ei=0` |
| `instruction-decoder` | 4-bit opcode | **4-bit opcode** | Retained: `LDA=B`, `ADD=5`, `SUB=7`, `OUT=0`, `HLT=4` |
| `Common_Bus` | 4-bit | **8-bit** | Single active tri-state driver at a time (`RAM`, `PC`, `IR`, `ACC`, or `ALU`) |
| `Accumulator` | 4-bit | **8-bit** | Loads/stores `0–255`; `A_Out` (8-bit) → `ALU` & `OUT_Register`; `Bus_Out` (8-bit) → `Common_Bus` |
| `B_Register` | 4-bit | **8-bit** | Loads/stores `0–255` from `Common_Bus` when `~Lb=0`; `B_Out` (8-bit) → `ALU` |
| `ALU` | 4-bit | **8-bit** | 8-bit `Adder` + 8-bit `XOR` + `Bit Extender (1→8, sign)` + 8-bit `Controlled Buffer` |
| `ALU_Zero` | 4-bit `NOR` | **8-bit `Comparator` (`= 0x00`)** | Asserted (`1`) iff all 8 bits of `Adder` sum equal `0x00` |
| `ALU_Cout` | 4-bit `Adder` `cout` | **8-bit `Adder` `cout`** | Add overflow (`A+B ≥ 256` → `1`); Sub carry/no-borrow (`A ≥ B` → `1`, borrow `A < B` → `0`) |
| `OUT_Register` | 8-bit (zero-padded) | **8-bit (direct from `ACC_Out`)** | Latches full 8-bit `ACC_Out` when `~Lo=0` |
| `D7–D0` LEDs & Hex | 8-bit LEDs, 2-digit Hex | **8-bit LEDs, 2-digit Hex** | Both driven directly from `OUT_Register.Q_Out` |

---

## 3. Instruction Set & Timing

| Mnemonic | Opcode (`[7:4]`) | Hex Prefix | Operation |
|---|---|---|---|
| `LDA addr` | `1011` | `B` | `ACC ← RAM[addr]` (full 8-bit) |
| `ADD addr` | `0101` | `5` | `ACC ← (ACC + RAM[addr]) mod 256`; `ALU_Cout = carry`, `ALU_Zero = (sum == 0)` |
| `SUB addr` | `0111` | `7` | `ACC ← (ACC - RAM[addr]) mod 256`; `ALU_Cout = ~borrow`, `ALU_Zero = (diff == 0)` |
| `OUT` | `0000` | `0` | `OUT_Register ← ACC` (full 8-bit) |
| `HLT` | `0100` | `4` | Stops `CLK` |

- **Timing (`ring-counter` `T1–T6`):** `T1` (`Ep, ~Lm`), `T2` (`Cp`), `T3` (`~CE, ~Li`), `T4–T6` (execute). Unchanged from the verified baseline.
