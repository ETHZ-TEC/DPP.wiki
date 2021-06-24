# BOLT

BOLT is the interconnection between the APP and the COM processor of the DPP platform. 

<img src="uploads/9b05b70bbeaa3923dba20d0af84533bb/bolt_concept.png" width="70%" />

* Stateful processor interconnect (2 data message queues, one in each direction) which allows asynchronous message passing
* Interface
  * **Data** (SPI): MISO, MOSI, SCK
  * **Control** (3-phase handshake): REQ, ACK, MODE, IND

## Implementation
* Based on TI MSP430FR5969 microcontroller
* Non-volatile FRAM storage
* [BOLT Software](https://github.com/ETHZ-TEC/BOLT) (Github)
* By default, BOLT can handle messages of up to 128 bytes. The message size can be changed by flashing a different image ([precompiled binaries](https://github.com/ETHZ-TEC/BOLT/tree/master/binary)).