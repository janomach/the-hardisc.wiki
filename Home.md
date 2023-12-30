## Application

Processors used in harsh environments, where phenomenons like random [bit-flips](https://en.wikipedia.org/wiki/Single-event_upset) and transient voltage spikes caused by [soft errors](https://en.wikipedia.org/wiki/Soft_error) are concern, require special protection approaches. [Lockstep](https://en.wikipedia.org/wiki/Lockstep_(computing)) architectures or physical [radiation-hardening](https://en.wikipedia.org/wiki/Radiation_hardening) techniques have protected most processors in such environments. The lockstep protection is straightforward but far from ideal. Connecting two cores to the lockstep requires an external reliable component to detect discrepancies between the cores. Such a system, with area and power overhead `>100%`, provides only **fault detection** since selecting a faulty core is impossible. An alternative is a connection of three cores with an external reliable voting component that selects the correct output. Such a system also provides **fault tolerance**, but the area and power overhead is `>200%`. 

The Hardisc takes a different approach. It integrates the protection into the pipeline, providing **fault tolerance with overhead similar to dual-core lockstep**. The protection is based on replicating pipeline stages, excluding protecting or replicating the large but not functionality-critical units (e.g., [branch predictor](https://en.wikipedia.org/wiki/Branch_predictor)). An [AMBA 3 AHB-Lite](https://developer.arm.com/documentation/ihi0033/a) interface of the core is protected against transient faults in the bus. The control signals, driven by the core, are protected by parity bits, whereas the spatial triple redundancy protects response signals from subordinates. The data signals are protected with an [error detection/correction](https://en.wikipedia.org/wiki/Error_detection_and_correction) code. The protection is separable from the rest of the pipeline, so it is possible to enable/disable these [features](https://github.com/janomach/the-hardisc/wiki/Configuration) before simulation/synthesis.

## Architecture

The Hardisc has a single-issue in-order [pipeline](https://github.com/janomach/the-hardisc/wiki/Pipeline-overview) that processes [unprivileged](https://github.com/riscv/riscv-isa-manual/releases/tag/Ratified-IMAFDQC) 32-bit RISC-V instructions. Apart from the base 32-bit integer instruction set (**I**), it also implements standard extensions of compressed instructions (**C**) and multiply and divide (**M**) instructions. The [privileged behavior](https://github.com/riscv/riscv-isa-manual/releases/tag/Priv-v1.12) of the RISC-V core is controlled via **Zicsr** instructions. Only the Machine mode is supported currently.

## Repository

The repository comes with Makefile, containing commands to set up, compile, and simulate a project in the free edition of ModelSim. It contains an example testbench, memory, and interconnect IPs for simulation. The RTL description is designed to support the [emulation](https://github.com/janomach/the-hardisc/wiki/Fault-insertion) of random faults in the simulation. 

## Keep in mind

* The Hardisc is still in development.
* The architecture of the unprotected pipeline has been developed to integrate protection, which means some design approaches were selected with this bias.
* The RTL code style is intentionally chosen to allow fault insertion (e.g., flip-flops in the *seu_regs* module).
* Power consumption optimizations are yet to be integrated.



