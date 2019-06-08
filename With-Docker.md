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
## Running Octobot image
```
touch config.json && docker run -v $(pwd)/config.json:/bot/octobot/config.json -v $(pwd)/logs:/bot/octobot/logs -v $(pwd)/tentacles:/bot/octobot/tentacles drakkarsoftware/octobot:beta
```
### Running detached (in background)
Add `-d` after `docker run`.
### With a pretty name
Add `--name MyUltimateOctobot` after `docker run`.

It will be easier to find your bot when you using `docker ps`.
### With attachment available
Add `-it` after `docker run`.

And then you can use `docker attach CONTAINER_ID` to see OctoBot's logs.

### Share web interface on local network
Add `--network host` after `docker run`.

### With bridged network
...

## Running Octobot with all options
```
touch config.json && docker run -it -d --name MyUltimateOctobot -v $(pwd)/config.json:/bot/octobot/config.json -v $(pwd)/logs:/bot/octobot/logs -v $(pwd)/tentacles:/bot/octobot/tentacles drakkarsoftware/octobot:beta
```