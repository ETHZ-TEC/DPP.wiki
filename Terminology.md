# DPP Terminology



| *Expression*                   | *Meaning*                                                                                                        |
|--------------------------------|------------------------------------------------------------------------------------------------------------------|
| DPP / DPP1 / DPP rev1          | First Dual Processor Platform design / architecture (all components on one PCB)                                  |
| DPP2                           | Second Dual Processor Platform design / architecture (application and communication processor on different PCBs) |
| Application Board / AppBoard   | Application part of DPP2 (generic), acts as a motherboard for the communication module                           |
| Communication Board / ComBoard | Communication module of DPP2 (generic), consists of a radio transceiver, an MCU and BOLT                         |
| DevBoard                       | One example / instance of an application board used for development (features the MSP432 MCU)                    |
| CC430 ComBoard                 | One example / instance of a communication module (CC430 SoC)                                                     |
| SX1262 ComBoard / LoRa ComBoard | One example / instance of a communication module (SX1262 transceiver and STM32L433 MCU)                          |