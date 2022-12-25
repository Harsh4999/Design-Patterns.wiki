Command

## Use
- We can create a simple method call to an object.
- This object can be passed anywhere as args we can queue and store object calls.

## UML
- Command interface:
    * Defines interface for executing an operation
    * execute() method
- Concrete command:
    * Binding between receiver & action
    * Implements execute using receiver
- Receiver:
    * Actually performs operation described in request
    * Has a method mention which was mentioned by the command
- Invoker:
    * Executes the command
- Client:
    * Creates concrete commands

## Implementation
- Command Interface:
    * Must define executes method

