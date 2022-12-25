Chain of Responsibility

## Use
- Whenever we want to avoid coupling between code which sends requests to the code which handles request we use this design patter.
- Typically the code which wants some request handles calls the exact method on an exact object to process it, thus tight coupling while COR (chain of responsibility) solves this problem by giving more than one object, chance to process request.

## UML
- Handler: Interface for handling requests, optionally implements link to next successor, Defines HandleRequest
- Concrete Handler: Implementation of handler can be more than one with different logics, logic for HandleRequest
- Format Handler: formats the request
- Client: Uses the first object in chain and later handler will traverse the chain until it finds correct solution.

## Implementation
- We create object which are chained together, then we give the request to the first object in the chain if it can handle this request than its fine if not it will pass on the request to next object in the chain.
- There is no guarantee that our request will be handled
- We define Handler interface/abstract class
    * Must define the method to accept incoming request
    * Can define method to access successor in chain, if its abstract class then it compulsory to maintain a successor
- Implement Handler in Concrete Handler
    * Define methods to accept incoming request
    * It should check if it can handle request or not if not than it should be able to pass on request to next successor
- Create the chain of objects
    * Typically it is done in init object or by some framework
    * Client only needs first object of chain

## Design Considerations
- Prefer defining handler as interface as it allows you to implement chain of responsibility without worrying about single inheritance rule of java
- Handlers can allow request to propagate even if they handle the request.
- Chain of handlers can be defined using JSON or XML so it becomes dynamic
- Our request may go out of chain without any processing
- Eg: Servlet filter chains
