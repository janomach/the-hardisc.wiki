## Overview

The instruction decode (**ID**) stage aligns data from the **IFB** into RISC-V instructions. The instructions are further decoded and broken into several information chunks for easier processing within the pipeline.

## Registers

| Name         | Bit count | Description |
| :----------  | :-------: | :--------- |
| idop_payload |  21       | Instruction payload information |
| idop_rd      |   5       | Destination register address  |
| idop_rs1     |   5       | Register source 1 address  |
| idop_rs2     |   5       | Register source 2 address  |
| idop_f       |   4       | Instruction function information  |
| idop_sctrl   |   4       | Source control indicator  |
| idop_ictrl   |   7       | Instruction control indicator  |
| idop_imiscon |   3       | Instruction misconduct indicator  |

## [Aligner](https://github.com/janomach/the-hardisc/blob/main/rtl/aligner.sv)

The core can execute the 32-bit (**RVI**) and 16-bit (**RVC**) instructions. They are saved in the memory back-to-back, while the core can fetch data only from 4-byte aligned addresses. For example, if a 32-bit instruction at address `0x2` follows a 16-bit instruction at address `0x0`, two bus transfers are required (from address `0x0` and `0x4`) to compose the RVI instruction. The fetched data are saved in the IFB and then flow through the Aligner, which extracts only one instruction for the Decoder. If the data contains parts of two instructions (e.g., **RVC** and part of **RVI**), the Aligner can save the remaining part into the internal registers.

## [Decoder](https://github.com/janomach/the-hardisc/blob/main/rtl/decoder.sv)

