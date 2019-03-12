# Installation
## OctoBot Launcher

![launcher](https://github.com/Drakkar-Software/OctoBot/blob/assets/wiki_resources/launcher.jpg)

- Open the OctoBot launcher [release page](https://github.com/Drakkar-Software/OctoBot-Launcher/releases)
- Download launcher_app_windows.exe for Windows or launcher_app_linux for Linux
- Start the launcher
- If the web browser doesn't open, go to the link printed in the terminal, for example here it is **http://127.0.0.1:5010**:
```
INFO:root:Interface successfully initialized and accessible at: http://127.0.0.1:5010
```
- Click on "Update OctoBot"


Congratulation, your OctoBot is now directly available from the launcher web interface or from the OctoBot executable downloaded in the launcher folder !


You can also use the launcher to install or update OctoBot using the command line only, without starting the launcher user interface:
```bash
linux:    ./launcher_app_linux --update --no_web
windows:  launcher_app_windows.exe --update --no_web
```

## Troubleshoot
### Linux
- If you can't start the launcher, please type `chmod +x launcher_linux`
