# SAP-1 Dual-Opcode Test Cases (Repo Custom + Standard SAP-1 + Mixed)

**Verified 8-Bit Circuits:**
- [FINAL-ACTIVITY-CAO_8BIT_COMPLETED.circ](file:///c:/Users/Gab/sap-1/ALU_Implementation/FINAL-ACTIVITY-CAO_8BIT_COMPLETED.circ) (`DUAL_01`–`DUAL_13`)
- [FINAL-ACTIVITY-CAO_8BIT_XNOR_BCLR.circ](file:///c:/Users/Gab/sap-1/ALU_Implementation/FINAL-ACTIVITY-CAO_8BIT_XNOR_BCLR.circ) (`DUAL_01`–`DUAL_14`)
- Also supported on `8BIT_OUTPUT_MONITOR_FINAL.circ`, `8BIT_OUTPUT_MONITOR.circ`, and `8BIT_UPGRADED.circ`.

**RAM Loader Directory:** [dual_opcode_programs](file:///c:/Users/Gab/sap-1/ALU_Implementation/tests/dual_opcode_programs)

---

## 1. Configured Dual-Opcode Encoding Reference

| Mnemonic | Repo Custom Format | Standard SAP-1 Format | Notes |
|---|---|---|---|
| `LDA addr` | `B` (`1011 aaaa`) | `0` (`0000 aaaa`, `addr ≠ 0`) | e.g., `B9` or `09` (`LDA 9h`) |
| `ADD addr` | `5` (`0101 aaaa`) | `1` (`0001 aaaa`) | e.g., `5A` or `1A` (`ADD Ah`) |
| `SUB addr` | `7` (`0111 aaaa`) | `2` (`0010 aaaa`) | e.g., `7B` or `2B` (`SUB Bh`) |
| `OUT` | `00` (`0000 0000`) | `E` (`1110 xxxx`) | `00` (`addr=0`) = `OUT`; `01`–`0F` = `LDA` |
| `HLT` | `4` (`0100 xxxx`) | `F` (`1111 xxxx`) | e.g., `40` or `F0` |
| `BCLR bit` | `8` (`1000 0bbb`) | — | `8BIT_XNOR_BCLR.circ` only |
| `XNOR addr` | `9` (`1001 aaaa`) | — | `8BIT_XNOR_BCLR.circ` only |
| Unused / No-op | `3`, `6`, `8`*, `9`*, `A`, `C`, `D` | — | Safe no-op (*`8`/`9` unused on base 8-bit CPU) |

---

## 2. Side-by-Side Equivalence Pairs (Repo vs. Standard vs. Mixed)

| Operation | Repo Format (`B/5/7/00/4`) | Standard SAP-1 Format (`01–0F/1/2/E/F`) | Mixed Format | Expected `ACC` / `OUT` |
|---|---|---|---|---|
| `LDA 9h; OUT; HLT` (`0x55`) | `B9 00 40 ... 55` | `09 E0 F0 ... 55` (`DUAL_01`) | `0F 00 F0 ... A5` (`DUAL_02`) | `55` (`85`) / `A5` (`165`) |
| `40 + 50 = 90` | `BE 5F 00 40 ... 28 32` (`TC-22`) | `0E 1F E0 F0 ... 28 32` (`DUAL_03`) | — | `5A` (`90`), `Z=0, C=0` |
| `200 + 100 = 44` (Ovf) | `BE 5F 00 40 ... C8 64` (`TC-28`) | `0E 1F E0 F0 ... C8 64` (`DUAL_04`) | — | `2C` (`44`), `Z=0, C=1` |
| `255 + 1 = 0` (Ovf+Zero) | `BE 5F 00 40 ... FF 01` (`TC-29`) | `0E 1F E0 F0 ... FF 01` (`DUAL_05`) | — | `00` (`0`), `Z=1, C=1` |
| `100 - 40 = 60` | `BE 7F 00 40 ... 64 28` (`TC-33`) | `0E 2F E0 F0 ... 64 28` (`DUAL_06`) | — | `3C` (`60`), `Z=0, C=1` |
| `50 - 50 = 0` (Zero) | `BE 7E 00 40 ... 32 00` | `0E 2E E0 F0 ... 32 00` (`DUAL_07`) | — | `00` (`0`), `Z=1, C=1` |
| `10 - 20 = 246` (Borrow) | `BE 7F 00 40 ... 0A 14` (`TC-37`) | `0E 2F E0 F0 ... 0A 14` (`DUAL_08`) | — | `F6` (`246`), `Z=0, C=0` |
| `55h + 27h - 42h = 3Ah` | `B9 5A 7B 00 40 ... 55 27 42` (`TC-61`) | `09 1A 2B E0 F0 ... 55 27 42` (`TC-62`) | `B9 1A 2B 00 F0 ... 55 27 42` (`TC-63`) | `3A` (`58`), `Z=0, C=1` |
| `OUT` Retention | `BD 00 5E 00 5F 40 ... 32 50 46` (`TC-42`) | `0D E0 1E E0 1F F0 ... 32 50 46` (`DUAL_09`) | — | `ACC=C8`, `OUT=82` (`130`) |
| `HLT` Stops Next | `BE 00 40 BF 00 40 ... 28 64` (`TC-44`) | `0E E0 F0 0F E0 F0 ... 28 64` (`DUAL_10`) | — | `28` (`40`), `MAR=0010` |
| 5-Op Chain (`0xAD`) | `BB 5C 5D 5E 7F 00 40 ...` (`TC-40`) | — | `0B 5C 1D 5E 2F E0 40 ...` (`DUAL_11`) | `AD` (`173`), `Z=0, C=1` |
| `200 - 80 + 30 = 150` | `BD 7E 5F 00 40 ... C8 50 1E` (`TC-41`) | — | `BD 2E 1F 00 F0 ... C8 50 1E` (`DUAL_12`) | `96` (`150`), `Z=0, C=0` |
| `XNOR` + `BCLR` (`98`) | `BE 9F 80 00 40 ... CC AA` (`XB_21`) | — | `0E 9F 80 E0 F0 ... CC AA` (`DUAL_14`) | `98` (`152`), `8BIT_XNOR_BCLR` |

---

## 3. Complete Dual-Opcode Test Suite (`TC-64`–`TC-77`, 14 Loaders)

| Test ID | File | Mode | Complete 16-Byte RAM (`0x0`–`0xF`) | Expected `ACC` | Expected `OUT_8bit` (Dec, Hex, Bin) | `T6` Flags (`Z`, `C`) | `MAR` | Status |
|---|---|---|---|---|---|---|---|---|
| **TC-64** | `DUAL_01_STD_LDA_9h_55.txt` | Std | `09 E0 F0 00 00 00 00 00 00 55 00 00 00 00 00 00` | `85` (`55`) | `85` (`55`, `0101 0101`) | `Z=1, C=0` | `0010` | **PASS** |
| **TC-65** | `DUAL_02_DISAMBIG_0F_00_F0_A5.txt` | Mix (`0x0`) | `0F 00 F0 00 00 00 00 00 00 00 00 00 00 00 00 A5` | `165` (`A5`) | `165` (`A5`, `1010 0101`) | `Z=1, C=0` | `0010` | **PASS** |
| **TC-66** | `DUAL_03_STD_ADD_28_32_eq_5A.txt` | Std | `0E 1F E0 F0 00 00 00 00 00 00 00 00 00 00 28 32` | `90` (`5A`) | `90` (`5A`, `0101 1010`) | `Z=0, C=0` | `0011` | **PASS** |
| **TC-67** | `DUAL_04_STD_ADD_OVF_C8_64_eq_2C.txt` | Std | `0E 1F E0 F0 00 00 00 00 00 00 00 00 00 00 C8 64` | `44` (`2C`) | `44` (`2C`, `0010 1100`) | `Z=0, C=1` | `0011` | **PASS** |
| **TC-68** | `DUAL_05_STD_ADD_OVF_ZERO_FF_01_eq_00.txt` | Std | `0E 1F E0 F0 00 00 00 00 00 00 00 00 00 00 FF 01` | `0` (`00`) | `0` (`00`, `0000 0000`) | `Z=1, C=1` | `0011` | **PASS** |
| **TC-69** | `DUAL_06_STD_SUB_64_28_eq_3C.txt` | Std | `0E 2F E0 F0 00 00 00 00 00 00 00 00 00 00 64 28` | `60` (`3C`) | `60` (`3C`, `0011 1100`) | `Z=0, C=1` | `0011` | **PASS** |
| **TC-70** | `DUAL_07_STD_SUB_ZERO_32_32_eq_00.txt` | Std | `0E 2E E0 F0 00 00 00 00 00 00 00 00 00 00 32 00` | `0` (`00`) | `0` (`00`, `0000 0000`) | `Z=1, C=1` | `0011` | **PASS** |
| **TC-71** | `DUAL_08_STD_SUB_BORROW_0A_14_eq_F6.txt` | Std | `0E 2F E0 F0 00 00 00 00 00 00 00 00 00 00 0A 14` | `246` (`F6`) | `246` (`F6`, `1111 0110`) | `Z=0, C=0` | `0011` | **PASS** |
| **TC-72** | `DUAL_09_STD_OUT_RETENTION_82.txt` | Std | `0D E0 1E E0 1F F0 00 00 00 00 00 00 00 32 50 46` | `200` (`C8`) | `130` (`82`, `1000 0010`) | `Z=0, C=0` | `0101` | **PASS** |
| **TC-73** | `DUAL_10_STD_HLT_F0_STOPS_BEFORE_NEXT.txt` | Std | `0E E0 F0 0F E0 F0 00 00 00 00 00 00 00 00 28 64` | `40` (`28`) | `40` (`28`, `0010 1000`) | `Z=1, C=0` | `0010` | **PASS** |
| **TC-74** | `DUAL_11_MIX_ALL_OPCODES_AD.txt` | Mix | `0B 5C 1D 5E 2F E0 40 00 00 00 00 44 08 55 11 05` | `173` (`AD`) | `173` (`AD`, `1010 1101`) | `Z=0, C=1` | `0110` | **PASS** |
| **TC-75** | `DUAL_12_MIX_REPO_LDA_STD_SUB_ADD_96.txt` | Mix | `BD 2E 1F 00 F0 00 00 00 00 00 00 00 00 C8 50 1E` | `150` (`96`) | `150` (`96`, `1001 0110`) | `Z=0, C=0` | `0100` | **PASS** |
| **TC-76** | `DUAL_13_UNSUP_30_WITH_STD_E0_F0.txt` | Std + No-op | `30 0F E0 F0 00 00 00 00 00 00 00 00 00 00 00 77` | `119` (`77`) | `119` (`77`, `0111 0111`) | `Z=1, C=0` | `0011` | **PASS** |
| **TC-77** | `DUAL_14_XNOR_BCLR_WITH_STD_98.txt` | Mix (`XB`) | `0E 9F 80 E0 F0 00 00 00 00 00 00 00 00 00 CC AA` | `152` (`98`) | `152` (`98`, `1001 1000`) | `Z=0, C=0` | `0100` | **PASS** *(on `8BIT_XNOR_BCLR`)* |
