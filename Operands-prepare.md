## Overview

The operands prepare (**OP**) stage prepares source operands for units in the downstream pipeline stages. It reads the [register file](https://github.com/janomach/the-hardisc/blob/main/rtl/rf_controller.sv) and checks data hazards between instruction in the **OP** and instruction in the downstream pipeline stages. A pipeline bubble is inserted if forwarding cannot solve the data hazard. This stage also computes the data bus transfer address to be directly connected to the bus in the next stage.

## Registers

| Name         | Bit count | Description |
| :----------  | :-------: | :--------- |
| opex_payload |  21       | Instruction payload information |
| opex_op1     |  32       | Operand 1 |
| opex_op2     |  32       | Operand 2  |
| opex_rd      |   5       | Destination register address  |
| opex_f       |   4       | Instruction function information  |
| opex_ictrl   |   7       | Instruction control indicator  |
| opex_fwd     |   4       | Forwarding information  |
| opex_imiscon |   3       | Instruction misconduct indicator  |

## [Preparer](https://github.com/janomach/the-hardisc/blob/main/rtl/preparer.sv)

The preparer checks the _sctrl_ and _ictrl_ data to select the right operands for the next stages. If the instruction is a load or store instruction, it computes the transfer address by adding the immediate value from the _payload_ to the value read from the register file. It checks the data hazard between the instruction in the **OP** and the instructions in the downstream pipeline stages. If a data hazard is solvable by forwarding in this stage, the data forwarded from the downstream stages is used instead of data read from the register file. If the hazard exists and the forwarding can be done in the **EX** stage, but the data still needs to be generated, the forwarding information is prepared. A pipeline bubble is inserted if forwarding cannot solve the data hazard. All data hazards not solvable by forwarding are listed here:

1. **LSU address hazard** - Data bus transfer address for load and store instructions is computed in the **OP** stage. This hazard is present if an instruction generating the base value for the address is currently in the **EX** stage or the instruction is in the **MA** stage where its result is generated. Most instructions generate results in the **EX** stage. The hazard is not generated if the immediate value is zero.
2. **LSU data hazard** - Present if a load instruction in the **EX** stage and the value that will be loaded is needed by instruction in the **OP** stage.
3. **CSR data hazard** - Present if a CSR instruction in the **EX** stage and its result is needed by instruction in the **OP** stage.
4. **Link data hazard** - Present if a JAL/JALR instruction is in the **EX** stage and its link value is needed by instruction in the **OP** stage.

