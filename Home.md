Welcome to the Java-Code-Samples wiki!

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