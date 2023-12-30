The following protection vulnerabilities were found and are yet to be addressed. If you find any other vulnerability, please open a thread on the [Discussions](https://github.com/janomach/the-hardisc/discussions) page.

* **General purpose register write port** - fault in the address selecting the destination register can result in writing a different register
* **General purpose register write port** - fault in the write-enable signal can result in unexpected write or missing write
* **General purpose register read ports** - fault in the address selecting the source register can result in reading different register