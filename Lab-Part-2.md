# Using RIOT with the IoT-Hardware-Kit

The following guide shows how to use RIOT on real IoT hardware, i.e.,
build application for specific board, flash and run it. It also shows how
to connect the Raspberry Pi with your PC, laptop or workstation.
_Note_: the IoT hardware kit provided for the VS Lab4 exercise has all
requirements installed, please use the Rasperry Pi.

## Building, flashing and running on an IoT node

The application will run on most boards supported by RIOT, if available it
reads temperature values from a HDC1000 sensor. This sensor is available on
the PhyTec PhyWave (RIOT board name `pba-d-01-kw2x`), also see the
[RIOT-Wiki](https://github.com/RIOT-OS/RIOT/wiki/Board%3A-Phytec-phyWAVE-KW22).

* Compile the application on this board (or replace `BOARD=<name>`) as follows:
```sh
BUILD_IN_DOCKER=1 BOARD=pba-d-01-kw2x make clean all
```
* flash application onto the board:
```sh
BUILD_IN_DOCKER=1 BOARD=pba-d-01-kw2x make flash
```
* to get access to any (debug) output printed by the RIOT application, start a
  terminal connection over USB, by executing:
```sh
BUILD_IN_DOCKER=1 BOARD=pba-d-01-kw2x make term
```

if the terminal connection fails:
* check requirements, i.e., `python` and the python package `pyserial` are installed
* explicitly set which terminal to use, look for `/dev/tty.usb<something>` or
    similar, then run `PORT=/dev/tty.usb<something> BOARD=pba-d-01-kw2x make term`.

<!--
## Connect PC with Raspberry Pi

First, connect Raspberry Pi and PC with network cable, use USB LAN adapter if
needed. Afterwards, proceed as follows:
* Identify network interface and note its name, e.g. `eth3` with:
```sh
ip link show
```
* Setup IP address on that interface, replace `<IP address>`  and `<interface>`.
  The IP address must have the same prefix as the Raspberry Pi (printed on case).
  The IP prefix is `fd16:abcd:ef<XY>:2::/64`, replace `<XY>` with the number of
  your IoT kit. Extend the prefix to a valid IPv6 address which must be different
  from the RaspberryPis address, e.g. `fd16:abcd:ef<XY>:2::2/64`:
```sh
sudo ip addr add <IP address> dev <interface>
```
* Activate network interface
```sh
sudo ip link set dev <interface> up
```

## Monitor and capture network traffic

Monitoring network traffic of the nodes running the application with the
algorithm can be useful during testing and debugging. If the application
runs on you local PC simply run `Wireshark` and capture traffic on the
TAP bridge (named `tapbr0` on Linux, and `bridge42` on macOS). If the
application runs on a remote host, e.g. the Raspberry Pi from the IoT
hardware kit provided for the VS lab, run the following command (replace
`<ip-of-raspi>` accordingly):
```sh
ssh vs@<ip-of-raspi> 'sudo dumpcap -P -i tapbr0 -w -' | wireshark -k -i -
```

This will start a capturing process (`dumpcap`) on the RasPi and redirect
traffic to a `Wireshark` instance running locally on your computer.

If you want to monitor wireless traffic when running the application on real
IoT hardware, you need to enable a monitoring device on the Raspberry Pi and
capture as follows (replace `<ip-of-raspi>` accordingly):
```sh
# login to RasPi
ssh vs@<ip-of-raspi>
# now on the RasPi
sudo systemctl stop lowpan
sudo systemctl start lowpan_monitor
exit
# now on local computer again
ssh vs@<ip-of-raspi> 'dumpcap -P -i monitor0 -w -' | wireshark -k -i -
```
_Note_ the changed interface name (`monitor0` now) in the last call. If you
see lots of _BAD FCS_ packets in Wireshark, goto Preferences->Protocols->IEEE802.15.4
and disable _Dissect only good FCS_.
-->