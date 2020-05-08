## Installing docker
Please follow the instructions [here](https://docs.docker.com/install/linux/docker-ce/debian/) for a debian computer.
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
```
docker run -it -d --name Octobot -p 5001:5001 -v $(pwd)/user:/bot/octobot/user -v $(pwd)/logs:/bot/octobot/logs -v $(pwd)/tentacles:/bot/octobot/tentacles drakkarsoftware/octobot:beta
```
For raspberry image
```
docker run -it -d --name OctobotPi -p 5001:5001 -v $(pwd)/user:/bot/octobot/user -v $(pwd)/logs:/bot/octobot/logs -v $(pwd)/tentacles:/bot/octobot/tentacles drakkarsoftware/octobot-pi:latest
```

### How to look at OctoBot logs ?
```
docker logs Octobot -f
```
For raspberry image
```
docker logs OctobotPi -f
```

### How to stop OctoBot ?
```
docker stop Octobot
```
For raspberry image
```
docker stop OctobotPi
```

### How to restart OctoBot ?
```
docker stop Octobot
docker rm Octobot
```
Then use the start command above

For raspberry image
```
docker stop OctobotPi
docker rm OctobotPi
```