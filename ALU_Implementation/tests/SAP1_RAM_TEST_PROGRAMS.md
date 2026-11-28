# SAP-1 8-Bit RAM Test Programs (TEST 01 – TEST 45)

**Upgraded Circuit:** [FINAL-ACTIVITY-CAO_8BIT_UPGRADED.circ](file:///home/gladwin/Documents/pagaaral/logism%202/ALU_Implementation/FINAL-ACTIVITY-CAO_8BIT_UPGRADED.circ)  
**RAM Loader Files:** [ram_programs](file:///home/gladwin/Documents/pagaaral/logism%202/ALU_Implementation/tests/ram_programs)

## Instruction Encoding (`[7:4]` Opcode, `[3:0]` Address)

| Mnemonic | Binary | Hex | Operation |
|---|---|---|---|
| `LDA addr` | `1011` | `B` | `ACC ← RAM[addr]` (8-bit) |
| `ADD addr` | `0101` | `5` | `ACC ← (ACC + RAM[addr]) mod 256` |
| `SUB addr` | `0111` | `7` | `ACC ← (ACC - RAM[addr]) mod 256` |
| `OUT` | `0000` | `0` | `OUT_Register ← ACC` (8-bit) |
| `HLT` | `0100` | `4` | Stops `CLK` |

## 45-Test RAM Program Directory

| ID | File | Description | RAM (`addr: hex`) | Expected `ACC` | Expected `OUT_8bit` (Dec, Hex) |
|---|---|---|---|---|---|
| **TEST 01** | [TEST_01_LDA_0.txt](file:///home/gladwin/Documents/pagaaral/logism%202/ALU_Implementation/tests/ram_programs/TEST_01_LDA_0.txt) | Load 0 (0x00) | `0:BF, 1:00, 2:40` | `0000 0000` | `0000 0000` (`0`, `00`) |
| **TEST 02** | [TEST_02_LDA_1.txt](file:///home/gladwin/Documents/pagaaral/logism%202/ALU_Implementation/tests/ram_programs/TEST_02_LDA_1.txt) | Load 1 (0x01, D0) | `0:BF, 1:00, 2:40, F:01` | `0000 0001` | `0000 0001` (`1`, `01`) |
| **TEST 03** | [TEST_03_LDA_5.txt](file:///home/gladwin/Documents/pagaaral/logism%202/ALU_Implementation/tests/ram_programs/TEST_03_LDA_5.txt) | Load 5 (0x05) | `0:BF, 1:00, 2:40, F:05` | `0000 0101` | `0000 0101` (`5`, `05`) |
| **TEST 04** | [TEST_04_LDA_10.txt](file:///home/gladwin/Documents/pagaaral/logism%202/ALU_Implementation/tests/ram_programs/TEST_04_LDA_10.txt) | Load 10 (0x0A) | `0:BF, 1:00, 2:40, F:0A` | `0000 1010` | `0000 1010` (`10`, `0A`) |
| **TEST 05** | [TEST_05_LDA_15.txt](file:///home/gladwin/Documents/pagaaral/logism%202/ALU_Implementation/tests/ram_programs/TEST_05_LDA_15.txt) | Load 15 (0x0F) | `0:BF, 1:00, 2:40, F:0F` | `0000 1111` | `0000 1111` (`15`, `0F`) |
| **TEST 06** | [TEST_06_LDA_16.txt](file:///home/gladwin/Documents/pagaaral/logism%202/ALU_Implementation/tests/ram_programs/TEST_06_LDA_16.txt) | Load 16 (0x10, D4) | `0:BF, 1:00, 2:40, F:10` | `0001 0000` | `0001 0000` (`16`, `10`) |
| **TEST 07** | [TEST_07_LDA_40.txt](file:///home/gladwin/Documents/pagaaral/logism%202/ALU_Implementation/tests/ram_programs/TEST_07_LDA_40.txt) | Load 40 (0x28) | `0:BF, 1:00, 2:40, F:28` | `0010 1000` | `0010 1000` (`40`, `28`) |
| **TEST 08** | [TEST_08_LDA_50.txt](file:///home/gladwin/Documents/pagaaral/logism%202/ALU_Implementation/tests/ram_programs/TEST_08_LDA_50.txt) | Load 50 (0x32) | `0:BF, 1:00, 2:40, F:32` | `0011 0010` | `0011 0010` (`50`, `32`) |
| **TEST 09** | [TEST_09_LDA_60.txt](file:///home/gladwin/Documents/pagaaral/logism%202/ALU_Implementation/tests/ram_programs/TEST_09_LDA_60.txt) | Load 60 (0x3C) | `0:BF, 1:00, 2:40, F:3C` | `0011 1100` | `0011 1100` (`60`, `3C`) |
| **TEST 10** | [TEST_10_LDA_100.txt](file:///home/gladwin/Documents/pagaaral/logism%202/ALU_Implementation/tests/ram_programs/TEST_10_LDA_100.txt) | Load 100 (0x64) | `0:BF, 1:00, 2:40, F:64` | `0110 0100` | `0110 0100` (`100`, `64`) |
| **TEST 11** | [TEST_11_LDA_150.txt](file:///home/gladwin/Documents/pagaaral/logism%202/ALU_Implementation/tests/ram_programs/TEST_11_LDA_150.txt) | Load 150 (0x96) | `0:BF, 1:00, 2:40, F:96` | `1001 0110` | `1001 0110` (`150`, `96`) |
| **TEST 12** | [TEST_12_LDA_200.txt](file:///home/gladwin/Documents/pagaaral/logism%202/ALU_Implementation/tests/ram_programs/TEST_12_LDA_200.txt) | Load 200 (0xC8) | `0:BF, 1:00, 2:40, F:C8` | `1100 1000` | `1100 1000` (`200`, `C8`) |
| **TEST 13** | [TEST_13_BIT_D1_02.txt](file:///home/gladwin/Documents/pagaaral/logism%202/ALU_Implementation/tests/ram_programs/TEST_13_BIT_D1_02.txt) | Walking bit D1 (0x02) | `0:BF, 1:00, 2:40, F:02` | `0000 0010` | `0000 0010` (`2`, `02`) |
| **TEST 14** | [TEST_14_BIT_D2_04.txt](file:///home/gladwin/Documents/pagaaral/logism%202/ALU_Implementation/tests/ram_programs/TEST_14_BIT_D2_04.txt) | Walking bit D2 (0x04) | `0:BF, 1:00, 2:40, F:04` | `0000 0100` | `0000 0100` (`4`, `04`) |
| **TEST 15** | [TEST_15_BIT_D3_08.txt](file:///home/gladwin/Documents/pagaaral/logism%202/ALU_Implementation/tests/ram_programs/TEST_15_BIT_D3_08.txt) | Walking bit D3 (0x08) | `0:BF, 1:00, 2:40, F:08` | `0000 1000` | `0000 1000` (`8`, `08`) |
| **TEST 16** | [TEST_16_BIT_D5_20.txt](file:///home/gladwin/Documents/pagaaral/logism%202/ALU_Implementation/tests/ram_programs/TEST_16_BIT_D5_20.txt) | Walking bit D5 (0x20) | `0:BF, 1:00, 2:40, F:20` | `0010 0000` | `0010 0000` (`32`, `20`) |
| **TEST 17** | [TEST_17_BIT_D6_40.txt](file:///home/gladwin/Documents/pagaaral/logism%202/ALU_Implementation/tests/ram_programs/TEST_17_BIT_D6_40.txt) | Walking bit D6 (0x40) | `0:BF, 1:00, 2:40, F:40` | `0100 0000` | `0100 0000` (`64`, `40`) |
| **TEST 18** | [TEST_18_BIT_D7_80.txt](file:///home/gladwin/Documents/pagaaral/logism%202/ALU_Implementation/tests/ram_programs/TEST_18_BIT_D7_80.txt) | Walking bit D7 (0x80) | `0:BF, 1:00, 2:40, F:80` | `1000 0000` | `1000 0000` (`128`, `80`) |
| **TEST 19** | [TEST_19_BIT_55_AA_FF.txt](file:///home/gladwin/Documents/pagaaral/logism%202/ALU_Implementation/tests/ram_programs/TEST_19_BIT_55_AA_FF.txt) | Bit patterns 0x55, 0xAA, 0xFF | `0:BD, 1:00, 2:BE, 4:BF, 6:40, D:55, E:AA, F:FF` | `1111 1111` | `1111 1111` (`255`, `FF`) |
| **TEST 20** | [TEST_20_ADD_5_3_eq_8.txt](file:///home/gladwin/Documents/pagaaral/logism%202/ALU_Implementation/tests/ram_programs/TEST_20_ADD_5_3_eq_8.txt) | ADD-01: 5 + 3 = 8 | `0:BE, 1:5F, 3:40, E:05, F:03` | `0000 1000` | `0000 1000` (`8`, `08`) |
| **TEST 21** | [TEST_21_ADD_10_20_eq_30.txt](file:///home/gladwin/Documents/pagaaral/logism%202/ALU_Implementation/tests/ram_programs/TEST_21_ADD_10_20_eq_30.txt) | ADD-02: 10 + 20 = 30 | `0:BE, 1:5F, 3:40, E:0A, F:14` | `0001 1110` | `0001 1110` (`30`, `1E`) |
| **TEST 22** | [TEST_22_ADD_40_50_eq_90.txt](file:///home/gladwin/Documents/pagaaral/logism%202/ALU_Implementation/tests/ram_programs/TEST_22_ADD_40_50_eq_90.txt) | ADD-03: 40 + 50 = 90 | `0:BE, 1:5F, 3:40, E:28, F:32` | `0101 1010` | `0101 1010` (`90`, `5A`) |
| **TEST 23** | [TEST_23_ADD3_40_50_60_150.txt](file:///home/gladwin/Documents/pagaaral/logism%202/ALU_Implementation/tests/ram_programs/TEST_23_ADD3_40_50_60_150.txt) | ADD-04: 40 + 50 + 60 = 150 (Acceptance) | `0:BD, 1:5E, 2:5F, 4:40, D:28, E:32, F:3C` | `1001 0110` | `1001 0110` (`150`, `96`) |
| **TEST 24** | [TEST_24_ADD_100_50_eq_150.txt](file:///home/gladwin/Documents/pagaaral/logism%202/ALU_Implementation/tests/ram_programs/TEST_24_ADD_100_50_eq_150.txt) | ADD-05: 100 + 50 = 150 | `0:BE, 1:5F, 3:40, E:64, F:32` | `1001 0110` | `1001 0110` (`150`, `96`) |
| **TEST 25** | [TEST_25_ADD_100_100_eq_200.txt](file:///home/gladwin/Documents/pagaaral/logism%202/ALU_Implementation/tests/ram_programs/TEST_25_ADD_100_100_eq_200.txt) | ADD-06: 100 + 100 = 200 | `0:BE, 1:5E, 3:40, E:64` | `1100 1000` | `1100 1000` (`200`, `C8`) |
| **TEST 26** | [TEST_26_ADD_120_120_eq_240.txt](file:///home/gladwin/Documents/pagaaral/logism%202/ALU_Implementation/tests/ram_programs/TEST_26_ADD_120_120_eq_240.txt) | ADD-07: 120 + 120 = 240 | `0:BE, 1:5E, 3:40, E:78` | `1111 0000` | `1111 0000` (`240`, `F0`) |
| **TEST 27** | [TEST_27_ADD_200_50_eq_250.txt](file:///home/gladwin/Documents/pagaaral/logism%202/ALU_Implementation/tests/ram_programs/TEST_27_ADD_200_50_eq_250.txt) | ADD-08: 200 + 50 = 250 | `0:BE, 1:5F, 3:40, E:C8, F:32` | `1111 1010` | `1111 1010` (`250`, `FA`) |
| **TEST 28** | [TEST_28_ADD_200_100_ovf_44.txt](file:///home/gladwin/Documents/pagaaral/logism%202/ALU_Implementation/tests/ram_programs/TEST_28_ADD_200_100_ovf_44.txt) | ADD-09: 200 + 100 = 44 (Carry=1) | `0:BE, 1:5F, 3:40, E:C8, F:64` | `0010 1100` | `0010 1100` (`44`, `2C`) |
| **TEST 29** | [TEST_29_ADD_255_1_ovf_0.txt](file:///home/gladwin/Documents/pagaaral/logism%202/ALU_Implementation/tests/ram_programs/TEST_29_ADD_255_1_ovf_0.txt) | ADD-10: 255 + 1 = 0 (Z=1, Carry=1) | `0:BE, 1:5F, 3:40, E:FF, F:01` | `0000 0000` | `0000 0000` (`0`, `00`) |
| **TEST 30** | [TEST_30_ADD_255_255_ovf_254.txt](file:///home/gladwin/Documents/pagaaral/logism%202/ALU_Implementation/tests/ram_programs/TEST_30_ADD_255_255_ovf_254.txt) | ADD-11: 255 + 255 = 254 (Carry=1) | `0:BE, 1:5E, 3:40, E:FF` | `1111 1110` | `1111 1110` (`254`, `FE`) |
| **TEST 31** | [TEST_31_SUB_10_5_eq_5.txt](file:///home/gladwin/Documents/pagaaral/logism%202/ALU_Implementation/tests/ram_programs/TEST_31_SUB_10_5_eq_5.txt) | SUB-01: 10 - 5 = 5 | `0:BE, 1:7F, 3:40, E:0A, F:05` | `0000 0101` | `0000 0101` (`5`, `05`) |
| **TEST 32** | [TEST_32_SUB_50_20_eq_30.txt](file:///home/gladwin/Documents/pagaaral/logism%202/ALU_Implementation/tests/ram_programs/TEST_32_SUB_50_20_eq_30.txt) | SUB-02: 50 - 20 = 30 | `0:BE, 1:7F, 3:40, E:32, F:14` | `0001 1110` | `0001 1110` (`30`, `1E`) |
| **TEST 33** | [TEST_33_SUB_100_40_eq_60.txt](file:///home/gladwin/Documents/pagaaral/logism%202/ALU_Implementation/tests/ram_programs/TEST_33_SUB_100_40_eq_60.txt) | SUB-03: 100 - 40 = 60 | `0:BE, 1:7F, 3:40, E:64, F:28` | `0011 1100` | `0011 1100` (`60`, `3C`) |
| **TEST 34** | [TEST_34_SUB_150_50_eq_100.txt](file:///home/gladwin/Documents/pagaaral/logism%202/ALU_Implementation/tests/ram_programs/TEST_34_SUB_150_50_eq_100.txt) | SUB-04: 150 - 50 = 100 | `0:BE, 1:7F, 3:40, E:96, F:32` | `0110 0100` | `0110 0100` (`100`, `64`) |
| **TEST 35** | [TEST_35_SUB_255_1_eq_254.txt](file:///home/gladwin/Documents/pagaaral/logism%202/ALU_Implementation/tests/ram_programs/TEST_35_SUB_255_1_eq_254.txt) | SUB-05: 255 - 1 = 254 | `0:BE, 1:7F, 3:40, E:FF, F:01` | `1111 1110` | `1111 1110` (`254`, `FE`) |
| **TEST 36** | [TEST_36_SUB_10_10_eq_0.txt](file:///home/gladwin/Documents/pagaaral/logism%202/ALU_Implementation/tests/ram_programs/TEST_36_SUB_10_10_eq_0.txt) | SUB-06: 10 - 10 = 0 (Z=1, C=1) | `0:BE, 1:7E, 3:40, E:0A` | `0000 0000` | `0000 0000` (`0`, `00`) |
| **TEST 37** | [TEST_37_SUB_10_20_eq_246.txt](file:///home/gladwin/Documents/pagaaral/logism%202/ALU_Implementation/tests/ram_programs/TEST_37_SUB_10_20_eq_246.txt) | SUB-07: 10 - 20 = 246 (Borrow: C=0) | `0:BE, 1:7F, 3:40, E:0A, F:14` | `1111 0110` | `1111 0110` (`246`, `F6`) |
| **TEST 38** | [TEST_38_SUB_0_1_eq_255.txt](file:///home/gladwin/Documents/pagaaral/logism%202/ALU_Implementation/tests/ram_programs/TEST_38_SUB_0_1_eq_255.txt) | SUB-08: 0 - 1 = 255 (Borrow: C=0) | `0:BE, 1:7F, 3:40, F:01` | `1111 1111` | `1111 1111` (`255`, `FF`) |
| **TEST 39** | [TEST_39_SUB_200_100_eq_100.txt](file:///home/gladwin/Documents/pagaaral/logism%202/ALU_Implementation/tests/ram_programs/TEST_39_SUB_200_100_eq_100.txt) | SUB-09: 200 - 100 = 100 | `0:BE, 1:7F, 3:40, E:C8, F:64` | `0110 0100` | `0110 0100` (`100`, `64`) |
| **TEST 40** | [TEST_40_MIX_44_08_55_11_05_AD.txt](file:///home/gladwin/Documents/pagaaral/logism%202/ALU_Implementation/tests/ram_programs/TEST_40_MIX_44_08_55_11_05_AD.txt) | Mix: 0x44+0x08+0x55+0x11-0x05 = 0xAD (173) | `0:BB, 1:5C, 2:5D, 3:5E, 4:7F, 6:40, B:44, C:08, D:55, E:11, F:05` | `1010 1101` | `1010 1101` (`173`, `AD`) |
| **TEST 41** | [TEST_41_MIX_SUB_ADD_200_80_30.txt](file:///home/gladwin/Documents/pagaaral/logism%202/ALU_Implementation/tests/ram_programs/TEST_41_MIX_SUB_ADD_200_80_30.txt) | Mix SUB+ADD: 200 - 80 + 30 = 150 | `0:BD, 1:7E, 2:5F, 4:40, D:C8, E:50, F:1E` | `1001 0110` | `1001 0110` (`150`, `96`) |
| **TEST 42** | [TEST_42_MULTI_OUT_RETENTION.txt](file:///home/gladwin/Documents/pagaaral/logism%202/ALU_Implementation/tests/ram_programs/TEST_42_MULTI_OUT_RETENTION.txt) | Multi-OUT + retention (OUT=130, ACC=200) | `0:BD, 1:00, 2:5E, 4:5F, 5:40, D:32, E:50, F:46` | `1100 1000` | `1000 0010` (`130`, `82`) |
| **TEST 43** | [TEST_43_MIX6_HIGH_ADDR_A_to_F.txt](file:///home/gladwin/Documents/pagaaral/logism%202/ALU_Implementation/tests/ram_programs/TEST_43_MIX6_HIGH_ADDR_A_to_F.txt) | 6-op high addr A-F: 10+20+30+40+50-25=125 | `0:BA, 1:5B, 2:5C, 3:5D, 4:5E, 5:7F, 7:40, A:0A, B:14, C:1E, D:28, E:32, F:19` | `0111 1101` | `0111 1101` (`125`, `7D`) |
| **TEST 44** | [TEST_44_HLT_STOPS_BEFORE_NEXT.txt](file:///home/gladwin/Documents/pagaaral/logism%202/ALU_Implementation/tests/ram_programs/TEST_44_HLT_STOPS_BEFORE_NEXT.txt) | HLT at 0x2 stops before LDA 0xF | `0:BE, 1:00, 2:40, 3:BF, 5:40, E:28, F:64` | `0010 1000` | `0010 1000` (`40`, `28`) |
| **TEST 45** | [TEST_45_REPEATABILITY_8BIT.txt](file:///home/gladwin/Documents/pagaaral/logism%202/ALU_Implementation/tests/ram_programs/TEST_45_REPEATABILITY_8BIT.txt) | Repeatability: 0xB2 - 0x05 = 0xAD (173) | `0:BE, 1:7F, 3:40, E:B2, F:05` | `1010 1101` | `1010 1101` (`173`, `AD`) |
