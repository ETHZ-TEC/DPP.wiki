# DPP DevBoard

<img src="uploads/fcb0c7e24bf9eaedf3bf7516ab3b57e5/dpp2_devboard.jpg" width="35%" />

The DevBoard acts as a motherboard for the ComBoard and is used for code development. It provides all necessary IOs for debugging and tracing.

## Hardware Components
* MSP432 Arm Cortex M4F (APP processor)
* Sensors
* Power supply circuit
* Debug headers
* Serial Interface (FTDI chip for forwarding serial between APP/COM and USB)

## Documentation
* [User guide](https://gitlab.ethz.ch/tec/public/dpp/dpp/blob/master/docs/dpp2_user_guide.pdf)
* [Schematics (PCB Design)](https://gitlab.ethz.ch/tec/public/dpp/dpp/blob/master/hardware/dpp2_devboard/DPP2_DevBoard.pdf)

## Software
* [deepsleep](https://gitlab.ethz.ch/tec/public/dpp/dpp/-/tree/master/software/app/msp432/deepsleep). 

## Compilation & IDE
* [Code Composer Studio](http://www.ti.com/tool/CCSTUDIO) 

## Programming of the MSP432
There are 2 options to flash an image:  
* via [Code Composer Studio](http://www.ti.com/tool/CCSTUDIO) 
* via [script](https://gitlab.ethz.ch/tec/public/dpp/dpp/-/blob/master/software/tools/program_msp432.py)  
  *Note that you need to install the [Python MSP430 tools](https://gitlab.ethz.ch/tec/research/dpp/software/misc/tools/tree/master/bsl/python-msp430-tools-custom).*