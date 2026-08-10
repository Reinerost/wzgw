# WZGW

**WZGW** is a lightweight bidirectional gateway between a classic CAN bus using Linux SocketCAN and an MQTT broker.

The software was developed for **OpenWrt** and runs as a background daemon. Its primary use case is home and building automation where a small, reliable gateway is required for continuous 24/7 operation.

## Features

* Bidirectional CAN ↔ MQTT communication
* Linux SocketCAN interface
* MQTT communication using libmosquitto
* Configuration through OpenWrt UCI
* Syslog logging
* Automatic MQTT reconnection
* CAN bus monitoring
* Automatic CAN interface recovery
* Configuration reload using `SIGHUP`
* Configurable hexadecimal or decimal CAN identifiers
* Configurable hexadecimal or decimal payload representation
* Low CPU and memory requirements
* No CAN FD
* Standard 11-bit CAN identifiers

## Hardware

WZGW was developed and tested with:

* Orange Pi PC / Allwinner H3
* Orange Pi Zero / Allwinner H3
* MCP2515 CAN controller
* TJA1050 CAN transceiver
* Classic CAN bus

The MCP2515 is connected through SPI and is exposed by the Linux kernel as a SocketCAN interface, normally `can0`.

## Software Requirements

The target system uses OpenWrt and requires, among others:

* SocketCAN
* libmosquitto
* libuci
* `kmod-can`
* `kmod-can-raw`
* `kmod-can-mcp251x`

`can-utils` is recommended for testing and diagnostics.

## System Overview

```text
                 +----------------------+
                 |     MQTT Broker      |
                 +----------+-----------+
                            ^
                            |
                       MQTT / TCP
                            |
                    +----------------+
                    |      WZGW      |
                    |  CAN <-> MQTT  |
                    +----------------+
                            |
                        SocketCAN
                            |
                    +----------------+
                    |      can0      |
                    +----------------+
                            |
                         MCP2515
                            |
                         CAN Bus
```


## License

WZGW is distributed as open-source software.

See the `LICENSE` file for the applicable license terms.

## Author

Reiner Ost
