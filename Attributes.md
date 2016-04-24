## Definition:
Data can be created anywhere, and used by any code at any time. In OOP, we want to restrict some data so that it can only be acted-upon by the Methods in the same Object. These restricted variables have a special name: Attributes.

Every Attribute is a Variable, with three special features:

1) The Class that creates the Object usually provides a default or starting value for each Attribute

2) Attributes can optionally be hidden from other code

3) Attributes can optionally be made visible to other code, but made uneditable (only the code (Methods) in the Attribute's    Object can edit the Attribute)

Source [ [1] ]
## Examples
### Python:
A class attribute is an attribute of the class (circular, I know), rather than an attribute of an instance of a class.

Let’s use an example to illustrate the difference. Here, class_var is a class attribute, and i_var is an instance attribute:

```python
class MyClass(object):
    class_var = 1

    def __init__(self, i_var):
        self.i_var = i_var
```

Note that all instances of the class have access to class_var, and that it can also be accessed as a property of the class itself

Source [ [2] ]

## C++
Here the attributes of the Class Box are made public meaning they can be directly accessed by the user as you can see in the example below.

```C++
class Box
{
   public:
      double length;   // Length of a box
      double breadth;  // Breadth of a box
      double height;   // Height of a box
};

int main( )
{
   Box Box1;        // Declare Box1 of type Box
   Box Box2;        // Declare Box2 of type Box
   double volume = 0.0;     // Store the volume of a box here
 
   // box 1 specification
   Box1.height = 5.0; 
   Box1.length = 6.0; 
   Box1.breadth = 7.0;
```
Sources:
   1. https://en.wikibooks.org/wiki/A-level_Computing/AQA/Paper_1/Fundamentals_of_programming/Object-oriented_programming
   2. https://www.toptal.com/python/python-class-attributes-an-overly-thorough-guide
   3. http://www.tutorialspoint.com/cplusplus/cpp_classes_objects.htm