# Using RIOT with the IoT-Hardware-Kit

## Connect PC with Raspberry Pi

* Connect Raspberry Pi and PC with network cable, use USB LAN adapter if needed
* Identify network interface and note its name, e.g. `enp0s...` with:
```sh
ip link show
```
* Setup IP address on that interface, replace `<IP address>`  and `<interface>`.
  The IP address must have the same prefix as the Raspberry Pi (printed on case).
  The IP prefix is `fd16:abcd:ef<XY>:2::/64`, replace `<XY>` with the number of
  your IoT kit.
```sh
ip addr add <IP address> dev <interface>
```
* Activate network interface
```sh
ip link set dev <interface> up
```

## Building, flashing and running on an IoT node

The application will run on most boards supported by RIOT, if available it
reads temperature values from a HDC1000 sensor. This sensor is available on
the PhyTec PhyWave (RIOT board name `pba-d-01-kw2x`), also see the
[RIOT-Wiki](https://github.com/RIOT-OS/RIOT/wiki/Board%3A-Phytec-phyWAVE-KW22).

* Compile the application on this board (or replace `BOARD=<name>`) as follows:
```sh
BOARD=pba-d-01-kw2x make clean all
```
* flash application onto the board:
```sh
BOARD=pba-d-01-kw2x make flash
```
* to get access to any (debug) output printed by the RIOT application, start a
  terminal connection over USB, by executing:
```sh
BOARD=pba-d-01-kw2x make term
```

if the terminal connection fails:
* check requirements, i.e., `python` and the python package `pyserial` are installed
* explicitly set which terminal to use, look for `/dev/tty.usb<something>` or
    similar, then run `PORT=/dev/tty.usb<something> BOARD=pba-d-01-kw2x make term`.
