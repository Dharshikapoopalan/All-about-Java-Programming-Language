**What is Java?**

Java is a popular, powerful programming language created in 1995.

Oracle owns it, and more than 3 billion devices run Java.

It is used for:

Mobile applications (especially Android apps)
Desktop applications
Web applications
Web servers and application servers
Games
Database connection
And much, much more!

**Why Use Java?**

Java works on different platforms (Windows, Mac, Linux, Raspberry Pi, etc.)
It is one of the most popular programming languages in the world
It has great demand in the current job market
It is easy to learn and simple to use
It is open-source and free
It is secure, fast, and powerful
It has huge community support (tens of millions of developers)
Java is an object-oriented language which gives a clear structure to programs and allows code to be reused, lowering development costs
As Java is close to C++ and C#, it makes it easy for programmers to switch to Java or vice versa

**Java Example**

Java is often used in everyday programming tasks, like saying hello to a user:

```

public class Main{
  public static void main(String[] args){
    String name = "John";
    System.out.println("Hello " + name);
  }
}

```
```

public class Main{
  public static void main(String[] args){
    System.out.println("Hello World");
  }
}

```
- In Java, every application begins with a class name, and that class must match the filename.

Let's create our first Java file, called Main.java, which can be done in any text editor (like Notepad).

The file should contain a "Hello World" message, which is written with the following code:

**Main.java**
``` 
public class Main {
  public static void main(String[] args) {
    System.out.println("Hello World");
  }
}

```
```
C:\Users\Your Name>java -version
java version "22.0.0" 2024-08-21 LTS
Java(TM) SE Runtime Environment 22.9 (build 22.0.0+13-LTS)
Java HotSpot(TM) 64-Bit Server VM 22.9 (build 22.0.0+13-LTS, mixed mode)

C:\Users\Your Name>javac Main.java

C:\Users\Your Name>java Main
Hello World
```
