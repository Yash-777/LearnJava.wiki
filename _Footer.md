[**OpenJDK Downloads**](https://www.openlogic.com/openjdk-downloads?field_java_parent_version_target_id=807&field_operating_system_target_id=436&field_architecture_target_id=391&field_java_package_target_id=396) : In a class-based object-oriented language, in general, state is carried by instances, methods are carried by classes, and inheritance is only of structure and behavior. [Basic](https://github.com/Yash-777/LearnJava/wiki/Java-Programming-Language-Basics), [Refactoring Techniques](https://refactoring.guru/refactoring/techniques)

**Method signature**: It consists of method name and parameter list (number/type/order of the parameters). `methodName(parametersList y)`. An instance method in a subclass with the same `signature` and `return type` as an instance method in the super-class overrides the super-class's method.

```java
Java OOP concepts
Class  - Collection of a common features of a group of object [static/instance Fields, blocks and Methods]
Object - Instance of a class (instance fields)
Abstraction - Process of hiding complex info and providing required info like API, Marker Interfaces ...
Encapsulation(Security) - Class Binding up with data members(fields) and member functions.
Inheritance  (Reusability by placing common code in single class)
 1. Multilevel - {A -> B -> C} 2. Multiple - Diamond problem {A <- (B) -> C} [Java not supports] 3. Cyclic {A <-> B} [Java not supports]
 * Is-A   Relation - Class A extends B
 * Hash-A Relation - Class A { B obj = new B(); } - (Composition/Aggregation)
Polymorphism (Flexibility) 1. Compile-Time Overloading    2. Runtime Overriding  [Greek - "many forms"]


int[] arr = {1,2,3}; int arrLength = arr.length;   // Fixed length of sequential blocks to hold same data type
String str = "Yash"; int strLength = str.length(); // Immutable Object value can't be changed.

List<?> collections = new ArrayList<String>(); int collectionGroupSize = collections.size();
Map<?, ?> mapEntry = new HashMap<String, String>();
Set<?> keySet = mapEntry.keySet(); // Set of Key's
Set<?> entrySet = mapEntry.entrySet(); // Set of Entries [Key, Value]

// Immutable Objects once created they can't be modified. final class Integer/String/Employee
Integer val = Integer.valueOf("100"); String str2 = String.valueOf(100); // Immutable classes
final class Employee { // All Wrapper classes, java.util.UUID, java.io.File ...
    private final String empName; // Field as Final(values can be assigned only once) Only getter functions.
    public Employee(String name) { this.empName = name; }
}		
```
Native Java Code for [`Hashtable.h`](http://hg.openjdk.java.net/jdk7/jdk7/jdk/file/9b8c96f96a0f/src/windows/native/sun/windows/Hashtable.h), [`Hashtable.cpp`](http://hg.openjdk.java.net/jdk7/jdk7/jdk/file/9b8c96f96a0f/src/windows/native/sun/windows/Hashtable.cpp)
[`SQL API`](http://hg.openjdk.java.net/jdk7/jdk7/jdk/file/tip/src/share/classes/java/sql).

---

> You can check your current JDK and JRE versions on your command prompt respectively,

 * JDK `javac -version [C:\Program Files\Java\jdk1.8.0_121\bin]` o/p: `javac 1.8.0_121`
 * JRE [`java -version`](https://docs.oracle.com/goldengate/1212/gg-winux/GDRAD/java.htm#BGBFHBEA) `[C:\Program Files\Java\jdk1.8.0_121\bin]` o/P: `java version "1.8.0_102"`

**JAVA_HOME** - Must be set to JDK otherwise maven projects leads to compilation error. `[ERROR] No compiler is provided in this environment. Perhaps you are running on a JRE rather than a JDK?` [`C:\Softwares\OpenJDK\`](http://sourceforge.net/projects/openjdkportable/), [`7-zip`](https://portableapps.com/apps/utilities/7-zip_portable)

> Fatal error compiling: invalid target release: JRE and JDK must be of same version `1.8.0.XXX`

---

> [Disable TLS 1.0 and 1.1](https://www.oracle.com/java/technologies/javase/8all-relnotes.html)<sup>`security-libs/javax.net.ssl`</sup>: TLS 1.0 and 1.1 are versions of the TLS protocol that are no longer considered secure and have been superseded by more secure and modern versions (TLS 1.2 and 1.3).
