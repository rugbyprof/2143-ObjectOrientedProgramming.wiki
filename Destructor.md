A destructor is the polar opposite to the constructor. It is a method that is, automatically if specified, called when an instance/object is about to be destroyed.While being executed it is recovering heap space that was used/allocated during the lifetime of an object. It also closes files and release network resources and resource locks. Destructors can not be overloaded nor can it be inherited. It is used in classes.  
Source: [ [1] ]  

##Destructor  
![](https://images.search.yahoo.com/images/view;_ylt=AwrB8pk4cBxXDX4AyoMunIlQ;_ylu=X3oDMTIzZDU5ampvBHNlYwNzcgRzbGsDaW1nBG9pZAM4NzU2ZDQ4ZWMyMzVkYTIzNWFlMmQxZjQxYjlkZjUyMwRncG9zAzM4BGl0A2Jpbmc-?.origin=&back=https%3A%2F%2Fimages.search.yahoo.com%2Fyhs%2Fsearch%3Fp%3Ddestructors%2Bprogramming%26n%3D60%26ei%3DUTF-8%26fr%3Dyhs-mozilla-002%26fr2%3Dsb-top-images.search.yahoo.com%26hsimp%3Dyhs-002%26hspart%3Dmozilla%26tab%3Dorganic%26ri%3D38&w=570&h=236&imgurl=www-numi.fnal.gov%2Foffline_software%2Fsrt_public_context%2FWebDocs%2FCompanion%2Fcxx_crib%2Fconstr.gif&rurl=http%3A%2F%2Fwww-numi.fnal.gov%2Foffline_software%2Fsrt_public_context%2FWebDocs%2FCompanion%2Fcxx_crib%2Fconstructors.html&size=+4.5KB&name=OO+Concept%3A%3A+Constructors+%26+%3Cb%3EDestructors%3C%2Fb%3E&p=destructors+programming&oid=8756d48ec235da235ae2d1f41b9df523&fr2=sb-top-images.search.yahoo.com&fr=yhs-mozilla-002&tt=OO+Concept%3A%3A+Constructors+%26+%3Cb%3EDestructors%3C%2Fb%3E&b=0&ni=144&no=38&ts=&tab=organic&sigr=1393nb8hl&sigb=15nvajafj&sigi=12robr611&sigt=11eu2o06u&sign=11eu2o06u&.crumb=8KlPBVJZKcn&fr=yhs-mozilla-002&fr2=sb-top-images.search.yahoo.com&hsimp=yhs-002&hspart=mozilla)
###Syntax in different languages:
In C++, destructors have the same name as the class of which they are associated with, but prefixed with a tilde (~).  
In Python, the destructor method is named "__del__". 
In Java, there are no destructors   because java objects are all heap allocated and garbage collected. Instead Java doess support finalizers that are meant to safeguard objects that handle native resources like sockets,window handles, file handles, and etc.  
Source: [ [2] , [3] ]  

##Example Code:

###C++:
Destructors in c++ have the same name as the class.
```c++
#include <iostream>
 
using namespace std;
 
class Line
{
   public:
      void setLength( double len );
      double getLength( void );
      Line();   // This is the constructor declaration
      ~Line();  // This is the destructor: declaration
 
   private:
      double length;
};
 
// Member functions definitions including constructor
Line::Line(void)
{
    cout << "Object is being created" << endl;
}
Line::~Line(void)
{
    cout << "Object is being deleted" << endl;
}
```
Source: [ [4] ] 

###Python:
```python
class Point:
   def __init( self, x=0, y=0):
      self.x = x
      self.y = y
   def __del__(self):
      class_name = self.__class__.__name__
      print class_name, "destroyed"

pt1 = Point()

#Destructor __del__ is called by "del"
del pt1
```
Source: [ [5] ]  
##Sources:
1.https://www.techopedia.com/definition/24284/destructor  
2.https://docs.python.org/2/reference/datamodel.html#object.__del__  
3.http://stackoverflow.com/questions/171952/is-there-a-destructor-for-java  
4.http://www.tutorialspoint.com/cplusplus/cpp_constructor_destructor.htm  
5.http://code.runnable.com/UrvLAdnKp0A9AA3s/destructor-in-python-__del__-for-destructors  

[1]:https://www.techopedia.com/definition/24284/destructor  
[2]:https://docs.python.org/2/reference/datamodel.html#object.__del__  
[3]:http://stackoverflow.com/questions/171952/is-there-a-destructor-for-java  
[4]:http://www.tutorialspoint.com/cplusplus/cpp_constructor_destructor.htm  
[5]:http://code.runnable.com/UrvLAdnKp0A9AA3s/destructor-in-python-__del__-for-destructors