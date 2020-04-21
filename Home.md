# Dual Processor Platform Wiki

Welcome to the Dual Processor Platform Wiki, your information source for building, configuring, using and extending the DPP wireless sensor network platform.

## Dual Processor Platform
<img src="uploads/51d80e2aa1a14afbb3364a9c2afe4840/dpp2_concept.png" width="50%" />


The Dual Processor Platform is (DPP) is a novel architecture template for networked embedded systems based on a strictly asynchronous processor interconnect that allows to minimize interference with a proven predictable behavior. Contrary to traditional platforms DPP tries to mitigate interference by isolating  different tasks and mapping them onto dedicated hardware resources. Typically, two different task sets

* (i) sensing/actuation/data processing
* (ii) communication  

are mapped onto two different physically separated processing elements (usually low-power microcontrollers), allowing each to be optimized according to their individual requirements. BOLT decouples application and communication processors with respect to time, power and clock domains. BOLT supports asynchronous message passing with predictable timing characteristics, and therefore making it possible for the system designer to construct highly-customized platforms that are easier to design, implement, debug, and maintain.

### General DPP Information
* [Docs](https://gitlab.ethz.ch/tec/public/dpp/tree/master/docs)
* [BOLT](BOLT)
* [Terminology](Terminology)

## Implementations
| Platform    | Type         | DPP version | Photo | Documentation                                | Private [^2]                                                                      | Comment                                                          |
|-------------|--------------|-------------|-------|----------------------------------------------|-----------------------------------------------------------------------------------|------------------------------------------------------------------|
| BOLT MSP430 | BOLT         | 2           | <img src="uploads/6f6dcee2eca14167a963b53df9df953b/msp430fr5969.jpg" width=80px /> | [Software](https://github.com/ETHZ-TEC/BOLT) | [Docs](https://gitlab.ethz.ch/tec/research/dpp/wiki/wikis/BOLT)                   | The asynchronous processor interconnect based on a MSP430FR5969. |
| DevBoard    | APP          | 2           | <img src="uploads/fcb0c7e24bf9eaedf3bf7516ab3b57e5/dpp2_devboard.jpg" width=200px /> | [Specifications](Application/DevBoard)       | [Docs](https://gitlab.ethz.ch/tec/research/dpp/wiki/wikis/Application/DevBoard)   | A low-power development board based on a MSP432.                 |
| BaseBoard   | APP          | 2           | <img src="uploads/94ade718e36bd831af4a39193645098a/baseboard_2_small.png" width=200px />      | [Specifications](Application/BaseBoard)      | [Docs](https://gitlab.ethz.ch/tec/research/dpp/wiki/wikis/Application/BaseBoard)  | A multi-sensor board based on the Toradex Colibri SOM family.    |
| Geophone    | APP          | 2           | <img src="uploads/0b25c3417eb092a23311a63c292e6623/geophone.jpg" width=240px />      | [Specifications](Application/Geophone)       | [Docs](https://gitlab.ethz.ch/tec/research/dpp/wiki/wikis/Application/Geophone)   | A low-power geophone board based on a MSP432.                    |
| CC430 [^1]  | APP+COM+BOLT | 1           | <img src="uploads/7b7b16e677bdb1afaece7ece9b1d95a5/dpp1.jpg" width=240px /> | [Specifications](DPP1)                       |                                                                                   | All DPP components on a single PCB.                              |
| CC430       | COM+BOLT     | 2           | <img src="uploads/c7a681777b95b288adfe591f8ceab825/dpp2_cc430.jpg" width=180px />    | [Specifications](Communication/DPP2CC430)    |                                                                                   | A low-power communication board based on a CC430F51x7.           |
| SX126x [^1] | COM+BOLT     | 2           | <img src="uploads/870ef7ee5c890830bc4797772bd26627/dpp2_lora.jpg" width=200px />     | [Specifications](Communication/DPP2LoRa)     | [Docs](https://gitlab.ethz.ch/tec/research/dpp/wiki/wikis/Communication/DPP2LoRa) | A low-power communication board based on a SX126x.               |
| nRF5 [^1]   | COM+BOLT     | 2           | <img src="uploads/67a92727990c3e2c8240a94bb63a3ec0/dpp2_nrf52.png" width=180px />      | [Specifications](Communication/DPP2nRF5)     |                                                                                   | A low-power communication board based on a nRF52840.             |

[^1]: Variants of all platforms (CC430, SX1262 and nRF5) are available on the [FlockLab Testbed](https://gitlab.ethz.ch/tec/public/flocklab/wikis/home). 
[^2]: Internal documents. Available upon [request](Contact).

### Software
* [Low-power Wireless Bus (LWB)](https://github.com/ETHZ-TEC/LWB): Can be used with the CC430 ComBoard on the [FlockLab Testbed](https://gitlab.ethz.ch/tec/public/flocklab/wikis/home). 

### Publications
* [Publications](Publications)
* [How to Cite DPP](Cite)

### About Us
* [Contact](Contact)

