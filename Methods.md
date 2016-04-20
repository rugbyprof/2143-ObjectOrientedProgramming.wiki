A method (or message) in object-oriented programming is a procedure associated with an object. An object is made up of data and behavior, which form the interface that an object presents to the outside world. Data is represented as properties of the object and behavior as methods. For example, a Window object would have methods such as open and close, while its state (whether it is opened or closed) would be a property. 

Source: [ [1] ]

Basically, a method is just a type of function that is defined in a class definition.
Here's a simple example of some methods.

```python
class BankAccount(object):
    def __init__(self):
        pass
    
    def deposit(self):
        pass
    
    def withdraw(self):
        pass
```
In this example, deposit(), withdraw(), and even \__init\__() are considered methods.

### Difference between functions and methods in python
A method differs from a function only in two aspects:

* it belongs to a class and it is defined within a class
* the first parameter in the definition of a method has to be a reference "self" to the instance of the class
* a method is called without this parameter "self"

Source: [ [2] ]

Sources:

1. https://en.wikipedia.org/wiki/Method_(computer_programming)
2. http://www.python-course.eu/object_oriented_programming.php

[1]: https://en.wikipedia.org/wiki/Method_(computer_programming)
[2]: http://www.python-course.eu/object_oriented_programming.php