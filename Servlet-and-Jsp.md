

Model-View-Controller (MVC) architecture. « http://docs.oracle.com/javaee/1.4/tutorial/doc/JSPIntro3.html#wp75556

Java Servlet Technology « http://docs.oracle.com/javaee/5/tutorial/doc/bnafd.

    Servlet « http://docs.oracle.com/javaee/5/tutorial/doc/bnafe.html
	
    Servlet Life Cycle « http://docs.oracle.com/javaee/5/tutorial/doc/bnafi.html
	

Java EE 5 Tutorial

JSP Page « http://docs.oracle.com/javaee/5/tutorial/doc/bnagy.html

    Life Cycle of a JSP « http://docs.oracle.com/javaee/5/tutorial/doc/bnahe.html#indexterm-322
	
    JavaServer Pages 2.0 specification « http://jcp.org/en/jsr/detail?id=152
	
Creating a JSP Document « http://docs.oracle.com/javaee/5/tutorial/doc/bnajq.html

    JSP Scriptlets   « http://docs.oracle.com/javaee/5/tutorial/doc/bnaou.html
		
    JSP Expressions  « http://docs.oracle.com/javaee/5/tutorial/doc/bnaov.html
	
    JSP Declarations « http://docs.oracle.com/javaee/5/tutorial/doc/bnaos.html
    
Implicit Objects « http://docs.oracle.com/javaee/5/tutorial/doc/bnahq.html#bnaij

	Implicit objects are created by the web container and contain information related to a particular request, page, session, or application.

JSP [Directives]() are used to control how the web container translates and executes the JSP page.

	Page « http://docs.oracle.com/javaee/5/tutorial/doc/bnahe.html#bnahg
	
	include « http://docs.oracle.com/javaee/1.4/tutorial/doc/JSPIntro10.html#wp82812
	
		Reusing Content in JSP Pages
		
		The include directive « http://docs.oracle.com/javaee/5/tutorial/doc/bnajb.html
		
		The jsp:include element « http://docs.oracle.com/javaee/5/tutorial/doc/bnajc.html
		
	Request Dispatcher - include
	
	Tag Libraries « http://docs.oracle.com/javaee/1.4/tutorial/doc/JSPIntro9.html#wp73321
	
	« http://docs.oracle.com/javaee/1.4/tutorial/doc/JSPTags5.html#wp89664
	

The JavaServer Pages Standard Tag Library (JSTL) encapsulates core functionality common to many JSP applications. Instead of mixing tags from numerous vendors in your JSP applications, you employ a single, standard set of tags. This standardization allows you to deploy your applications on any JSP container that supports JSTL and makes it more likely that the implementation of the tags is optimized.

JSTL has iterator and conditional tags for handling flow control, tags for manipulating XML documents, internationalization tags, tags for accessing databases using SQL, and commonly used functions.        

=====
        
JSP Expression Language « http://docs.oracle.com/javaee/1.4/tutorial/doc/JSPIntro7.html


J2EE 1.4 APIs « http://docs.oracle.com/javaee/1.4/tutorial/doc/Overview7.html

Java servlet technology « lets you define HTTP-specific servlet classes. A servlet class extends the capabilities of servers that host applications that are accessed by way of a request-response programming model. Although servlets can respond to any type of request, they are commonly used to extend the applications hosted by web servers.

JavaServer Pages Technology « lets you put snippets of servlet code directly into a text-based document. A JSP page is a text-based document that contains two types of text: static data (which can be expressed in any text-based format such as HTML, WML, and XML) and JSP elements, which determine how the page constructs dynamic content.