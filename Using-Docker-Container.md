## Build and use Docker container

* build RIOT Docker container
```sh
sudo docker build -t vslab-riot .
```

* access container
```sh
sudo docker run -it -u $(id -u) --cap-add NET_ADMIN --privileged -v $(pwd):/data/riotbuild vslab-riot
```

* inside container, create 5 TAP devices:
```sh
USER=$(id -un) ./RIOT/dist/tools/tapsetup/tapsetup -c 5
```

* use `screen` inside container to have multiple shell session with one RIOT instance each, by running
```sh
screen -s bash
PORT=tap0 make -C src/ all term
```
* press `ctrl`+`a`+`c` to create a new screen session, and again:
```sh
PORT=tap1 make -C src/ all term
```
* create more screen sessions as needed, switch between screens with `ctrl`+`a`+ <num of screen>, e.g. `0` - `4`.
