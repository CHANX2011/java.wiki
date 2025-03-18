What is Java?
Java is a high-level, object-oriented programming language developed by Sun Microsystems in the mid-1990s. It is designed to be platform-independent, meaning that code written in Java can run on any device that has a Java Virtual Machine (JVM).

Key Features of Java
Platform Independence: Java programs are compiled into bytecode, which can be executed on any platform with a compatible JVM, adhering to the "Write Once, Run Anywhere" (WORA) principle.

Object-Oriented: Java follows the principles of object-oriented programming (OOP), which include encapsulation, inheritance, and polymorphism. This allows for modular, reusable, and maintainable code.

Robustness: Java provides strong memory management, exception handling, and type checking, which contribute to its robustness and reliability.

Automatic Garbage Collection: Java automatically manages memory through garbage collection, which helps in reclaiming memory occupied by objects that are no longer in use.

Multithreading Support: Java has built-in support for multithreading, allowing developers to write programs that can perform multiple tasks simultaneously.

Rich Standard Library: Java comes with a comprehensive standard library (Java API) that provides various utilities, data structures, and functions for building applications.

History of Java
1991: Java was initiated as a project called "Green" by James Gosling and his team at Sun Microsystems.
1995: Java 1.0 was officially released, gaining popularity for web development through applets.
1998: Java 2 was released, introducing the Java 2 Platform, which included new features like Swing and Collections.
2006: Sun released Java under an open-source license, enhancing its community-driven development.
2010: Oracle Corporation acquired Sun Microsystems and took over Java's development.
Basic Concepts in Java
Syntax: Java syntax is similar to C and C++, making it relatively easy to learn for programmers familiar with those languages.

Classes and Objects: In Java, everything revolves around classes and objects. A class is a blueprint for creating objects (instances), which contain both data (attributes) and methods (functions).

Main Method: The entry point for any Java program is the main method, defined as:


public static void main(String[] args) {
    // Code goes here
}
Data Types: Java supports various data types, including primitive types (int, char, boolean, etc.) and reference types (classes, arrays).

Control Structures: Java includes common control structures like loops (for, while), conditionals (if, switch), and exception handling (try-catch).

Example of a Simple Java Program
Here's a simple Java program that prints "Hello, World!" to the console:

java

public class HelloWorld {
    public static void main(String[] args) {
        System.out.println("Hello, World!");
    }
}
Running a Java Program
Write the Code: Save the above code in a file named HelloWorld.java.
Compile: Use the command:
bash

javac HelloWorld.java
Run: Execute the program with:
bash

java HelloWorld
