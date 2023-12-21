## Overview

The fetch stage (**FE**) fetches data from memory via the instruction bus and saves them into the Instruction-Fetch Buffer. The core uses [AMBA 3 AHB-Lite](https://developer.arm.com/documentation/ihi0033/a) protocol for bus transfers. Each transfer comprises the **address phase** and the **data phase**. This means the fetch stage is also separated into two phases: **FE0** (address phase) and **FE1** (data phase). The core sends out a request in the phase FE0, while in the phase FE1, the core awaits a response. According to the protocol, the core can initiate the address phase of transfer **B** if it waits for transfer **A**. The FE contains several prediction units to lower the penalty (5 pipeline bubbles) due to taking branches and jumps, whose prediction is saved into the Buffer of Predictions.

## Registers

## Instruction Fetch Buffer

## Predictor

The current implementation of the predictor in the Hardisc leverages a simple prediction scheme based on a history of predictions. It consists of two units. The [branch predictor](https://github.com/janomach/the-hardisc/blob/main/rtl/branch_predictor.sv) predicts the outcome of conditional branches. It includes a branch target buffer (**BTB**) to save information about executed branches and their targets and a branch history table with saturation counters to record the history of predictions. The [jump predictor](https://github.com/janomach/the-hardisc/blob/main/rtl/jump_predictor.sv) predicts the outcomes of unconditional jumps and contains a jump target buffer (**JTB**). 

The following figure shows a record of information about an executed branch saved in a single row of BTB. The branch is in the memory at address `0x900`, while the branch's target address is `0x900 + 0xFFFFFF00`. 

![BTB example](https://github.com/janomach/the-hardisc/blob/main/doc/btb.png)

The predictor compares the address currently in the address phase of the bus transfer with its records. If it overlays with the saved record and the BHT predicts the transfer of control, the next address is predicted by adding the offset to the transfer address. As shown in the figure, only a small part of the instruction address is saved in the row to lower the area and power consumption penalty. This means the predictor may predict a jump from an instruction, which does not perform the transfer of control. For this reason, the core contains mechanisms to correct these mispredictions further in the pipeline. 

## Return Address Stack

## Buffer of Predictions

