### What is the difference between Composition and Inheritance in OOP? (detailed answer)

Answer: One of the good question to check the candidate's object-oriented programming skills. There are several differences between Composition and Inheritance in Java, some of them are following:

1. The Composition is more flexible because you can change the implementation at runtime by calling setXXX() method, but Inheritance cannot be changed i.e. you cannot ask a class to implement another class at runtime.

2. Composition builds HAS-A relationship while Inheritance builds IS-A relationship e.g. A Room HAS A Fan, but Mango IS-A Fruit.

3. The parent-child relationship is best represented using Inheritance but If you just want to use the services of another class use Composition.

### What will happen if a class extends two interfaces and they both have a method with same name and signature?

If two interface have  a method with same name and signature , then the class implementing those interfaces will treat the method as one method and will not give any compilation error.

### How to call a method of a subclass, if you are holding an object of the subclass in a reference variable of type superclass? 

Answer: You can call a method of the subclass by first casting the object hold by reference variable of  superclass into the subclass. Once you hold the object in subclass reference type, you can call methods from the subclass. See how type casting works in Java for more details.

More reference :
http://www.java67.com/2016/03/top-21-java-inheritance-interview-Questions-Answer-Programming.html
