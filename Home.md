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