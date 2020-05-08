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
### Running detached (in background)
Add `-d` after `docker run`.
### With a pretty name
Add `--name MyUltimateOctobot` after `docker run`.

It will be easier to find your bot when you using `docker ps`.
### With attachment available
Add `-it` after `docker run`.

And then you can use `docker attach CONTAINER_ID` to see OctoBot's logs.

### Share web interface on local network (by GBY)
Add `--network host` after `docker run`.

## Running Octobot with all options
```
docker run -it -d --name MyUltimateOctobot --network host -v $(pwd)/user:/bot/octobot/user -v $(pwd)/logs:/bot/octobot/logs -v $(pwd)/tentacles:/bot/octobot/tentacles drakkarsoftware/octobot:beta
```