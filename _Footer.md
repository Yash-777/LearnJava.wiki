In a class-based object-oriented language, in general, state is carried by instances, methods are carried by classes, and inheritance is only of structure and behavior.

**Method signature**: It consists of method name and parameter list (number of parameters, type of the parameters and order of the parameters). `methodName(parametersList y)`. An instance method in a subclass with the same `signature` and `return type` as an instance method in the super-class overrides the super-class's method.

Native Java Code for [`Hashtable.h`](http://hg.openjdk.java.net/jdk7/jdk7/jdk/file/9b8c96f96a0f/src/windows/native/sun/windows/Hashtable.h), [`Hashtable.cpp`](http://hg.openjdk.java.net/jdk7/jdk7/jdk/file/9b8c96f96a0f/src/windows/native/sun/windows/Hashtable.cpp)
[`SQL API`](http://hg.openjdk.java.net/jdk7/jdk7/jdk/file/tip/src/share/classes/java/sql).

> You can check your current JDK and JRE versions on your command prompt respectively,

 * JDK `javac -version [C:\Program Files\Java\jdk1.8.0_121\bin]` o/p: `javac 1.8.0_121`
 * JRE [`java -version`](https://docs.oracle.com/goldengate/1212/gg-winux/GDRAD/java.htm#BGBFHBEA) `[C:\Program Files\Java\jdk1.8.0_121\bin]` o/P: `java version "1.8.0_102"`

**JAVA_HOME** - Must be set to JDK otherwise maven projects leads to compilation error. `[ERROR] No compiler is provided in this environment. Perhaps you are running on a JRE rather than a JDK?` [`C:\Softwares\OpenJDK\`](http://sourceforge.net/projects/openjdkportable/), [`7-zip`](https://portableapps.com/apps/utilities/7-zip_portable)

> Fatal error compiling: invalid target release: JRE and JDK must be of same version `1.8.0.XXX`