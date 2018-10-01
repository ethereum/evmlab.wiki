# Running it

The easiest way to get it working is to use a docker image. 

```
docker build . -t evmlab && docker run -it evmlab
```

The docker image should also be available at hub.docker.com, as an automated build:

```
docker pull holiman/evmlab && docker run -it holiman/evmlab
```