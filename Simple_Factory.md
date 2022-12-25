***Creational design pattern***.

## Use
* If we have more than one way to instantiate an object and a simple logic is used to choose correct class.


## UML
* We have an abstract class which is implemented at many classes
* Factory class has a static method which injects a param and depending upon the param we decide which implementation of class will be instantiated

## Implementation
* We make a seperate class for our simple factory
* This class has the static method which returns the desired object instance.
* Method is static and accepts some argument to decide which class to instatiate
* We can also provide additional args to use in the constructor of the target instance
* Factory class helps us identifying which abstract implementation we want to use easily avoiding the hard coding of a single class
* It can also be a simple static method in the same class
* Simple factory can also use builder to create the class
* Eg: NumberFormat class
* Example code [here](https://github.com/Harsh4999/Design-Patterns/tree/master/src/design/patterns/creational/simpleFactory)

