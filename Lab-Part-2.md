# Using RIOT with the IoT-Hardware-Kit

## Raspberry Pi

* Connect Raspberry Pi and PC with network cable, use USB LAN adapter if needed
* Identify network interface and note its name, e.g. `enp0s...`
```
ip link show
```
* Setup IP address on that interface, replace `<IP address>`  and `<interface>`
```
ip addr add <IP address> dev <interface>
```
* Activate network interface
```
ip link set dev <interface> up
```



The application will run on most boards supported by RIOT, if available it
reads temperature values from a HDC1000 sensor. This sensor is available on
the PhyTec PhyWave (RIOT board name `pba-d-01-kw2x`), also see the
[RIOT-Wiki](https://github.com/RIOT-OS/RIOT/wiki/Board%3A-Phytec-phyWAVE-KW22).

Compile and flash the application on this board (or replace `BOARD=<name>`) as
  follows:
```
BOARD=pba-d-01-kw2x make -C clean all flash
```
