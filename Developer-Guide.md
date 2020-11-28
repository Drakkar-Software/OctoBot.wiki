# Developer
Warning: this is only for OctoBot version >= 0.4.0

**Page in construction**
## General

## Octobot developer
### Developer tips
We gathered some useful tips on the [developer tips](https://github.com/Drakkar-Software/OctoBot/wiki/Developers-tips) page.
### Environment setup
We recommand using [PyCharm](https://www.jetbrains.com/pycharm/) to navigate through the OctoBot projects. This IDE will allow you to open and navigate through the multiple OctoBot repositories and make your OctoBot run setup use the code directly from the clonned repos using the project dependencies.

#### OctoBot repositories

OctoBot code is split in multiple repositories:
* https://github.com/Drakkar-Software/OctoBot (0.4.0 branch) for the main program initialization, backtesting and strategy optimizer setup as well as community data management.
* https://github.com/Drakkar-Software/OctoBot-Tentacles (0.4.0 branch) for tentacles: evaluators, strategies, trading modes, interfaces, notifiers, external data feeds (twitter, telegram etc), backtesting data formats management and exchange specific behaviors.
* https://github.com/Drakkar-Software/OctoBot-Trading for everything trading and exchange related: exchange connections, exchange data fetch and update, orders, trades and portfolios management. 
* https://github.com/Drakkar-Software/OctoBot-Services for everything related to interfaces: graphic (web) and text(telegram), notifications push and social analysis data management: update engine to handle new data from an external feed (ex: twitter) when it gets available.
* https://github.com/Drakkar-Software/OctoBot-Backtesting for the backtesting engine and scheduling as well as historical data collection unified storage management.
* https://github.com/Drakkar-Software/OctoBot-Tentacles-Manager (0.4.0 branch) for tentacles installation, updates and interactions: get a tentacle documentation, configuration or it's dependencies.
* https://github.com/Drakkar-Software/OctoBot-Commons for common tools and constants used across each above repository.

OctoBot also uses https://github.com/Drakkar-Software/Async-Channel as a base framework for every data transfer within the bot. This allows a highly optimized and scalable architecture that adapts to any system while using a very low amount of CPU and RAM.

#### Setting up the recommended OctoBot development environment
Requirements:
- IDE: [PyCharm](https://www.jetbrains.com/pycharm/)
- SCM: [Git](https://git-scm.com/downloads) We also use [GitKraken](https://www.gitkraken.com/git-client) to easily manage OctoBot's multiple repos, this is just a quality of life improvement and is not necessary.
- Language: [Python3.8](https://www.python.org/downloads/)
1. Clone each [OctoBot repository](https://github.com/Drakkar-Software/OctoBot/wiki/Developer-Guide#octobot-modules) using the 0.4.0 branch when specified.
2. Open Pycharm and open the OctoBot repository.
3. Open every other [OctoBot repository](https://github.com/Drakkar-Software/OctoBot/wiki/Developer-Guide#octobot-modules) alongside to the main OctoBot repository **in the same PyCharm window**.
4. In File/Settings/Project/Python Interpreter: select your installed python3.8 and create a new virtual environment through PyCharm.  
![python interpreter](https://github.com/Drakkar-Software/OctoBot/blob/assets/wiki_resources/python_interpreter.png)
5. In File/Settings/Project/Python Dependencies: For each repository: check its required OctoBot repository dependency. This will allow your PyCharm python runner to use your OctoBot repositories as source code directly. Thanks to this you will be able to edit any file in any repo and it will be taken into account in your other PyCharm run profiles runners from other open OctoBot repo. This is useful when running tests. If you skip this, you will need to install every OctoBot module with pip and won't be able to edit their code.  
![python dependencies](https://github.com/Drakkar-Software/OctoBot/blob/assets/wiki_resources/python_dependencies.png)
6. For each OctoBot's repository: install missing dependencies in requirements.txt and dev_requirements.txt. **Warning** do not install the requirements related to the previously downloaded repositories or your python runner will use them instead of your local code version.
7. Create PyCharm run configurations using the previously created virtual env (with all the dependencies installed) for each way you want to start python commands (running OctoBot, running tests, etc). Example of run configs (only the selected one is necessary to start OctoBot):  
![run configuration](https://github.com/Drakkar-Software/OctoBot/blob/assets/wiki_resources/run_config.png)
8. You can now run and debug the whole OctoBot project and its repositories.

### OctoBot architecture

todo add arch
## Octobot's tentacle developer

### About evaluators, strategies and trading modes:
#### Evaluators
Simple python classes that will automatically be wake up when new data is available. Their goal is to set ```self.eval_note``` that will then be made available to the Strategy(ies). They should be dedicated to a single simple task such as evaluate the RSI on the current data or looks for a divergence in a trend for example.
#### Strategies
Strategies are more complex elements, they are accessing all the evaluators evaluations on every time frame and are considering these evaluations to set their ```self.eval_note```. As a comparison if evaluators are human senses, strategies are the brain that will take these senses' signals and decide to do something or not. Strategies can be generic like SimpleStrategyEvaluator that will take any standard evaluator and time frame into account or using specific evaluators only like MoveSignalsStrategyEvaluator.
#### Trading modes
Trading modes use the strategies evaluations to create, update or cancel orders. Using the strategies signals, they are responsible for the way to translate a signal into an order by looking at the available funds, open orders, considering stop loss or not and other trading related responsibilities.


### Tentacle tests

...

### Strategy tester

...

## OctoBot developer
### Backtesting data
Backtesting data files are sqlite database files. When using the regular data collector, these files contain every historical candles the requested exchange is willing to give. You can use a [SQLite browser](https://sqlitebrowser.org/) to explore these files.
