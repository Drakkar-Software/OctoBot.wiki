# With Docker
## Installing docker
Please follow the instructions [here](https://docs.docker.com/install/linux/docker-ce/debian/) for a debian computer.
## Pulling Octobot image
### latest release image
`docker pull herklos/octobot:beta`
### latest image
`docker pull herklos/octobot:latest`
## Running Octobot image
`docker run -v $(pwd)/config.json:/bot/Octobot/config.json -v $(pwd)/tentacles:/bot/Octobot/tentacles herklos/octobot`