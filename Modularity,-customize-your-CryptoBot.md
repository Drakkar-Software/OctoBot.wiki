# Modularity, customize your CryptoBot

You can easily create or add existing modules to your CryptoBot.

Modules are evaluators ( using social media, trend analysis, news, ...) and analysis tools (implementation of a bollinger bands in depth analysis, twitter posts reader, ...).

CryptoBot is available for free with basic implementations of a lot of different evaluators. The very high modularity in CryptoBot's architecture allows it to look for the most advanced version(s) of all the available evaluator and automatically use them in it's trading strategies.

Therefore, anyone can implement its own version of any evaluator or analysis tool or use another version provided by someone else !

Both creation and installation of any module are very simple.

## Module creation
### Improving an existing module
All you need to do, to improve a module, is to extend the existing one you want to improve and re-implement the methods you want to change.

Examples:

1. **TwitterNewsEvaluator** is a simple Twitter evaluator available by default in ```CryptoBot/evaluator/Social/new_evaluator.py```. To improve it, all you need to do is to create a file, let's say ```advanced_twitter_news_evaluator.py``` containing a class extending the simple evaluator:
```python
from evaluator.Social.news_evaluator import TwitterNewsEvaluator


class AdvancedTwitterNewsEvaluator(TwitterNewsEvaluator):
    def __init__(self):
        super().__init__()

    # let's say we want to change this method
    def get_sentiment(self, tweet):
        # some advanced tweet analysis
        return
```
2. **DivergenceAnalyser** is a simple Divergence analysing tool available by default in ```CryptoBot/Util/divergence_analyser.py```. To improve it, all you need to do is to create a file, let's say ```advanced_divergence_analyser.py``` containing a class extending the simple analyser:
```python
from evaluator.Util.divergence_analyser import DivergenceAnalyser


class AdvancedDivergenceAnalyser(DivergenceAnalyser):

    # let's say we want to change this method
    @staticmethod
    def detect(data_frame, indicator_data_frame):
        # some advanced divergence detection here
        return
```
## Module installation

Only 2 steps are necessary to install a new module:
1. Store the module in the ```Advanced``` folder contained in the folder of the basic version of the module
2. In this ```Advanced``` folder, create or update the ```__init__.py``` file to add the following line:
```
from .file_containing_new_implementation_name.py import *
```
Examples with the modules created in the **Module creation** section:

1. **TwitterNewsEvaluator** 
* Store the module file: ```advanced_twitter_news_evaluator.py``` in ```CryptoBot/evaluator/Social/Advanced```
* ```In CryptoBot/evaluator/Social/Advanced```, create or edit the ```__init__.py``` file and add the following line:
```python
from ._advanced_twitter_news_evaluator.py import *
```
2. **DivergenceAnalyser** 
* Store the module file: ```advanced_divergence_analyser.py``` in ```CryptoBot/Util/Advanced```
* ```In CryptoBot/Util/Advanced```, create or edit the ```__init__.py``` file and add the following line:
```python
from ._advanced_divergence_analyser.py import *
```