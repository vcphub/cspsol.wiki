# List Comprehensions

Python supports List Comprehensions which are a fast and concise way to create lists without using multiple lines. They are easily understandable when simple, and you will be using them in your code for this course.

```
>>> fifths = [i for i in range(25) if i%5==0]
>>> fifths
[0, 5, 10, 15, 20]

```

# Import Statement

If you intend to use PuLP in your model, you will need the import statement. The import statement 
* makes the contents of another module (file of program code) available in the module you are currently writing 
* i.e. functions and values defined in pulp.py that you will be required to call, become usable. In this course you will use:

```
>> from pulp import *
```

# Functions
Functions can be define using the keyword define.

```
def name(inputparameter1, inputparameter2, . . .):
    #function body
```

# Classes
Consider following example:

```
class Pattern:
    cost = 1
    trimValue = 0.04
    totalRollLength = 20
    lenOpts = [5, 7, 9]

def __init__(self,name,lengths = None):
    self.name = name
    self.lengthsdict = dict(zip(self.lenOpts,lengths))

def __str__(self):
    return self.name

def trim(self):
    return Pattern.totalRollLength - sum([int(i)*self.lengthsdict[i] for i in self.lengthsdict])
```

# Also See
* [[pulp]]
* [[Optaplanner]]
* [[OptaPy]]

# Ref
* https://coin-or.github.io/pulp/main/basic_python_coding.html