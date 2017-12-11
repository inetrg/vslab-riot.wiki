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