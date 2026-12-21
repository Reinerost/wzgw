# WZGW

**WZGW** is a lightweight bidirectional gateway between a classic CAN bus using Linux SocketCAN and an MQTT broker.

The software was developed for **OpenWrt** and runs as a background daemon. Its primary use case is home and building automation where a small, reliable gateway is required for continuous 24/7 operation.

## Features

* Bidirectional CAN ↔ MQTT communication
* Linux SocketCAN interface
* MQTT communication using libmosquitto
* Configuration through OpenWrt UCI
* Syslog logging
* Automatic MQTT reconnection with retry scheduling based on a monotonic clock
* CAN bus monitoring
* Automatic CAN interface recovery with repeated recovery attempts
* Runtime configuration reload using `SIGHUP` without restarting the daemon
* Selective reinitialization of CAN and MQTT when their configuration changes
* Runtime log level adjustment without interrupting CAN or MQTT communication
* Rollback to the previous active configuration if reinitialization fails
* Automatic configuration reload through OpenWrt procd triggers
* Configurable hexadecimal or decimal CAN identifiers
* Configurable hexadecimal or decimal payload representation
* Low CPU and memory requirements
* No CAN FD
* Standard 11-bit CAN identifiers
* Optional LuCI configuration interface (`luci-app-wzgw`)

## Hardware

WZGW was developed and tested with:

* Orange Pi PC / Allwinner H3
* Orange Pi Zero / Allwinner H3
* MCP2515 CAN controller
* TJA1050 CAN transceiver
* Classic CAN bus

The MCP2515 is connected through SPI and is exposed by the Linux kernel as a SocketCAN interface, normally `can0`.

### CAN Hardware Setup

Before using WZGW, a working SocketCAN interface must be
available on the target system.

Depending on the hardware, this may require installation
of the appropriate kernel modules and modification of
the device tree (DTS/DTB).

Instructions for setting up CAN hardware under OpenWrt
can be found in the following OpenWrt article:

[CAN Bus Setup under OpenWrt](https://openwrt.org/docs/techref/hardware/can)

Once the CAN interface is available, WZGW automatically
handles its initialization, bitrate configuration,
bus monitoring and error recovery.

## Software Requirements

The target system uses OpenWrt and requires, among others:

* SocketCAN
* `libmosquitto-ssl` (OpenWrt package)
* `libuci`
* `kmod-can`
* `kmod-can-raw`
* `kmod-can-mcp251x`

`can-utils` is recommended for testing and diagnostics.

CAN interface configuration uses the Linux rtnetlink API directly and does not require the external libnl library.

## Prebuilt Packages

Prebuilt IPK packages and their SHA256 checksums are available in the [packages](packages/) directory.

Version 1.0.2-r1 was successfully built using the official OpenWrt 24.10.8 SDK for `sunxi/cortexa7` (`arm_cortex-a7_neon-vfpv4`) and tested on an Orange Pi Zero running OpenWrt 24.10.8.

Download the IPK and its corresponding checksum file, then verify the package on the development computer:

```sh
sha256sum -c wzgw_1.0.2-r1_arm_cortex-a7_neon-vfpv4.ipk.sha256
```

Copy the IPK to the target system and install it:

```sh
opkg update
opkg install /tmp/wzgw_1.0.2-r1_arm_cortex-a7_neon-vfpv4.ipk
```

Use package repositories matching the installed OpenWrt release, particularly for kernel module dependencies. The CAN controller must also be enabled in the target device tree.

## Building from Source

Download and extract the official OpenWrt SDK matching the target release and architecture. For the Orange Pi Zero running OpenWrt 24.10.8, use the [sunxi/cortexa7 SDK](https://downloads.openwrt.org/releases/24.10.8/targets/sunxi/cortexa7/).

From the SDK root directory:

```sh
git clone https://github.com/Reinerost/wzgw.git package/wzgw
./scripts/feeds update -a
./scripts/feeds install -a
make menuconfig
```

Under **Global build settings**, disable the automatic selection of all packages if desired. Select `wzgw` as a module (`M`) under **Utilities**, save the configuration and build the package:

```sh
make package/wzgw/compile V=s
find bin/ -name 'wzgw*.ipk'
```

The package Makefile uses the source files and configuration files from the repository's `openwrt/` directory. No machine-specific source path is required.

## Configuration Reload

WZGW reads its configuration from `/etc/config/wzgw`.

After changing and committing the UCI configuration, the running daemon can reload its configuration without a process restart:

```sh
/etc/init.d/wzgw reload
```

Alternatively, the daemon can be instructed to reload its configuration by sending a `SIGHUP` signal.

Only affected components are reinitialized:

* Changes to the log level are applied immediately.
* Changes to CAN settings reinitialize the CAN interface.
* Changes to MQTT settings reinitialize the MQTT client.
* Unchanged components remain active.

If reinitialization fails, WZGW attempts to restore the previous active configuration. Asynchronous MQTT connection failures are handled by the automatic reconnection mechanism.

Note that rollback does not modify the stored UCI configuration. Invalid settings must be corrected manually.

The OpenWrt init script registers a procd configuration reload trigger, allowing automatic reloads through `reload_config` and LuCI configuration change events.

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


## Version History

### 1.0.2

* Implement selective runtime configuration reload.
* Apply log level changes without interrupting communication.
* Reinitialize CAN and MQTT independently when required.
* Add rollback handling for failed configuration changes.
* Validate the CAN interface hardware type before changing interface settings.
* Improve MQTT initialization error handling and cleanup.
* Correct SIGHUP delivery through the OpenWrt init script.
* Add a procd configuration reload trigger.
* Validate runtime operation on OpenWrt 24.10.8.

### 1.0.1

* Prevent overlapping asynchronous MQTT reconnection attempts.
* Improve MQTT error handling and reconnect scheduling.
* Eliminate duplicate MQTT error messages.
* Continue automatic CAN recovery attempts after repeated failures.
* Harden rtnetlink handling with socket timeouts and response length validation.
* Remove unnecessary libnl dependencies.
* Make the OpenWrt package build independent of local source paths.
* Add a prebuilt IPK for OpenWrt 24.10.8 (sunxi/cortexa7).

## License

WZGW is distributed as open-source software.

See the `LICENSE` file for the applicable license terms.

## Author

Reiner Ost
