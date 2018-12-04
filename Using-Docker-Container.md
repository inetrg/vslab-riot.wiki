## Use Docker container

* change to vslab-riot directory
```sh
cd </path/to/vslab-riot>
```

* run container
```sh
sudo docker run -it -u $(id -u) --rm --cap-add NET_ADMIN --privileged -v $(pwd):/data/riotbuild smlng/riotbuild-vslab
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

## Hints

* In case of any problems, please ensure that only **one** instance of the `riotbuild-vslab` docker containers is running. Check which containers are running with:
```sh
sudo docker ps
```

* if any `riotbuild-vslab` container is listed stop and delete it by using its ID (hash):
```sh
sudo docker stop <ID hash>
sudo docker rm <ID hash>
```

* afterwards re-execute the `docker run ...` command as shown above.