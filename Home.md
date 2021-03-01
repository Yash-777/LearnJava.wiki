---

 * Java [jre-8](https://www.oracle.com/java/technologies/javase-jre8-downloads.html)
 * Notepad++ [Portable (zip) | GPG Signature] <sup>[ZIP downloads](https://notepad-plus-plus.org/downloads/)</sup>
 * [Oracle SQL Developer](https://www.oracle.com/tools/downloads/sqldev-v192-downloads.html)


> <img src="https://winscp-static-746341.c.cdn77.org/assets/images/logos/logo.png?v=6530" width="55" height="54" alt=""> [WinSCP-5](https://winscp.net/download/WinSCP-5.17.10-Setup.exe) and [PuTTY](https://www.putty.org/)<sup>[Zip files](https://the.earth.li/~sgtatham/putty/0.74/)</sup>

WinSCP is a popular SFTP client and FTP client for Microsoft Windows!, [Configuration Storage Import/Export](https://winscp.net/eng/docs/config#import) `WinSCP.ini`.

PuTTY is a free (MIT-licensed) Windows Telnet and SSH client. [PuTTY Session Configuration](https://winscp.net/eng/docs/integration_putty#:~:text=If%20WinSCP%20cannot%20find%20the,(if%20known)%20to%20PuTTY.). `Tools > Preferences... > Integration - Applications > ...`

The [Applications Integration Page](https://winscp.net/eng/docs/ui_pref_integration_app) (Preferences Dialog)

![](https://winscp-static-746341.c.cdn77.org/data/media/screenshots/pref_integration_app.png?v=6593)

---

> [TortoiseSVN](https://tortoisesvn.net/)

TortoiseSVN is a really easy to use `Revision control / version control / source control` software for Windows. It is based on Apache™ Subversion (SVN)®; TortoiseSVN provides a nice and easy user interface for Subversion.

-----

 * [Native Memory Tracking](https://docs.oracle.com/javase/8/docs/technotes/guides/troubleshoot/tooldescr007.html)
 * [native heap memory and java heap memory](https://developer.ibm.com/answers/questions/235834/what-is-the-difference-between-native-heap-memory/)
 * [off-heap, native heap, direct memory and native memory](https://stackoverflow.com/a/30622973/5081877)

**Native memory** means the memory area outside normal JVM heap, but still within the total user space memory spared by OS for JVM process (for example on 32-bit Windows it is by default 2 GB). This space is reserved by JVM to store some internal data, such as Permanent Generation / Method Area etc.

**Direct memory** means you use native memory by means of java.nio.DirectByteBuffer.

**Native heap** means you use native memory by means of unsafe.allocateMemory or simply do a malloc in your JNI code.

**Off-heap** is the same as native memory.

> File Upload


```
java.nio « Since: 1.4
    BufferOverflowException extends RuntimeException
    BufferUnderflowException extends RuntimeException
```



----

Class loading Example:
```java
class AAA {
    static {
        System.out.println("Static A");
    }
    {
        System.out.println("Instance A");
    }
    AAA() { // Default Call to super(); Constructor
        System.out.println("Instance Constructor A");
    }
    void fun1() {
        System.out.println("A fun");
    }
}
class BBB extends AAA {
    static {
        System.out.println("Static B");
    }
    {
        System.out.println("Instance B");
    }
    BBB() { // Default Call to super(); Constructor
        System.out.println("Instance Constructor B");
    }
    @Override
    void fun1() {
        System.out.println("B fun");
    }
}
class Test {
    public static void main(String[] args) {
        AAA a = new BBB();
        a.fun1();
    }
}
/*
Static A
Static B
Instance A
Instance Constructor A
Instance B
Instance Constructor B
B fun
*/
```

---

Complete J2EE Notes:

* Sumanth PDF [view](https://drive.google.com/file/d/0B9Hfsw7erbeNbW1hR1RYUTFieFhPRkpfT1Iza0laYkMzUkU0/view) - [Download](https://doc-10-7s-docs.googleusercontent.com/docs/securesc/ha0ro937gcuc7l7deffksulhg5h7mbp1/7pcqan3mtju9bu7sdhcm3sdubkq691en/1484200800000/09945638264779736904/*/0B9Hfsw7erbeNbW1hR1RYUTFieFhPRkpfT1Iza0laYkMzUkU0?e=download)
* [Core Java Basics](https://docs.google.com/file/d/0B1OcdTnirKRDRUdvemdMRDY0N1k/edit)
* [Advanced Java](https://docs.google.com/file/d/0B1OcdTnirKRDUjlocmxnMUZwaWM/edit)
* [Jdbc ,Servlets](https://docs.google.com/file/d/0B1OcdTnirKRDRl85eWxyX1p4d3c/edit)
* [JSP's](https://docs.google.com/file/d/0B1OcdTnirKRDUHZab2JTNXoxWUE/edit)
* [Oracle](https://docs.google.com/file/d/0B1OcdTnirKRDTWFNVlI4OWQyb3M/edit)
* [Hibernate](https://docs.google.com/file/d/0B1OcdTnirKRDbHpXLVJ1ZklaYW8/edit)
* [Running Notes](https://docs.google.com/file/d/0B7aPWtJ0kblUTnhYU3dfdXlVMWM/edit)

[`site`](http://javadustbin.blogspot.in/2013/08/all-java-documents-download.html)


-----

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

Accounts:

> <img alt="" width="100px" src="https://img-prod-cms-rt-microsoft-com.akamaized.net/cms/api/am/imageFileData/RE1Mu3b?ver=5c31"> [Account](https://account.microsoft.com/profile/)

> PrimeFaces User Interface. PrimeNG is a collection of rich [UI components for Angular](https://www.primefaces.org/primeng/#/) ![](https://upload.wikimedia.org/wikipedia/commons/thumb/f/f8/Pf-logo.png/300px-Pf-logo.png).

---

Online HTML page editors using css, javascript and HTML elements.

  * [**`My Public fiddles - jsfiddle.net`**](https://jsfiddle.net/user/_Sam/fiddles/) : <img width="45px" height="30px" src="https://upload.wikimedia.org/wikipedia/commons/thumb/f/f9/Jsfiddle-logo.png/100px-Jsfiddle-logo.png">
  * [**`My Plunks - plnkr.co`**](http://plnkr.co/users/Yash-777)
  * [**`My Pens - codepen.io`**](https://codepen.io/Yash777/) : <img width="140px" height="30px" src="https://upload.wikimedia.org/wikipedia/commons/thumb/9/93/Black-Large.png/300px-Black-Large.png">: A Playground for the Web.



---

Online UML Diagram Tool:

> <img height="45px" src="https://about.draw.io/wp-content/uploads/2017/07/drawio_logo_50px.png"> [Untitled Diagram](https://www.draw.io/). UML [sample for editing](http://jgraph.github.io/drawio-webdav/self-editing-embed.html) form github.

----

#### Text Compare

Check text uniqueness, compare two texts and show the difference between them in user-friendly view.

 * <img height="25px" src="https://copyleaks.com/assets/images/desktop/square-logo.svg"> [**CopyLeaks**](https://copyleaks.com/text-compar)
<br />You can now compare two text documents by using the online text compare application. The content that you want to compare can be in different formats, and you get to see the highlighted difference in results within seconds. Now you can know what exactly has been poorly paraphrased, or worse copied between two texts. With our text comparison tool, you can easily check for similarities between two different files.

 * [Text Compare!](https://text-compare.com/)<br />Text Compare! is an online diff tool that can find the difference between two text documents. Just paste and compare.
 * <img height="25px" src="https://www.diffchecker.com/static/images/logo-v3.png"> Diff Checker <img height="30px" src="https://www.diffchecker.com/static/images/text@2x.png"> is an online diff tool to compare text differences between two text files.


#### XML, JSON, SQL, HTML Formatter and Validators online:

 * [FreeFormatter.com](https://www.freeformatter.com/xml-formatter.html) formatter with 2,3,4 spaces on Indentation levels.
 * ![](https://www.liquid-technologies.com/Content/images/liquid-logo.png) [liquid-technologies](https://www.liquid-technologies.com/online-xml-validator) Online XML, JSON Validator (Well formed)

---

<img height="65px" src="https://www.inetsoftware.de/_media/teaser-files/pdfc/pdfc-7/pdfc-website-teaser_01.jpg?w=850&amp;h=187&amp;tok=ba1692">

`I-net Crystal-Clear Reports`<sup>[]()</sup> (formerly known as i-net Crystal-Clear) is a Java-based cross-platform reporting application providing a report designer and a server component to create reports in numerous output formats like PDF, HTML, PS, RTF, XLS, TXT, CSV, SVG, XML, as well as being viewable in a Java applet or Swing component.

[PDF Content Comparer](https://www.inetsoftware.de/products/pdf-content-comparer) _Intuitive, intelligent comparison of your PDFs._ <sup>_test_ [_online comparison_](https://www.inetsoftware.de/products/pdf-content-comparer/compare-online), _Priceless Tesla_ [_`online`_](https://pdfc.inetsoftware.de/comparison/), [_`offline gui`_](https://download.inetsoftware.de/pdfc-gui-5.0.320.msi) [licenseagreement](https://www.inetsoftware.de/download/licenseagreement)</sup>

Your PDFs contain actual content, not just text or images. i-net PDFC intelligently compares the content in your files. Any differences are shown in a visually gorgeous display, akin to holding up two pieces of paper to the light.


<img height="30px" src="https://www.diffnow.com/images/diffnow.png" >, a free online file comparison tool.

DiffNow(TM) lets you compare text files, documents, binary files, and archives up to 2048KB in size. You can either upload the files you wish to compare or enter their URLs.

> How To [Do Almost Anything with PDF](https://www.pdfconverter.com/resources/pdftips/)

----


 * [7-Zip](https://www.7-zip.org/) <img width="110" height="63" src="https://www.7-zip.org/7ziplogo.png" alt="7-Zip" border="0">
 * [Beyond Compare](https://www.scootersoftware.com/download.php)



----

> <img src="https://www.onlinedoctranslator.com/resources/img/logo-icons.svg" alt="" width="28px" height="28px"> [DocTranslator](https://www.onlinedoctranslator.com/en/)

----

#### JAVA OBFUSCATOR - By Reverse-engineer we can get source of `bytecode` to avoid we go for `Obfuscator`

Java bytecode obfuscator and shrinker that improves your software deployment by prohibiting unwanted access to your source code and drastically shrinking the processed Jar files at the same time.

> [Protect Your Java Code — Through Obfuscators And Beyond](https://www.excelsior-usa.com/articles/java-obfuscators.html)

 * Name Obfuscation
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

-----