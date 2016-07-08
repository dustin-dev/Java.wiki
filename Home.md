My Java-Code-Samples

## Table of Contents
**[Hello World Example](#helloworld)**  
**[If/else Example](#if-else)**   
**[For Loop Example](#for-loop)**   
**[String Reverse Example](#string-reverse)**    
**[Java Interface Example](#java-interface)**   

### HelloWorld
Beginning with a **HelloWorld** example:
```java
class HelloWorld
{
   public static void main(String args[])
   {
      System.out.println("Hello World");
   }
}
```

### If Else
Basic **if/else** statements:
```java
// If else in Java code
import java.util.Scanner;
 
class IfElse {
  public static void main(String[] args) {
    int marksObtained, passingMarks;
 
    passingMarks = 40;
 
    Scanner input = new Scanner(System.in);
 
    System.out.println("Input marks scored by you");
 
    marksObtained = input.nextInt();
 
    if (marksObtained >= passingMarks) {
      System.out.println("You passed the exam.");
    }
    else {
      System.out.println("Unfortunately you failed to pass the exam.");
    }
  }
}
```

### For Loop
Simple **for loop** example:
```java
//Java for loop program
class ForLoop {
  public static void main(String[] args) {
    int c;
 
    for (c = 1; c <= 10; c++) {
      System.out.println(c);
    }
  }
}
```

### String Reverse
Enter a **string** and **reverse** it:
```java
import java.util.*;
 
class ReverseString
{
   public static void main(String args[])
   {
      String original, reverse = "";
      Scanner in = new Scanner(System.in);
 
      System.out.println("Enter a string to reverse");
      original = in.nextLine();
 
      int length = original.length();
 
      for ( int i = length - 1 ; i >= 0 ; i-- )
         reverse = reverse + original.charAt(i);
 
      System.out.println("Reverse of entered string is: "+reverse);
   }
}
```

###  Java Interface
Simple example of a **java interface**:
```java
interface Info {
  static final String language = "Java";  
  public void display();
}
 
class Simple implements Info {
  public static void main(String []args) {
    Simple obj = new Simple();
    obj.display();
  } 
 
  // Defining method declared in interface
 
  public void display() {
    System.out.println(language + " is awesome");
  } 
}
```
Visit [this](http://stackoverflow.com/questions/2586389/when-best-to-use-an-interface-in-java) stackoverflow page for more info