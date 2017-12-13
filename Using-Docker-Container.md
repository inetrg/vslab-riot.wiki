* build RIOT docker container
```sh
sudo docker build -t vslab-riot .
```

* access container
```sh
sudo docker run -it -u $(id -u) --cap-add NET_ADMIN --privileged -v $(pwd):/data/riotbuild vslab-riot
```