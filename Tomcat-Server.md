_[Memory management](https://docs.oracle.com/cd/E13150_01/jrockit_jvm/jrockit/geninfo/diagnos/memman.html) is all about allocation of objects. Java objects reside in an area called the heap. The heap is created when the JVM starts up and may increase or decrease in size while the application runs. the initial heap size, is allocated during JVM initialization. The heap size has an impact on the JVM’s performance, and thus also on the Java application’s performance._

_When the heap becomes full, garbage is collected. During the garbage collection objects that are no longer used are cleared, thus making space for new objects._

_[**Default Heap Size**](https://docs.oracle.com/javase/8/docs/technotes/guides/vm/gctuning/parallel.html#default_heap_size): Unless the initial and maximum heap sizes are specified on the command line, they are calculated based on the amount of memory on the machine._

_For example, if your computer has 128 MB of physical memory, then the maximum heap size is 64 MB, and greater than or equal to 1 GB of physical memory results in a maximum heap size of 256 MB. You can use g or G for GB, m or M for MB, k or K for KB._
```bat
java -Xms:1g -Xmx:1g MyApplication
```
This starts up the JVM with a heap size fixed to 1 GB.

_If necessary, adjust the heap size to improve performance by [**Selecting a Collector**](https://docs.oracle.com/javase/8/docs/technotes/guides/vm/gctuning/collectors.html):_

Java Virtual Machine [-XX Options](http://www.oracle.com/technetwork/java/javase/tech/vmoptions-jsp-140102.html#G1Options)

[Examples](https://www.ibm.com/developerworks/library/j-5things11/):
```java
-XX:+HeapDumpOnOutOfMemoryError
-XX:+DisableExplicitGC
```
* _If the application has a small data set (up to approximately 100 MB), then select the serial collector with the option `-XX:+UseSerialGC`._

* _If the application will be run on a single processor and there are no pause time requirements, then let the VM select the collector, or select the serial collector with the option `-XX:+UseSerialGC`._

* _If (a) peak application performance is the first priority and (b) there are no pause time requirements or pauses of 1 second or longer are acceptable, then let the VM select the collector, or select the [parallel collector](https://docs.oracle.com/javase/8/docs/technotes/guides/vm/gctuning/parallel.html#parallel_collector_excessive_gc) with `-XX:+UseParallelGC`._

![parallel collector](https://docs.oracle.com/javase/8/docs/technotes/guides/vm/gctuning/img/jsgct_dt_002_armgnt_gn_pl.png)

* _If response time is more important than overall throughput and garbage collection pauses must be kept shorter than approximately 1 second, then select the concurrent collector with `-XX:+UseConcMarkSweepGC` or `-XX:+UseG1GC`._

**[Permgen space](https://plumbr.eu/outofmemoryerror/permgen-space) and [Metaspace](https://plumbr.eu/outofmemoryerror/metaspace)**

_The java.lang.OutOfMemoryError: PermGen space message indicates that the Permanent Generation’s area in memory is exhausted._
![Permgen space](https://plumbr.eu/wp-content/uploads/2014/04/java.lang_.outofmemoryerror-permgen-space.png)

_The java.lang.OutOfMemoryError: Metaspace message indicates that the Metaspace area in memory is exhausted._
![Metaspace](https://plumbr.eu/wp-content/uploads/2014/05/OOM-example-metaspace.png)

```bat
java -XX:MaxPermSize=512m -XX:MaxMetaspaceSize=512m

Tomcat:
set JAVA_OPTS=%JAVA_OPTS% -Xms512m -Xmx1g -XX:+UseParallelOldGC -XX:MaxMetaspaceSize=512m -XX:PermSize=128m -XX:MaxPermSize=512m
```

![JVM Heap](http://cdn.crunchify.com/wp-content/uploads/2012/11/Java-JVM-Tuning-Crunchify-Tips.png)
```java
Java HotSpot(TM) Client VM warning: ignoring option PermSize=128m; support was removed in 8.0
Java HotSpot(TM) Client VM warning: ignoring option MaxPermSize=512m; support was removed in 8.0
```

###Increasing JVM Heap size to a Tomcat Instance(Catalina Daemon) for serving different Applications on Same PORT:

_To increase [java heap size](http://crunchify.com/jvm-tuning-heapsize-stacksize-garbage-collection-fundamental/) in Tomcat :_

_Stop Tomcat server, set environment variable CATALINA_OPTS, and then restart Tomcat. In catalina.bat or catallina.sh, you may have noticed CATALINA_OPTS, JAVA_OPTS, or both can be used to specify Tomcat JVM options._
* _CATALINA_OPTS is specific for Tomcat servlet container_
```bat
	set CATALINA_OPTS=-Xms512m -Xmx512m  (Windows, no "" around the value)
	export CATALINA_OPTS="-Xms512m -Xmx512m"  (ksh/bash, "" around the value)
	setenv CATALINA_OPTS "-Xms512m -Xmx512m"  (tcsh/csh, "" around the value)
```
* _JAVA_OPTS may be used by other java applications (e.g., JBoss)_
```bat
	$JBOSS_HOME/bin/run.conf « JAVA_OPTS="-server -Xms128m -Xmx128m"
```

_java.lang.**OutOfMemoryError**:The parallel collector throws an OutOfMemoryError if too much time is being spent in garbage collection (GC): If more than 98% of the total time is spent in garbage collection and less than 2% of the heap is recovered, then an OutOfMemoryError is thrown._
* Large Applications	« Check why it consumes that much memory
* After Several Requests	« then you could have a memory leak - where objects are not being reclaimed by the garbage collector, use [jprofiler](http://www.ej-technologies.com/products/jprofiler/overview.html)

_I prefer to use [CATALINA_OPTS](http://javahowto.blogspot.in/2006/06/6-common-errors-in-setting-java-heap.html). Either you can change in catalina.bat/catalina.sh, but its recommended to **maintain in new file** setenv.bat/setenv.sh as per CATALINA Server._

**NOTE:** _If you know how much heap your application needs to work well, you can set -Xms and -Xmx to the same value. If not, the JVM will start by using the initial heap size and will then grow the Java heap until it finds a balance between heap usage and performance. Examples are heap size, GC logging, JMX ports etc_

```bat
rem   Do not set the variables in this script. Instead put them into a script
rem   setenv.bat in CATALINA_BASE/bin to keep your customizations separate.
```

**Tomcat [main class](http://grepcode.com/file/repo1.maven.org/maven2/org.apache.tomcat/tomcat-catalina/7.0.0/org/apache/catalina/startup/Bootstrap.java#Bootstrap.main%28java.lang.String%5B%5D%29) which accepts [command line arguments](http://www.ibm.com/support/knowledgecenter/SSYKE2_8.0.0/com.ibm.java.lnx.80.doc/diag/appendixes/cmdline/commands_gc.html) like -Xmx, -Xms, -Xmn, -XX:PermSize ...**

_Setting the Heap Size [**Command line options**](https://docs.oracle.com/cd/E13150_01/jrockit_jvm/jrockit/geninfo/diagnos/memman.html): `-Xms:<min size> -Xmx:<max size>`_
_catalina.bat « Windows_
```bat
	rem Tomcat server main class
	set MAINCLASS=org.apache.catalina.startup.Bootstrap

	rem Get standard environment variables
	if exist "%CATALINA_HOME%\bin\setenv.bat" call "%CATALINA_HOME%\bin\setenv.bat"


	if "%TITLE%" == "" set TITLE=MyLocalTomcat
	set _EXECJAVA=start "%TITLE%" %_RUNJAVA%
```
_catalina.sh «  Linux/Mac/Ubuntu_
```bat
export CATALINA_OPTS="-Xms512M -Xmx1024M"
```	
	
setenv.bat - To increase tomcat's heap size to `1024MB` & add environmental variables path.
```bat
rem   Their should be no spaces in between property and its value. Ex: property=value

rem  -XX:PermSize It’s used to set size for Permanent Generation. It is where class files are kept.

rem CATALINA_OPTS   (Optional) Java runtime options used when the "start", "run" or "debug" command is executed.
rem Include here and not in JAVA_OPTS all options, that should only be used by Tomcat itself,
rem Examples are heap size, GC logging, JMX ports etc.
set CATALINA_OPTS = "$CATALINA_OPTS -server -Xms256m -Xmx1024m"
		  ="-Xms512m -Xmx1024m"
		  =-server -Xmx1024m -Xmx1024m -XX:PermSize=512m -XX:MaxPermSize=512m
rem JAVA_OPTS (Optional) Java runtime options used when any command is executed.Most options should go into CATALINA_OPTS.						
set JAVA_OPTS	=%JAVA_OPTS% -Xms256m -Xmx1100m -XX:+UseParallelOldGC -XX:PermSize=128m -XX:MaxPermSize=512m
		="-Djava.awt.headless=true -Xmx1280m -XX:+UseConcMarkSweepGC"
						
rem TITLE  (Optional) Specify the title of Tomcat window. The default TITLE is Tomcat if it's not specified.
set TITLE = LocalTomcat
	

REM Using CATALINA_BASE:   "D:\Yashwanth\Apache\apache-tomcat-7.0.37"
REM Using CATALINA_HOME:   "D:\Yashwanth\Apache\apache-tomcat-7.0.37"
REM Using CATALINA_TMPDIR: "D:\Yashwanth\Apache\apache-tomcat-7.0.37\temp"
REM Using JRE_HOME:        "C:\Program Files\Java\jdk1.6.0_45\jre"
REM Using CLASSPATH:       "D:\Yashwanth\Apache\apache-tomcat-7.0.37\bin\bootstrap.jar;D:\Yashwanth\Apache\apache-tomcat-7.0.37\bin\tomcat-juli.jar"
set CATALINA_HOME = "D:\Yashwanth\Apache\apache-tomcat-7.0.37"

set "JRE_HOME=%ProgramFiles%\Java\jdk1.6.0_45\jre"
set "JAVA_HOME=%ProgramFiles%\Java\jdk1.6.0_45"

rem setenv.sh
    export CATALINA_OPTS = "$CATALINA_OPTS -server -Xms512m -Xmx8192m -XX:MaxPermSize=256m"
```	

_From Windows « Advanced System Parameters « Environment Variables_
```bat
KEY: CATALINA_OPTS
Val:  -Xms512m -Xmx1024m
```
### Eclipse to increase java heap size:

_eclipse-home/eclipse.ini to be something like the following and restart Eclipse._
```bat
-vmargs
-Xms64m
-Xmx256m
```
