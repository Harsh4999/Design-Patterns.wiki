
## Use
* We use factory method when we want to move the object creational logic from our code to a seperate class
* We do not need to know which class we will need to instantiate & also to allow new classes to be added to system and handle their creation without affecting code
* We let subclasses decide which object to instantiate by overriding the factory method


## Uml
* Base class is the class or interface whos classes will be created further
* Concrete class is the implementation of the base class there can be many concrete class 
* Creator class declares the abstract factory method it also uses that abstract method to create base classes
* Concrete creator class implements the creator class factory method and it returns the instance of one of the concrete class
* We overwrite the factory method of creator base class in concrete creator class and instantiate specific objects related to params.

## Implementation
* Creator class is not needed if concrete can provide a default object or it can be abstract
* Creator class will be abstract with abstract factory method returning abstract base traget class
* Creator can be a concrete class directly if we provide default obj
* Factory method can itself take some criteria to decide which type of instance to create
* We end up with one concrete creator per concrete implementation of base class
* Eg: Collection framework AbstractCollection has iterator method its factory method.
* In factory method implementation subclasses provide with actual instance.
* Example code [here](https://github.com/Harsh4999/Design-Patterns/tree/master/src/design/patterns/creational/factoryMethod)