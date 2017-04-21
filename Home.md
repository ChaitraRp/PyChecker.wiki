As the name suggests, PyChecker is a tool to find bugs in python source code. This is similar to [lint]( http://tack.sourceforge.net/olddocs/lint.pdf) for checking C Program. PyChecker is one of the oldest lint tools for Python. It was developed by Eric Newton, John Shue, and Neal Norwitz.

PyChecker’s [website]( http://pychecker.sourceforge.net/) contains a list of problems it can detect. Some of them are listed here:   
* Using a module without importing it
* Parameters mismatch while passing parameters to functions
* Using format strings that don’t match arguments
* Using non-existing class methods and attributes
* Resolving errors with the scope of a functions/class
* Using a variable before setting it
* Unused globals and locals (module or variable)

PyChecker uses a technique called _Static Analysis_. A static analysis tool will read the source code without executing it and will look for common errors in the source code. Since python is a dynamic language, some of the warnings generated might be incorrect; however false warnings are fairly infrequent.

PyChecker tests the source code against style guides which are defined in the official Python style guide, [PEP8]( https://www.python.org/dev/peps/pep-0008/). PyChecker works in several different ways. First, it imports each module. The module is not further processed if there is an import error. The code for each function, class, and method is checked for possible problems.

### Installing and Using PyChecker:   
Download the zip file from [here]( https://sourceforge.net/projects/pychecker/files/)   
Extract the zip file and run setup.py from the terminal:   
```python
python setup.py install
```

To use PyChecker, pass the python source files you want to check on the command line:   
```python
pychecker file1.py file2.py ...
```

### Example:   
This is a sample code named _buggy.py_   
```python
import sys
import math
import pychecker.checker

class Sample:
    """"""
 
    def __init__(self, num1, num2, num3):

        if "Windows" in platform.platform():
            print "You're using Windows!"
        if "Linux" in platform.platform():
            print "You're in Linux!"
 
        self.addition = self.addition(1, 2, 3)
 
    #----------------------------------------------------------------------
    def addition(this):
        """"""
        return 1+2+3
```

Run pychecker on the above code - You can observe that it has listed all the Warnings:   
```python
pychecker buggy.py 

Warnings...

buggy.py:1: Imported module (sys) not used
buggy.py:2: Imported module (math) not used
buggy.py:3: Imported module (pychecker) not used
buggy.py:8: Parameter (num1) not used
buggy.py:8: Parameter (num2) not used
buggy.py:8: Parameter (num3) not used
buggy.py:10: No global (platform) found
buggy.py:15: Invalid arguments to (addition), got 3, expected 0
buggy.py:18: self is not first method argument
```

### Additional Reading:   
[1] [PyChecker](http://pychecker.sourceforge.net/) official website   
[2] [PyLint](https://www.pylint.org/) – another project that’s in the same vein as PyChecker   
[3] [PyFlakes](https://pypi.python.org/pypi/pyflakes) – another similar project   
[4] Doug Hellman’s [review](https://doughellmann.com/blog/2008/03/01/static-code-analizers-for-python/) of Python Static Code Analyzers from the Python Magazine