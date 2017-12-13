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
