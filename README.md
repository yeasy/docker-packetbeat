Docker-Packetbeat
===

> This image is retired. The files and commands below are for historical reference only.
> For current installation guidance, see the [Packetbeat migration notes](https://github.com/yeasy/docker-compose-files/tree/master/packetbeat_elk).

Docker images for the [packetbeat](https://www.elastic.co/guide/en/beats/packetbeat) tool.


# Historical tags and Dockerfiles

* [`1.0.1, latest` (latest/Dockerfile)](https://github.com/yeasy/docker-packetbeat/blob/master/Dockerfile)

For more information about this image and its history, please see the relevant manifest file in the [`yeasy/docker-packetbeat` GitHub repo](https://github.com/yeasy/docker-packetbeat).

# What is docker-packetbeat?
Docker image with packetbeat installed. The image is built based on [phusion/baseimage](https://github.com/phusion/baseimage-docker).


# Original usage
Historical image: [yeasy/packetbeat](https://hub.docker.com/r/yeasy/packetbeat).


## In Dockerfile
```sh
FROM yeasy/packetbeat:latest
```

## Local Run
```sh
$ docker run --net=host -it yeasy/packetbeat packetbeat -e -c /etc/packetbeat/packetbeat.conf
```

# Which image is based on?
The image is based on official `phusion/baseimage:latest`.

# What has been changed?
## install libpcap
Install required  libpcap 0.8.

## install packetbeat
Install packetbeat 1.0.1-x86_64 versin.

## add default conf file
Add the packetbeat.yml to /etc/packetbeat/.

## download geo data
Download [geodata](http://geolite.maxmind.com/download/geoip/database/GeoLiteCity.dat.gz) and put as `/usr/share/GeoIP/GeoLiteCity.dat`.
