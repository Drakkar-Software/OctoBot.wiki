## Installing docker
Please follow the instructions [here](https://docs.docker.com/install/linux/docker-ce/debian/) for a debian computer.


For a raspberry installation please follow [this guide](https://phoenixnap.com/kb/docker-on-raspberry-pi).
## Pulling Octobot image
### last release image
```
docker pull drakkarsoftware/octobot:beta
```
### latest image
```
docker pull drakkarsoftware/octobot:latest
```
For raspberry image
```
docker pull drakkarsoftware/octobot-pi:latest
```
## Running Octobot image
For linux 64/32 bits (and raspberry for OctoBot versions > 0.4.0)
```
docker run -it -d --name Octobot -p 5001:5001 -v $(pwd)/user:/bot/octobot/user -v $(pwd)/logs:/bot/octobot/logs -v $(pwd)/tentacles:/bot/octobot/tentacles drakkarsoftware/octobot:beta
```
For raspberry image
only for OctoBot versions < 0.4.0
```
docker run -it -d --name Octobot -p 5001:5001 -v $(pwd)/user:/bot/octobot/user -v $(pwd)/logs:/bot/octobot/logs -v $(pwd)/tentacles:/bot/octobot/tentacles drakkarsoftware/octobot-pi:latest
```

## Running with docker-compose
A simple way to run a docker image is to use docker-compose : 
- Install [docker-compose](https://docs.docker.com/compose/install/)
- Download the [docker-compose.yml file](https://github.com/Drakkar-Software/OctoBot/blob/0.4.0/docker-compose.yml)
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