### The [Java Tutorials](https://docs.oracle.com/javase/tutorial/index.html)

Java is a platform independent programming language.It means that program is written once and the program is executed irrespective of the operating system.

> "Write once, run anywhere" (WORA), or sometimes "write once, run everywhere" (WORE), was a slogan created by Sun Microsystems to illustrate the cross-platform benefits of the Java language.

---

> [**Java Downloads for All Operating Systems**](https://www.java.com/en/download/manual.jsp) « [installation process](https://www.java.com/en/download/help/windows_manual_download.xml)

**Java Programming Language**

Java is a programming language and computing platform first released by Sun Microsystems in 1995. It is the underlying technology that powers Java programs including utilities, games, and business applications. Java runs on more than 850 million personal computers worldwide, and on billions of devices worldwide, including mobile and TV devices. Java is composed of a number of key components that, as a whole, create the Java platform.

---

#### [Java Platform Overview](https://docs.oracle.com/javase/8/docs/technotes/guides/)

Oracle provides two principal software products in the Java Platform, Standard Edition (Java SE) family:
> Java SE Runtime Environment (JRE)
The JRE provides the libraries, Java virtual machine, and other components necessary for you to run applets and applications written in the Java programming language. This runtime environment can be redistributed with applications to make them free-standing.

> Java SE Development Kit (JDK)
The JDK includes the JRE plus command-line development tools such as compilers and debuggers that are necessary or useful for developing applets and applications.

#### [JDK 8 and JRE 8 Installation Start Here](https://docs.oracle.com/javase/8/docs/technotes/guides/install/install_overview.html)

Both the Java SE Development Kit (JDK) and Java SE Runtime Environment (JRE) require at minimum a Pentium 2 266 MHz processor.
<br />
> [Java System PATH variable](https://www.java.com/en/download/help/path.xml)?

The PATH is the system variable that your operating system uses to locate needed executables from the command line or Terminal window.

```cmd
SET PATH	= 	%JAVA_HOME%\bin		[OS to find java, javac, javap… commands]
SET JAVA_HOME	=	C:\Program Files (x86)\Java\jdk1.8.0_66 [location of a JDK home dir]
```

[**Java Update**](https://docs.oracle.com/javase/8/docs/technotes/guides/deploy/jcp.html#JSDPG759): The directory `Program Files\Common Files\Java\Java Update`, or `Program Files (x86)\Common Files\Java\Java Update` on 64-bit operating systems, contains Java Update, which enables you to keep your computer up-to-date automatically with the latest JRE releases.

**Temporary Internet Files**: Java SE uses the directory `%APPDATA%` to store temporary files. To determine the location of this directory, go to the Java Control Panel (from the Windows Control Panel). Select the General tab. In the Temporary Internet Files panel, click Settings. Note that only advanced users should modify the settings for temporary files.

In addition to the disk space required for the installed images, there must be sufficient disk space for Java Update. The following tables give the disk space requirements for the JRE and JDK, respectively:

| JDK | JRE | Installed Image |
| :-- | :-- | :--: |
| Development Tools, including JavaFX SDK |  | 245 MB |
| Source Code | | 27 MB |
| | Java Runtime Environment, including JavaFX Runtime | 124 MB |
| | Java Update | 2 MB |

---

**Java Runtime Edition**
<br />
When you download Java, you get the Java Runtime Environment (JRE). The JRE consists of the Java Virtual Machine (JVM), Java platform core classes, and supporting Java platform libraries. All three are required to run Java applications on your computer. With Java 7, Java applications run as desktop applications from the operating system, as a desktop application but installed from the Web using Java Web Start, or as a Web Embedded application in a browser (using JavaFX).

**Java Programming Language**
 * Java is an object-oriented programming language that includes the following features.
 * Platform Independence - Java applications are compiled into bytecode which is stored in class files and loaded in a JVM. Since applications run in a JVM, they can be run on many different operating systems and devices.
 * Object-Oriented - Java is an object-oriented language that take many of the features of C and C++ and improves upon them.
 * Automatic Garbage Collection - Java automatically allocates and deallocates memory so programs are not burdened with that task.
 * Rich Standard Library - Java includes a vast number of premade objects that can be used to perform such tasks as input/output, networking, and date manipulation.

#### [Java Development Kit](..//JVM-Class-Loader-SubSystem)

The Java Development Kit (JDK) is a collection of tools for developing Java applications. With the JDK, you can compile programs written in the Java Programming language and run them in a JVM. In addition, the JDK provides tools for packaging and distributing your applications.

The JDK and the JRE share the Java Application Programming Interfaces (Java API). The Java API is a collection of prepackaged libraries developers use to create Java applications. The Java API makes development easier by providing the tools to complete many common programming tasks including string manipulation, date/time processing, networking, and implementing data structures (e.g., lists, maps, stacks, and queues).

#### Get started with [_Java Technology_](https://docs.oracle.com/javase/tutorial/getStarted/intro/definition.html)

_In the Java programming language, all source code is first written in plain text files ending with the `.java` extension. Those source files are then compiled into `.class` files by the javac compiler. A `.class` file does not contain code that is native to your **processor**; it instead contains **bytecodes** — the machine language of the Java Virtual Machine (JVM). The java launcher tool then runs your application with an instance of the Java Virtual Machine._

| Figure showing MyProgram.java, compiler, MyProgram.class, Java VM, and My Program running on a computer. |
| :--: |
| ![MyProgram.java](https://docs.oracle.com/javase/tutorial/figures/getStarted/getStarted-compiler.gif "An overview of the software development process.") |

Because the Java VM is available on many different operating systems, the same .class files are capable of running on Microsoft Windows, the Solaris™ Operating System (Solaris OS), Linux, or Mac OS.

| _Figure showing source code, compiler, and Java VM's for Win32, Solaris OS/Linux, and Mac OS_ |
| :--: |
| ![Figure showing source code, compiler, and Java VM's for Win32, Solaris OS/Linux, and Mac OS](https://docs.oracle.com/javase/tutorial/figures/getStarted/helloWorld.gif "Through the Java VM, the same application is capable of running on multiple platforms.") |

#### The Java Platform

A platform is the hardware or software environment in which a program runs. We've already mentioned some of the most popular platforms like Microsoft Windows, Linux, Solaris OS, and Mac OS. Most platforms can be described as a combination of the operating system and underlying hardware. The Java platform differs from most other platforms in that it's a software-only platform that runs on top of other hardware-based platforms.

The Java platform has two components:

* The Java Virtual Machine
* The Java Application Programming Interface (API)

You've already been introduced to the Java Virtual Machine; it's the base for the Java platform and is ported onto various hardware-based platforms.<br />

The API is a large collection of ready-made software components that provide many useful capabilities. It is grouped into libraries of related classes and interfaces; these libraries are known as packages. The next section, What Can Java Technology Do? highlights some of the functionality provided by the API.

| Figure showing MyProgram.java, API, Java Virtual Machine, and Hardware-Based Platform |
| :--: |
| ![JVM](https://docs.oracle.com/javase/tutorial/figures/getStarted/getStarted-jvm.gif "The API and Java Virtual Machine insulate the program from the underlying hardware.") |

As a platform-independent environment, the Java platform can be a bit slower than native code. However, advances in compiler and virtual machine technologies are bringing performance close to that of native code without threatening portability.

The terms"Java Virtual Machine" and "JVM" mean a Virtual Machine for the Java platform.

-----

The Java VM requires that the class you execute with it have a main method at which to begin execution of your application.
<br />
A [Closer Look at the "Hello World!" Application](https://docs.oracle.com/javase/tutorial/getStarted/application/index.html) discusses the main method in detail.

```java
/**
 * The HelloWorldApp class implements an application that
 * simply displays "Hello World!" to the standard output.
 */
class HelloWorldApp {
    public static void main(String[] args) {
        System.out.println("Hello World!"); //Display the string.
    }
}
```

----

#### [Java OOPs Concept](https://www.janbasktraining.com/blog/what-is-java-oops-concept/)
Java is a platform independent and object-oriented language. Being an object-oriented language, it supports OOPS concepts. All four object-oriented features including abstraction, encapsulation, inheritance, and polymorphism all are supported by Java. Java program works on the class and object concepts in order to support OOPS concepts.

![](https://www.janbasktraining.com/blog/wp-content/uploads/2018/05/1.png)

[Wikipedia](https://en.wikipedia.org/wiki/Object-oriented_programming): Object-oriented programming (OOP) is a programming paradigm based on the concept of "objects", which can contain data, in the form of fields (often known as attributes), and code, in the form of procedures (often known as methods).

#### [_Object-Oriented Programming_](https://docs.oracle.com/en/database/oracle/oracle-database/12.2/jjdev/Java-overview.html#GUID-2179A214-AF5E-4FE5-83DF-EBB6A464ED35) Concepts

_If you've never used an [object-oriented programming language](https://docs.oracle.com/javase/tutorial/java/concepts/index.html) before, you'll need to learn a few basic concepts before you can begin writing any code. This lesson will introduce you to objects, classes, inheritance, interfaces, and packages. Each discussion focuses on how these concepts relate to the real world, while simultaneously providing an introduction to the syntax of the Java programming language._

##### [Object](https://docs.oracle.com/javase/tutorial/java/concepts/object.html)

_An object is a software bundle of related state and behavior. Software objects are often used to model the real-world objects that you find in everyday life. This lesson explains how state and behavior are represented within an object, introduces the concept of data encapsulation, and explains the benefits of designing your software in this manner._

| A software object | A bicycle modeled as a software object |
| :---: | :---: |
| ![Object Bundle](https://docs.oracle.com/javase/tutorial/figures/java/concepts-object.gif "A software object") | ![Object Data](https://docs.oracle.com/javase/tutorial/figures/java/concepts-bicycleObject.gif "A bicycle modeled as a software object") |

##### [Class](https://docs.oracle.com/javase/tutorial/java/concepts/class.html)

_A class is a blueprint or prototype from which objects are created. This section defines a class that models the state and behavior of a real-world object. It intentionally focuses on the basics, showing how even a simple class can cleanly model state and behavior._

| [AAA](http://www.atnyla.com/library/java/fundamentals-of-object-oriented-programming/basic-concept-of-oop/) | [BBB](http://www.assignmenthelp.net/assignment_help/object-oriented-programming-concepts) |
| :--: | :--: |
| ![class and object](http://www.atnyla.com/library/java/fundamentals-of-object-oriented-programming/basic-concept-of-oop/class-and-object-in-java.PNG) | ![Class and Object](http://www.assignmenthelp.net/assignment_help/images/class-oops.jpg) |

##### [Interface](https://docs.oracle.com/javase/tutorial/java/concepts/interface.html)

An interface is a contract between a class and the outside world. When a class implements an interface, it promises to provide the behavior published by that interface. This section defines a simple interface and explains the necessary changes for any class that implements it.

| Extends Class and Implements Interface together in Java Programming [Hindi](https://www.youtube.com/watch?v=eZFKfhOiLnY) |
| :--: |
| <img alt="Interface" src="https://i.ytimg.com/vi/eZFKfhOiLnY/maxresdefault.jpg" width="400px"> |

>  If you need to inherit properties from more than one source, then Java provides the concept of interfaces. <br />
> Example: JDBC Interface [common to all vendors](https://books.google.co.in/books?id=a4a4PtXjlBsC&pg=PA372&lpg=PA372#v=onepage&q&f=false) `<<Driver>> « MySQLDriver | OracleDriver`


Interfaces are similar to classes. However, they define only the signature of the methods and not their implementations. The methods that are declared in the interface are implemented in the classes.


##### [Encapsulation](https://docs.oracle.com/en/database/oracle/oracle-database/12.2/jjdev/Java-overview.html#GUID-68EE1A7B-1F78-4074-AB76-AF9B2CE878F6)

The process of binding/wrapping  Data members (variable) and Member functions (methods) as a single entity/Unit.

_Encapsulation in Java is a process of wrapping code and data together into a single unit, for example, a capsule which is mixed of several medicines. We can create a fully encapsulated class in Java by making all the data members of the class private._

> Class - Final build, you can extend their features.<br />
> Abstract class - partial build, Some one needs to complete work to use it.<br />
> Interface - It is a `contract`|`agreement`|`Imaginary` build.

##### Abstraction

> Abstraction in Java allows the user to hide non-essential details relevant to user.

![](https://i2.wp.com/www.dineshonjava.com/wp-content/uploads/2017/04/Difference-between-Abstraction-vs-Encapsulation.png?fit=784%2C369&ssl=1)

##### [Inheritance](https://docs.oracle.com/javase/tutorial/java/concepts/inheritance.html)

_Inheritance provides a powerful and natural mechanism for organizing and structuring your software. This section explains how classes inherit state and behavior from their superclasses, and explains how to derive one class from another using the simple syntax provided by the Java programming language._

> Is a Relation - C1 extends C2 <br/>
> Has a Relation - In C2 create C1's object inorder to get access of C1's class members

| Inheritance form [parent to child](https://medium.com/@amcdnl/inheritance-in-angular2-components-206a167fc259) |
| :--: |
| ![Inheritance](https://cdn-images-1.medium.com/max/800/1*HFwFZ2jmmU-cxlQJElD5Pg.png) |


##### [Polymorphism](https://docs.oracle.com/javase/tutorial/java/IandI/polymorphism.html)

The ability of a **`reference variable`** to change the behaviour according to what `object instance` it is holding.
<br />
The `@overriden` methods behaves differently on different objcet calls.

> Polymorphism allows you define one `interface` and have multiple `implementtations`.

There are two types of Polymorphism in Java

1. Compile time polymorphism (Static binding) – Method overloading
2. Runtime polymorphism (Dynamic binding) – Method overriding

> [Method Overloading and Overriding](https://github.com/Yash-777/LearnJava/wiki/Method-Overloading-and-Overriding)

##### [Package](https://docs.oracle.com/javase/tutorial/java/concepts/package.html)
<br />
A package is a namespace for organizing classes and interfaces in a logical manner. Placing your code into packages makes large software projects easier to manage. This section explains why this is useful, and introduces you to the Application Programming Interface (API) provided by the Java platform.

> [**Java Language Specification**](https://docs.oracle.com/javase/specs/)

Application Programming Interface <br />
 * Real-world objects contain state and behavior. A software object's state is stored in fields, behavior is exposed through methods.
 * Hiding internal data from the outside world, and accessing it only through publicly exposed methods is known as data encapsulation.
 * A blueprint for a software object is called a class.
 * Common behavior can be defined in a superclass and inherited into a subclass using the extends keyword.
 * A collection of methods with no implementation is called an interface.
 * A namespace that organizes classes and interfaces by functionality is called a package.


----

 * [Classes and Objects](https://docs.oracle.com/javase/tutorial/java/javaOO/index.html)
 * [PATH and CLASSPATH](https://docs.oracle.com/javase/tutorial/essential/environment/paths.html)
 * [**JDK 8 and JRE 8 Installation Start Here**](https://docs.oracle.com/javase/8/docs/technotes/guides/install/install_overview.html)
 * [Process, Thread, Program](https://github.com/Yash-777/LearnJava/wiki/Process,-Thread,-Program)

Java Platform Overview https://docs.oracle.com/javase/8/docs/technotes/guides/