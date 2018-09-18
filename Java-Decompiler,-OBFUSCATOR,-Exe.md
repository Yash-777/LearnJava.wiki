Jar, Zip file Actions:
  * [**`Jarcomp`**](https://www.activityworkshop.net/software/jarcomp/index.html)
> Jarcomp is a comparison tool for Jar files and Zip files. It's free and cross-platform.

> If you have two jar files or two zip files, it will show you what the differences are in the contents. It shows which files have been added, which have been removed, and which are present in both archives. If a file is found in both, it will tell you whether the file has grown bigger or been reduced in size, or if it's the same size in both. If it's the same size, an md5 checksum can be made for both files to see whether they're really the same contents or just the same size.

> It can be useful to compare different versions of the same archive, for example to check that no files were accidentally added or forgotten, and that all the changes to the files are the ones intended.

> Screenshot from a Linux system showing
a comparison of two jars

> ![comparison of two jars](https://www.activityworkshop.net/software/jarcomp/jarcomp_screenshot2.png)

---

#### [**`Java Decompiler`**](http://jd.benow.ca/#jd-gui)
 *  [**`JD-GUI`**](https://github.com/java-decompiler/jd-gui), a standalone graphical utility that displays Java sources from CLASS files.

> ![Java Decompiler](http://jd.benow.ca/img/screenshot17.png)

 * [**`Luyten`**](https://deathmarine.github.io/Luyten/) « An Open Source Java Decompiler Gui

<img src="https://camo.githubusercontent.com/ee810f18540a53b9226ea6281eea8bcccbbbd76d/68747470733a2f2f692e696d6775722e636f6d2f706863353957362e706e67" width="600px">

----

#### JAVA OBFUSCATOR - By Reverse-engineer we can get source of `bytecode` to avoid we go for `Obfuscator`

Java bytecode obfuscator and shrinker that improves your software deployment by prohibiting unwanted access to your source code and drastically shrinking the processed Jar files at the same time.

> [Protect Your Java Code — Through Obfuscators And Beyond](https://www.excelsior-usa.com/articles/java-obfuscators.html)

 * Name Obfuscation
<br />
Name obfuscation is the process of replacing the identifiers you have carefully chosen to your company's coding standards, such as com.mycompany.TradeSystem.Security.checkFingerprint(), with meaningless sequences of characters, e.g. a.a0(). (Of course, a name obfuscator must process the entire application to ensure consistency of name changes across all classes and jars.)


An Internet search for "Java obfuscator" would return way too many results. For your convenience, I have reduced the list to a handful of actively maintained products, both commercial and free.

| Product | License | Price |
| :--: | :--: | :--: |
| [yGuard](https://www.yworks.com/products/yguard) | Freeware	| - |
| [Allatori](http://www.allatori.com/) | Proprietary | $ |
| [Dash-O-Pro](https://www.preemptive.com/products/dasho/overview) | Proprietary | $$$? |
| [Stringer](https://jfxstore.com/stringer/) | Proprietary | $ |
| [Zelix Klassmaster](http://www.zelix.com/klassmaster/features.html)	| Proprietary | $ |
| [ProGuard](https://www.guardsquare.com/en/products/proguard) | Open Source | - |

![](https://cdn-preemptive-com.s3.amazonaws.com/images/web/JavaAppHardening.png)

 >  Stack-Post [Best Java obfuscator?](https://stackoverflow.com/q/2537568/5081877)

----

#### Executable file

> How to [Create a Splash Screen](https://docs.oracle.com/javase/tutorial/uiswing/misc/splashscreen.html)

Java Foundation Classes, both Swing and Abstract Windowing Toolkit (AWT), enable a developer to create splash screens in Java technology applications. However, because the main purpose of a splash screen is to provide the user with feedback about the application's startup, the delay between the application's startup and the moment when the splash screen pops up should be minimal. Before the splash screen can pop up, the application has to load and initialize the Java™ Virtual Machine (JVM), AWT, Swing, and sometimes application-dependent libraries as well. The resulting delay of several seconds has made the use of a Java™ technology-based splash screen less than desirable.

![](https://docs.oracle.com/javase/tutorial/uiswing/examples/misc/SplashDemoProject/src/misc/images/splash.gif)

Try this: 
 1) Compile the [SplashDemo.java](https://docs.oracle.com/javase/tutorial/uiswing/examples/misc/SplashDemoProject/src/misc/SplashDemo.java) file.
 2) Save the [splash.gif](https://docs.oracle.com/javase/tutorial/uiswing/examples/misc/SplashDemoProject/src/misc/images/splash.gif) image in the images directory.
 3) Prepare the splashmanifest.mf file as follows:
       ```mf
	Manifest-Version: 1.0
	Main-Class: SplashDemo
	SplashScreen-Image: images/splash.gif
	```
 4) Create a JAR file using the following command:

    ```sh
    jar cmf splashmanifest.mf splashDemo.jar SplashDemo*.class images/splash.gif
    ```
    _For more information about JAR files, see [Using JAR Files](https://docs.oracle.com/javase/tutorial/deployment/jar/basicsindex.html) in the [Packaging Programs in JAR Files](https://docs.oracle.com/javase/tutorial/deployment/jar/index.html) page._

 5) Run the application:

    ```sh
    java -jar splashDemo.jar
    ```
 6) Wait until the splash screen has been completly displayed.
 7) The application window appears. To close the window choose File|Exit from the pop-up menu or click the X.

> [WarO_Groovy](https://github.com/peidevs/WarO_Groovy)
> 
> Groovy: How to convert [.groovy to .exe](https://stackoverflow.com/a/19248173/5081877)
> <br />
> Create a [Groovy executable JAR with Gradle](https://stackoverflow.com/a/9749869/5081877)