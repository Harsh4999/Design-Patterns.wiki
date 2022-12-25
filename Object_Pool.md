
## Use
* If we have a cost of creating an instance of a class which is high and we need a large number of objects of this class for short duration then we can use an object pool
* If we dont use it carefully we can hurt application
* Here we either pre-create objects of class or collect unused instances in an in memory cache. When code needs an object of this class we provice it from this cache
* Creation is costly but use is short then only we bring in Object pool also if reset is complicated we should avoid Object Pool

## UML
* Abstract Reusable: Its a class which represent our object
* Concrete Reusable: Implementation of abstract reusable
* Object Pool: It provide method which client can use to get object from the pool it caches instances of reusable product and provides them also provides method to release object

## Implementation
* Object pool should provide a thread safe caching in memory
* Methods to get object and release object should be provided and pool should reset cached objects before giving them out
* Reusable should provide reset method
* If pool runs out of object either create new one or keep on waiting till objects get released
* Make a Poolable interface and whichever class extends it becomes eligible for object pool
* We use inmemory cache or any DS for storing the objects
* After use reset and add back to inmemory cache
* The reset operation should not be costly
* Pre-caching can cause slow startup time & memory consumption
* Eg: ThreadPoolExecutor
* Example code [here](https://github.com/Harsh4999/Design-Patterns/tree/master/src/design/patterns/creational/objectPool)
