#### `java-1.8.0.131` [Tomcat JDBCRealm](https://github.com/Yash-777/SteamingServlet/wiki/Tomcat-container-managed-security) container authentication

```
The user credentials are wrong!
please faf
```


####  `Java-1.8.0_91` Apache Jersey version URL format issue `[:] « [%3A]`
```url
http://localhost:8080/SteamingServlet/encodedData
?
url=https://www.w3schools.com/tags/ref_urlencode.asp
&
userid=777
```
[Jersey URL format issue](https://github.com/Yash-777/SteamingServlet/wiki/Apache-Jersey-Issues-related-to-Java)
```
https://www.w3schools.com/tags/ref_urlencode.asp

https%3A//www.w3schools.com/tags/ref_urlencode.asp
```
> jersey-core-1.9.1.jar

```java
HTTP Status 500 - Servlet.init() for servlet Jersey Web Services threw exception

	type Exception report
	message Servlet.init() for servlet Jersey Web Services threw exception
	description The server encountered an internal error that prevented it from fulfilling this request.

	java.lang.UnsupportedClassVersionError: com/github/JseryService :
	Unsupported major.minor version 51.0 (unable to load class com.github.JseryService)
```

java version
```java
Java(TM) SE Runtime Environment
(build 1.8.0_65-b17), (build 1.8.0_161-b12), (build 1.8.0_131-b11)
```
Not Working: `(build 1.8.0_91-b14)

---

