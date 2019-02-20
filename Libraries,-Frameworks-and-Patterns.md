Frameworks are concerned with specific application domain 

A design pattern is a type of pattern and is more like a concept, whereas a framework is something already coded to be used repetitively.

---

#### Library <sup>[wiki](https://en.wikipedia.org/wiki/Library_(computing))</sup>

A library is also a collection of implementations of behavior, written in terms of a language, that has a well-defined interface by which the behavior is invoked. For instance, people who want to write a higher level program can use a library to make system calls instead of implementing those system calls over and over again.

<img src="https://upload.wikimedia.org/wikipedia/commons/thumb/d/df/Ogg_vorbis_libs_and_application_dia.svg/1280px-Ogg_vorbis_libs_and_application_dia.svg.png" width="800" height="350">

User will call the library funciton and make use of it. Where as if you are using framework then you use JdbcTemplate class which is provide. But that JdbcTemplate function calls library funcitons and completes the work.

Java - DataBase

> SQL with params - RowMapper - Map rocords with pojo class.

> jt.update(emp); - pojo class (sql with params taking from pojo calss and mapp records with pojo class)

---

#### Software Framework <sup>[wiki](https://en.wikipedia.org/wiki/Software_framework)</sup>

Design patterns are the architectural building blocks of frameworks. They help make frameworks extendable and reusable. Frameworks usually contain implementations of many cooperating design patterns. <sup>[Stack Post](https://stackoverflow.com/a/15600924/5081877)</sup>

> **inversion of control**: In a framework, unlike in libraries or in standard user applications, the overall program's flow of control is not dictated by the caller, but by the framework.

![](https://i.stack.imgur.com/DqCkT.png)

> Applciation Design and Development Framework:

Spring, Hybernate, Swings, Collections ...

> Applciation Testing Framework:

JUnit, TestNG, Selenium

---

#### Software Design Patterns <sup>[wiki](https://en.wikipedia.org/wiki/Software_design_pattern)</sup>

> Factory Design Pattern

SingleTon Design Pattern: Providing single instance of a klass.

Bean Factory Design Pattern: Providing new instance form that klass funciton.

> **Architectural Design Pattern** <sup>[wiki](https://en.wikipedia.org/wiki/Architectural_pattern)</sup>

MVC Pattern<sup>[wiki](https://en.wikipedia.org/wiki/Model%E2%80%93view%E2%80%93controller)</sup> stands for Model-View-Controller Pattern. This pattern is used to separate application's concerns inorder to make code reuse and parallel development.

 * Model - The model is the central component of the pattern with the pure application data. Model represents an object or JAVA POJO carrying data.
 * A view can be any output representation of information. The View presents the model’s data to the user. View represents the visualization of the data that model contains.
 * Controller - Controller acts on both model and view. It controls the data flow into model object and updates the view whenever data changes. It keeps view and model separate.
 
 <img src="https://upload.wikimedia.org/wikipedia/commons/thumb/a/a0/MVC-Process.svg/500px-MVC-Process.svg.png" width="397" height="437">

---

#### Architectures

 * [Multipart FileUpload Architecture](https://github.com/Yash-777/LearnJava/wiki/Multipart-FileUpload) using [Spring Rest API](https://github.com/Yash-777/SpringBootApp/wiki/Multipart-File-Upload---Download-Rest-API)
 * [JVM Architecture](https://github.com/Yash-777/LearnJava/wiki/JVM-Architecture,-Memory-Areas)
 * Monolithic vs Microservice Architecture <sup>[video](https://www.youtube.com/watch?v=RJkn9VHM7lc)</sup>
 * [Model-View-Controller Architecture](https://github.com/Yash-777/SteamingServlet/wiki/Web-Servlet-Specification#model-view-controller-mvc-architecture) - [`MVC`](https://github.com/Yash-777/AngularSpringProject/wiki/MVC-Architecture)
