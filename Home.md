# Dual Processor Platform Wiki

Welcome to the Dual Processor Platform Wiki, your information source for building, configuring, using and extending this wireless sensor network platform.

The Dual Processor Platform is (DPP) is a novel architecture template for networked embedded systems based on a strictly asynchronous processor interconnect that allows to minimize interference with a proven predictable behavior. Contrary to traditional platforms DPP tries to mitigate interference by isolating  different tasks and mapping them onto dedicated hardware resources. Typically, two different task sets -- (i) sensing/actuation/data processing and (ii) communication - are mapped onto two different physically separated processing elements (usually low-power microcontrollers), allowing each to be optimized according to their individual requirements. BOLT decouples application and communication processors with respect to time, power and clock domains. BOLT supports asynchronous message passing with predictable timing characteristics, and therefore making it possible for the system designer to construct highly-customized platforms that are easier to design, implement, debug, and maintain.

Felix Sutton, Marco Zimmerling, Reto Da Forno, Roman Lim, Tonio Gsell, Georgia Giannopoulou, Federico Ferrari, Jan Beutel, and Lothar Thiele: [Bolt: A Stateful Processor Interconnect](https://www.tik.ee.ethz.ch/file/5acae22d79f04e0e9eb1022d089029d0/SZDLGGFBT2015a.pdf). In Proceedings of the 13th ACM Conference on Embedded Networked Sensor Systems (SenSys '15), ACM, New York, NY, USA, 267-280, 2015, https://doi.org/10.1145/2809695.2809706.

Jan Beutel, Roman Trüb, Reto Da Forno, Markus Wegmann, Tonio Gsell, Romain Jacob, Michael Keller, Felix Sutton, Lothar Thiele: The Dual Processor Platform Architecture. Proc. Int'l Conf. Information Processing in Sensor Networks (IPSN 2019).


## General DPP Information
- The BOLT Software https://github.com/ETHZ-TEC/BOLT
- DPP rev1 hardware
- DPP2
  - DevBoard
  - CC430
  - SX1262
https://github.com/ETHZ-TEC/LWB-Baseline
https://github.com/ETHZ-TEC/LWB
- [Terminology](/tec/research/dpp/wiki/wikis/Terminology)
- [SX126x LoRa ComBoard Pin Mapping & Pin Configuration](/tec/research/dpp/wiki/wikis/DPP2LoRaGPIO)

## How To's
- [Get started with the SX126x LoRa ComBoard](/tec/research/dpp/wiki/wikis/DPP2LoRa)
- [Compile code for and program the CC430](/tec/research/dpp/wiki/wikis/CC430program)
- [Get the serial (UART) output](/tec/research/dpp/wiki/wikis/SerialOutput)
- [Run a test on FlockLab](/tec/research/dpp/wiki/wikis/Flocklab)

## DPP message definitions
- [Message structure](/tec/research/dpp/wiki/wikis/messages/DPPMessage)
- [Types](/tec/research/dpp/wiki/wikis/messages/DPPMessageType)
- [Component ID](/tec/research/dpp/wiki/wikis/messages/DPPComponentID)
- [Commands](/tec/research/dpp/wiki/wikis/messages/DPPMessageCommand)
- [Events](/tec/research/dpp/wiki/wikis/messages/DPPMessageEvent)
- [Node info](/tec/research/dpp/wiki/wikis/messages/DPPNodeInfo)
- [Node health](/tec/research/dpp/wiki/wikis/messages/DPPNodeHealth)
- [Special/reserved values](/tec/research/dpp/wiki/wikis/messages/DPPSpecialValues)

## Misc
- [SX126x LoRa ComBoard specs](/tec/research/dpp/wiki/wikis/LoRaComBoard)
- [Photos of the DPP hardware](/tec/research/dpp/wiki/wikis/dpp-photos)
- [Inventory](https://gitlab.ethz.ch/tec/research/dpp/docs/management/blob/master/dpp_inventory.ods)