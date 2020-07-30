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

----


Accounts:

> <img alt="" width="100px" src="https://img-prod-cms-rt-microsoft-com.akamaized.net/cms/api/am/imageFileData/RE1Mu3b?ver=5c31"> [Account](https://account.microsoft.com/profile/)

> PrimeFaces User Interface. PrimeNG is a collection of rich [UI components for Angular](https://www.primefaces.org/primeng/#/) ![](https://upload.wikimedia.org/wikipedia/commons/thumb/f/f8/Pf-logo.png/300px-Pf-logo.png).

---

Online HTML page editors using css, javascript and HTML elements.

>  <img width="45px" height="30px" src="https://upload.wikimedia.org/wikipedia/commons/thumb/f/f9/Jsfiddle-logo.png/100px-Jsfiddle-logo.png"> JSFiddle « [Yashwanth M's public fiddles](https://jsfiddle.net/user/_Sam/fiddles/)
> 
> <img width="140px" height="30px" src="https://upload.wikimedia.org/wikipedia/commons/thumb/9/93/Black-Large.png/300px-Black-Large.png">: A Playground for the Web. [**`My Pens`**](https://codepen.io/Yash777/)
>
> 
  * [**`My Plunks - plnkr.co`**](http://plnkr.co/users/Yash-777)

---

Online UML Diagram Tool:

> <img height="45px" src="https://about.draw.io/wp-content/uploads/2017/07/drawio_logo_50px.png"> [Untitled Diagram](https://www.draw.io/). UML [sample for editing](http://jgraph.github.io/drawio-webdav/self-editing-embed.html) form github.

----

<img height="25px" src="https://www.diffchecker.com/static/images/logo-v3.png"> Diff Checker <img height="50px" src="https://www.diffchecker.com/static/images/text@2x.png"> is an online diff tool to compare text differences between two text files.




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