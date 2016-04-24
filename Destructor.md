A destructor is the polar opposite to the constructor. It is a method that is, automatically if specified, called when an instance/object is about to be destroyed.While being executed it is recovering heap space that was used/allocated during the lifetime of an object. It also closes files and release network resources and resource locks. Destructors can not be overloaded nor can it be inherited. It is used in classes.  
Source: [ [1] ]  

##Destructor  

###Syntax in different languages:
In C++, destructors have the same name as the class of which they are associated with, but prefixed with a tilde (~).  
In Python, the destructor method is named "__del__".  
Source: [ [2] ]  

##Example Code:
###C++:

Source: [ [3] ] 
###Python:

Source: [ [4] ]  
1.https://www.techopedia.com/definition/24284/destructor  
2.https://docs.python.org/2/reference/datamodel.html#object.__del__  
3.  
4.  
  
[1]:https://www.techopedia.com/definition/24284/destructor  
[2]:https://docs.python.org/2/reference/datamodel.html#object.__del__  
[3]:  
[4]: