
1. What is object in java?
   An object is a spftware bundle of variables and related methods.
As the name object-oriented implies, objects are key to understanding object-oriented technology. You can look around you now and see many examples of real-world objects: your dog, your desk, your television set, your bicycle.
These real-world objects share two characteristics: they all have state and they all have behavior. For example, dogs have state (name, color, breed, hungry) and dogs have behavior (barking, fetching, and slobbering on your newly cleaned slacks). Bicycles have state (current gear, current pedal cadence, two wheels, number of gears) and behavior (braking, accelerating, slowing down, changing gears)
2.What is class in java?
   A class--the basic building block of an object-oriented language such as Java--is a template that describes the data and behavior associated with instances of that class. When you instantiate a class you create an object that looks and feels like other instances of the same class. The data associated with a class or object is stored in variables; the behavior associated with a class or object is implemented with methods. Methods are similar to the functions or procedures in procedural languages such as C.
3.What is the difference between object and class?
  1) A class is what you create while coding, but object is created at runtime by your execution environment e.g. JVM. Though you write code, which is required to create object during coding e.g. new Student(), object is not created at that time. They are only created when you run your program.
  2) Most important difference between class and object is that an Object usually has state (though stateless object is also possible). This is used to differentiate with another object. For example, If you have a class to represent Student, then John and Mohan are two object of that class, which has different name, an attribute which differentiate them. 
  3) Object's are also known as instances in Java programming language, and in JVM class is also represented by an instance of java.lang.Class. On the other hand class is also know as type. A reference variable which holds reference of an object have a type, which denotes what kind of object it can reference. For example in following code ConstructorDemo is name of the class, known as type here, cd is a reference variable of type ConstructorDemo, which means it can either point a ConstructorDemo object or it's child classes. When you create Object using new() operator it automatically class the constructor of that class as well.

4.What is the difference between primitive and non primitive data types?
  The main difference is in their actual "value". Primitive data types are all defined by the language specification, are standard across all platforms, and their value is merely a number. 

boolean -- (1 bit, with values specified by Java literals: true, false 
byte -- (8 bits) 
short -- (16 bit signed integer) 
char -- (16 bit unsigned integer) 
int -- (32 bit signed integer) 
long -- (64 bit signed integer) 
float -- (32 bit signed floating point) 
double -- (64 bit signed floating point) 
 
Non-primitives are "Reference-types". These include class-based types, either core library defined or user defined, or array types (no class definition). The value assigned to variables of reference-type will either be a reference to an object (instance of a class) or null. A null value, meaning it does not currently refer to any instance in memory, is the initialization default for instance and class variables. 
