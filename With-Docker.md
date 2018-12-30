# With Docker
## Installing docker
Please follow the instructions [here](https://docs.docker.com/install/linux/docker-ce/debian/) for a debian computer.
## Pulling Octobot image
### last release image
`docker pull drakkarsoftware/octobot:beta`
### latest image
`docker pull drakkarsoftware/octobot:latest`
## Running Octobot image
`touch config.json && docker run -v $(pwd)/config.json:/bot/octobot/config.json -v $(pwd)/logs:/bot/octobot/logs -v $(pwd)/tentacles:/bot/octobot/tentacles drakkarsoftware/octobot`
### Running detached
Add `-d` after `docker run`.