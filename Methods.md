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

### Types of methods
There are three main types of methods: 
* Accessor methods that are used to read data values of an object. 
* Mutator methods that are used to modify the data of an object.
* Manager methods that are used to initialize and destroy objects of a class, e.g. constructors and destructors.

Source: [ [1] ]

Here's an example of an accessor method.
```python
class BankAccount(object):
    def getBalance(self):
        return self.balance
```
As you can see, getBalance() only retrieves the current balance and doesn't edit any data members.

Here's an example of a mutator method.
```python
class BankAccount(object):
    def deposit(self, amount):
        self.balance += amount
```
As you can see, deposit() is adding to the value of the balance, thus it is modifying(or mutating) a data member.

An example of a manager method is a constructor. Python doesn't have explicit constructors like C++ or Java, but the \__init\__() method in Python is something similar, though it is strictly speaking not a constructor. 

Here's an example of the correct usage of \__init\__()
```python
class BankAccount(object):
   def __init__(self, holder, number, balance,credit_line=1500): 
        self.Holder = holder 
        self.Number = number 
        self.Balance = balance
        self.CreditLine = credit_line
```
The \__init\__() method is used to initialize the instance variables of an object.

Source: [ [2] ]

Sources:

1. https://en.wikipedia.org/wiki/Method_(computer_programming)
2. http://www.python-course.eu/object_oriented_programming.php

[1]: https://en.wikipedia.org/wiki/Method_(computer_programming)
[2]: http://www.python-course.eu/object_oriented_programming.php