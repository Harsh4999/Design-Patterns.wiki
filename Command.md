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
    * Some commands also support undo
    * Each concrete command knows exactly which operation it needs. All needs is parameters for the operation if required.
- Client creates command instance and sets up receiver and parameters
- We can support redo & undo
- Extract normal function into class
- Commads can be inherited and can be reused
- Using compose commands we can create a macro command
- For implementing undo cmd we can use momento design pattern it allows us to store state of receiver in our command
- Eg: Runnable interface

## Pitfall
- Error handling is complicated as coupling with client is not there
- Leads to multithreading and complexity

