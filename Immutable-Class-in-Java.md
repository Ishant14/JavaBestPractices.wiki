Immutable objects are instances whose state doesn’t change after it has been initialized. For example, String is an immutable class and once instantiated its value never changes.Everytime we try to append() or concatenate() something with String it creates a new String but it does not change the same String.

Immutable class is good for caching purpose because you don’t need to worry about the value changes. Other benefit of immutable class is that it is inherently thread-safe, so you don’t need to worry about thread safety in case of multi-threaded environment.

### How to make immutable class

* Declare the class as final so it can’t be extended.
* Make all fields private so that direct access is not allowed.
* Don’t provide setter methods for variables
* Make all mutable fields final so that it’s value can be assigned only once.
* Initialize all the fields via a constructor performing deep copy.
* Perform cloning of objects in the getter methods to return a copy rather than returning the actual object reference.

### # _For coding exmaple , please refer to the immutable package in code section_
