# Research
Used for research notes and purposes.

## Table of Contents
**[Fundamentals of OOP](#fundamentals-of-oop)**  
**[Java Interfaces](#java-interfaces)**   
**[JUnit](#junit)**  
**[JPA](#jpa)**   
**[JDBC](#jdbc)**     

## Java

### Fundamentals of OOP
**RESOURCES**: http://www.introprogramming.info/english-intro-csharp-book/read-online/chapter-20-object-oriented-programming-principles/#_Toc362296564

**Encapsulation**
* Encapsulation is one of the main concepts in OOP. It is also called "information hiding". An object has to provide its users only with the essential information for manipulation, without the internal details. A Secretary using a Laptop only knows about its screen, keyboard and mouse. Everything else is hidden internally under the cover. She does not know about the inner workings of Laptop, because she doesn’t need to. 

**Inheritance**
* Inheritance is a fundamental principle of object-oriented programming. It allows a class to "inherit" (behavior or characteristics) of another, more general class. For example, a lion belongs to the biological family of cats (Felidae). All cats that have four paws, are predators and hunt their prey.

**Abstraction**
* Abstraction means working with something we know how to use without knowing how it works internally. A good example is a television set. We don’t need to know the inner workings of a TV, in order to use it. All we need is a remote control with a small set of buttons (the interface of the remote) and we will be able to watch TV.  

**Polymorphism**
* Polymorphism allows treating objects of a derived class as objects of its base class. For example, big cats (base class) catch their prey (a method) in different ways. A Lion (derived class) sneaks on it, while a Cheetah (another derived class) simply outruns it. Polymorphism allows us to treat a cat of random size just like a big cat and command it "catch your prey", regardless of its exact size.
  

### Java Interfaces
 **RESOURCES**: http://www.tutorialspoint.com/java/java_interfaces.htm

**__What is it?__**
  * An interface is a reference type in Java, it is similar to class, it is a collection of abstract methods. A class implements an interface, thereby inheriting the abstract methods of the interface.

An interface is similar to a class in the following ways:
  1. An interface can contain any number of methods. 
  2. An interface is written in a file with a .java extension, with the name of the interface matching the name of the file. 
  3. The byte code of an interface appears in a .class file. 
  4. Interfaces appear in packages, and their corresponding bytecode file must be in a directory structure that matches the package name. 

However, an interface is different from a class in several ways, including:
  1. You cannot instantiate an interface. 
  2. An interface does not contain any constructors.
  3. All of the methods in an interface are abstract.
  4. An interface cannot contain instance fields. The only fields that can appear in an interface must be declared both static and final.
  5. An interface is not extended by a class; it is implemented by a class.
  6. An interface can extend multiple interfaces.

### JUnit
**RESOURCES**: http://www.tutorialspoint.com/junit/junit_test_framework.htm

**__What is it?__**
JUnit is a Regression Testing Framework used by developers to implement unit testing in Java and accelerate programming speed and increase the quality of code.

**Fixtures:**
The purpose of a test fixture is to ensure that there is a well known and fixed environment in which tests are run so that results are repeatable. It includes:

* setUp() method which runs before every test invocation.  
* tearDown() method which runs after every test method.

**Test Suite Example**
```java
import org.junit.runner.RunWith;
import org.junit.runners.Suite;

//JUnit Suite Test
@RunWith(Suite.class)
@Suite.SuiteClasses({ 
   TestJunit1.class ,TestJunit2.class
})
public class JunitTestSuite {
}
```

**JUnit Classes**
JUnit classes are important classes which is used in writing and testing JUnits. Some of the important classes are:

* Assert which contain a set of assert methods.  
* TestCase which contain a test case defines the fixture to run multiple tests.  
* TestResult which contain methods to collect the results of executing a test case.  



### JPA
 **RESOURCES**: http://www.tutorialspoint.com/jpa/
 
**__What is it?__**
  * Java Persistence API is a collection of classes and methods to persistently store the vast amounts of data into a database which is provided by the Oracle Corporation.

### JDBC
 **RESOURCES**: http://www.tutorialspoint.com/jdbc

**__What is it?__**
  * JDBC stands for **J**ava **D**ata**b**ase **C**onnectivity, which is a standard Java API for database-independent connectivity between the Java programming language and a wide range of databases.
  * Fundamentally, JDBC is a specification that provides a complete set of interfaces that allows for portable access to an underlying database.
