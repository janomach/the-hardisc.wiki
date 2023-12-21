The RTL description supports fault insertion into all flip-flops of the core to simulate bit-flips. Some wires were also selected to be prone to SEE, including all clocks and reset trees. The testbench supports the insertion of transient faults to the bus wires, while the provided memory peripherals can generate bit upsets in the RAMs. The faults are inserted randomly, and the probability is configurable by options. A fault insertion condition is evaluated for each bit every clock cycle. Individual resources are grouped, so we can select groups where the fault insertion is enabled. The following groups are defined:

0. Core registers (excluding GPR and Predictor)
1. General purpose registers
2. Predictor related registers
3. Selected wires in the core, clock trees, and reset trees
4. Memory
5. Bus wires

The groups can be combined. Individual groups refer to bits in the **SEE_GROUP** command line options. For example, to enable faults in the Memory and the Core registers, select **SEE_GROUP=17**. Faults in all groups are enabled with **SEE_GROUP=63**. The **SIMULATION** and **SEE_TESTING** pre-compile time [options](https://github.com/janomach/the-hardisc/wiki/Configuration) must be enabled for fault insertion.