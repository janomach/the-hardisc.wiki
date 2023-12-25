## Basic concept

A fault in a system may lead to an unexpected output. A fault-tolerant system must provide the correct function during the presence of a fault. This can be achieved by executing the system function in three identical copies and voting about the correct result (2 out of 3), assuming only one copy is faulty. Such a system may be a processor with three identical cores executing the same instructions, leading to a more than `200%` increase in area and power consumption. The processor delivers the system function by transfers through the data bus interface. If an instruction execution is affected by a fault, the processor should avoid sending a bus transfer. Once the bus transfer has been sent, the processor should avoid sending it again. The Hardisc fulfills those two requirements by replicating the pipeline. The first requirement means that it's enough to detect faults before a data bus transfer. The second requirement means the system must tolerate faults after a bus transfer. This separates the pipeline into two sections. The first section (before a data bus request) is duplicated (pipeline **d0** and **d1**), whereas the second is triplicated (pipeline **t0**, **t1**, and **t2**). Upon detected discrepancy, the instruction is marked as corrupted, and possible transfer to the data bus is not initiated. 

![Pipeline protection](https://github.com/janomach/the-hardisc/blob/main/doc/pipe_prot.png)

The **EX** stage expands duplicated logic into triplicated. The pipeline **d0** is connected to **t0** and **t2**; **d1** is only connected to the **t1** pipeline. The load and store instructions do not need the Executor inside the **EX** stage, so it contains only two copies. The first receives inputs from the **d0** and saves results to the **t0** and **t2**, whereas the second Executor receives inputs from **d1** and is connected to the **t1**. The **MA** stage compares product registers of pipeline **t0** and **t1**, written from the **EX** stage, to detect discrepancies in the Executor. The instruction is marked as corrupted and directly restarted if different results are stored in these registers. [TMR](https://en.wikipedia.org/wiki/Triple_modular_redundancy) protects all **EXMA** and the **MAWB** registers. Each copy of a register in the TMR circuit is driven by one of the **tX** pipelines. The voter at the output of the TMR is also triplicated and drives one **tX** pipeline.

## Reset Point

## Register File

### Automatic Correction Mechanism

## Huge advantage
