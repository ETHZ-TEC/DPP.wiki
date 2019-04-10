# Dual Processor Platform Wiki

Welcome to the Dual Processor Platform Wiki, your information source for building, configuring, using and extending the DPP wireless sensor network platform.

## Dual Processor Platform
<img src="uploads/51d80e2aa1a14afbb3364a9c2afe4840/dpp2_concept.png" width="50%" />


The Dual Processor Platform is (DPP) is a novel architecture template for networked embedded systems based on a strictly asynchronous processor interconnect that allows to minimize interference with a proven predictable behavior. Contrary to traditional platforms DPP tries to mitigate interference by isolating  different tasks and mapping them onto dedicated hardware resources. Typically, two different task sets

* (i) sensing/actuation/data processing
* (ii) communication  

are mapped onto two different physically separated processing elements (usually low-power microcontrollers), allowing each to be optimized according to their individual requirements. BOLT decouples application and communication processors with respect to time, power and clock domains. BOLT supports asynchronous message passing with predictable timing characteristics, and therefore making it possible for the system designer to construct highly-customized platforms that are easier to design, implement, debug, and maintain.

### General DPP Information
* [BOLT](./BOLT)
* [Terminology](./Terminology)
* [Docs](https://gitlab.ethz.ch/tec/public/dpp/tree/master/docs)

### Implementations
* [DevBoard](./DevBoard) (APP)
* [CC430 ComBoard](./DPP2CC430) (COM)
* [SX1262 ComBoard](./DPP2Lora) (COM)
* [BOLT Software](https://github.com/ETHZ-TEC/BOLT) (Github)

### Publications
* [Publications](Publications)
* [How to Cite DPP](./Cite)

