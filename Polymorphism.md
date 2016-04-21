Generally, the ability to appear in many forms. In object-oriented programming, polymorphism refers to a programming language's ability to process objects differently depending on their data type or class. More specifically, it is the ability to redefine methods for derived classes. For example, given a base class shape, polymorphism enables the programmer to define different area methods for any number of derived classes, such as circles, rectangles and triangles. No matter what shape an object is, applying the area method to it will return the correct results. Polymorphism is considered to be a requirement of any true object-oriented programming language.

Source: [ [1] ]

###Examples:

##Python Example:
We create two classes:  Bear and Dog, both  can make a distinct sound.  We then make two instances and call their action using the same method.
```python
class Bear(object):
    def sound(self):
        print "Groarrr"
 
class Dog(object):
    def sound(self):
        print "Woof woof!"
 
def makeSound(animalType):
    animalType.sound()
 
 
bearObj = Bear()
dogObj = Dog()
 
makeSound(bearObj)
makeSound(dogObj)

```
Source: [ [2] ]

Sources:


1. http://www.webopedia.com/TERM/P/polymorphism.html
2. https://pythonspot.com/en/poylmorphism/

[1]: http://www.webopedia.com/TERM/P/polymorphism.html
[2]:https://pythonspot.com/en/poylmorphism/