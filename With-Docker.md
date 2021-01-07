## ***This page is not maintained anymore, please have a look at [octobot docs](https://docs.octobot.online/pages/With-Docker.html)***

## Installing docker

Please follow the instructions [here](https://docs.docker.com/install/linux/docker-ce/debian/) for a debian computer.


For a raspberry installation please follow [this guide](https://phoenixnap.com/kb/docker-on-raspberry-pi).

## Running last release Octobot image
For linux x64/x86 and raspberry linux arm64/arm32
```
docker run -itd --name Octobot -p 80:5001 drakkarsoftware/octobot:stable
```

## Running lastest (may be unstable) Octobot image
For linux x64/x86 and raspberry linux arm64/arm32
```
docker run -itd --name Octobot -p 80:5001 drakkarsoftware/octobot:latest
```

## Running with docker-compose
A simple way to run a docker image is to use docker-compose : 
- Install [docker-compose](https://docs.docker.com/compose/install/)
- Download the [docker-compose.yml file](https://github.com/Drakkar-Software/OctoBot/blob/master/docker-compose.yml)
- Start OctoBot with docker-compose : 
```
docker-compose up -d
```

### How to look at OctoBot logs ?
```
docker logs Octobot -f
```

### How to stop OctoBot ?
```
docker stop Octobot
```

### How to restart OctoBot ?
```
docker restart Octobot
```

### How to update OctoBot ?
```
docker stop Octobot
docker rm Octobot
```
- Then use the [pull](https://github.com/Drakkar-Software/OctoBot/wiki/With-Docker#pulling-octobot-image) command above
- Then use the [run](https://github.com/Drakkar-Software/OctoBot/wiki/With-Docker#running-octobot-image) command above

## Pulling Octobot image
### last release image
```
docker pull drakkarsoftware/octobot:stable
```
### latest image
```
docker pull drakkarsoftware/octobot:latest
```