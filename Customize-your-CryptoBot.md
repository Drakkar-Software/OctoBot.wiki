## CryptoBot is customizable !

You can easily create or add existing modules to your CryptoBot.

Modules are evaluators ( using social media, trend analysis, news, ...), strategies ( interpretations of evaluator's evaluations) and analysis tools (implementation of a bollinger bands in depth analysis, twitter posts reader, ...).

CryptoBot is available for free with [basic implementations of a lot of different evaluators](https://github.com/Trading-Bot/CryptoBot-Packages). The very high modularity in CryptoBot's architecture allows it to automatically look for the most advanced version(s) of all the available evaluator and automatically use them in it's trading strategies.

Therefore, anyone can implement its own version of any evaluator or analysis tool or use another version provided by someone else !

## Module customization
All you need to do, to improve a module, is to extend the existing one you want to improve and re-implement the methods you want to change.

Examples:

1. **TwitterNewsEvaluator** is a simple Twitter evaluator available by default in ```CryptoBot/evaluator/Social/new_evaluator.py```. To improve it, all you need to do is to create a file, let's say ```advanced_twitter_news_evaluator.py``` containing a class extending the simple evaluator:
```python
from evaluator.Social.news_evaluator import TwitterNewsEvaluator


class AdvancedTwitterNewsEvaluator(TwitterNewsEvaluator):
    def __init__(self):
        super().__init__()

    # let's say we want to change this method
    def get_tweet_sentiment(self, tweet):
        sentiment = 1
        # some advanced tweet analysis to set sentiment value
        return sentiment
```
2. **StatisticAnalysis** is a simple Statistic analysis tool available by default in ```CryptoBot/evaluator/Util/statistics_analysis.py```. To improve it, all you need to do is to create a file, let's say ```advanced_statistics_analysis.py``` containing a class extending the simple analyser:
```python
from evaluator.Util.statistics_analysis import StatisticAnalysis


class AdvancedStatisticAnalysis(StatisticAnalysis):

    # let's say we want to change this method
    @staticmethod
    def analyse_recent_trend_changes(data_frame, delta_function):
        changes = 1
        # some advanced trend change detection here
        return changes
```
3. **InstantSocialReactionMixedStrategiesEvaluator** is a simple strategy tool available by default in ```CryptoBot/evaluator/Strategies/mixed_strategies_evaluator.py```. To improve it, all you need to do is to create a file, let's say ```advanced_instant_strategy_evaluator.py``` containing a class extending the simple strategy:
```python
from evaluator.Strategies import InstantSocialReactionMixedStrategiesEvaluator


class AdvancedInstantSocialReactionMixedStrategiesEvaluator(InstantSocialReactionMixedStrategiesEvaluator):

    # eval_impl is the methods called when CryptoBot is asking for a strategy evaluation
    def eval_impl(self):
        final_evaluation = 0
        # some advanced computations to set final_evaluation value

        # finally, update self.eval_note to store the strategy result
        self.eval_note = final_evaluation 
    
```
## Module installation

Only 2 steps are necessary to install a new module:
1. Store the module in the ```Advanced``` folder contained in the folder of the basic version of the module
2. In this ```Advanced``` folder, create or update the ```__init__.py``` file to add the following line:
```python
from .file_containing_new_implementation_name import *
```
Examples with the modules created in the **Module creation** section:

1. **TwitterNewsEvaluator** 
* Store the module file: ```advanced_twitter_news_evaluator.py``` in ```CryptoBot/evaluator/Social/Advanced```
* ```In CryptoBot/evaluator/Social/Advanced```, create or edit the ```__init__.py``` file and add the following line:
```python
from .advanced_twitter_news_evaluator import *
```
2. **StatisticAnalysis** 
* Store the module file: ```advanced_statistics_analysis.py``` in ```CryptoBot/evaluator/Util/Advanced```
* ```In CryptoBot/evaluator/Util/Advanced```, create or edit the ```__init__.py``` file and add the following line:
```python
from .advanced_statistics_analysis import *
```
3. **InstantSocialReactionMixedStrategiesEvaluator** 
* Store the module file: ```advanced_instant_strategy_evaluator.py``` in ```CryptoBot/evaluator/Strategies/Advanced```
* ```In CryptoBot/evaluator/Strategies/Advanced```, create or edit the ```__init__.py``` file and add the following line:
```python
from .advanced_instant_strategy_evaluator import *
```

## Advanced: Evaluator and Strategy creation
With CryptoBot, everyone can create it's own evaluators and strategies, even if it's not already existing already in a simple version. 

In order to add a new type of evaluator, you need to respect the following rules:
* Evaluators extend any type of _implementation_ of **RealTimeEvaluator**, **SocialEvaluator** or **TAEvaluator**

Example: RSIMomentumEvaluator extends _MomentumEvaluator_ which extends **TAEvaluator**. Here RSIMomentumEvaluator is an evaluator extending **TAEvaluator**'s implementation _MomentumEvaluator_

In order to add a new type of strategy, you need to respect the following rules:
* Strategies extend any type of _implementation_ of **StrategiesEvaluator**

Example: InstantSocialReactionMixedStrategiesEvaluator extends _MixedStrategiesEvaluator_ which extends **StrategiesEvaluator**. Here InstantSocialReactionMixedStrategiesEvaluator is a strategy extending **StrategiesEvaluator**'s implementation _MixedStrategiesEvaluator_


* Evaluators and strategies have to implement all the ```@abstractmethod``` methods.
* Evaluators other than the ones extending **TAEvaluator** can be threaded, in this case ```self.is_threaded``` should be set to true. Strategies can't be threaded.
* Evaluators and strategies have to set ```self.eval_note``` to a value between -1 and 1 (-1 for buy and 1 for sell) to be considered.
* Evaluators are ignored if ```self.enabled``` is not set to true.
* Evaluators and strategy files have to be included in the ```__init__.py``` file using the following line: 
```from .evaluator_file import *```. 

Including a new evaluator or strategy will automatically tell CryptoBot to load this evaluator or strategy.