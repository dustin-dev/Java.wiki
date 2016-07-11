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
* We will learn to hide unnecessary details in our classes and provide a clear and simple interface for working with them.  

**Inheritance**
* We will explain how class hierarchies improve code readability and enable the reuse of functionality.  

**Abstraction**
* We will learn how to work through abstractions: to deal with objects considering their important characteristics and ignore all other details.  

**Polymorphism**
* We will explain how to work in the same manner with different objects, which define a specific implementation of some abstract behavior.  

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
