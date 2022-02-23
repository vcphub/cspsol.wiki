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

# Also See
* [[Optaplanner]]
* [[OptaPy]]