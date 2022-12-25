

## Use
* Whenever we have two or more objects which work together forming a kit or set there can be multiple sets or kits that can be created by client code
* So we seperate client code from concrete objects forming such a set and also from the code which creates these sets.
* Whenever we have some usecase where we want to provide avaiblity of certain types of object to certain type of rules we use it.
* eg: If the user inside game is on level 10 then provide them gold walls, gold motar, etc..

## UML
* Abstract product is interface for a type of a product
* Concrete product is the implementation or extention of the abstract product (child of abstract)
* Abstract factory is interface defining operations to create products
* Concrete factory is implementation of abstract factory

## Implementation
* We generally group different categories under one factory instance and have seperate implementation of the factory.
* Client can select a factory implementation to use a particular group of classes
* If our objects are expensive to create then we can transparently switch facotry implementation to use prototype design to create the object insid
* Eg: DocumentBuilderFactory
* Example Code [here](https://github.com/Harsh4999/Design-Patterns/tree/master/src/design/patterns/creational/abstractFactory)


