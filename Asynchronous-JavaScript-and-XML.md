Javascript to make a CROS Domain XHR call:

XMLHttpRequest ([XHR](https://en.wikipedia.org/wiki/XMLHttpRequest)) is an API in the form of an object whose methods transfer data between a web browser and a web server. The object is provided by the browser's JavaScript environment.

Cross-Origin Resource Sharing ([CORS](https://en.wikipedia.org/wiki/Cross-origin_resource_sharing)) is a W3C spec that allows cross-domain communication from the browser.

```
https://mdn.mozillademos.org/files/14295/CORS_principle.png
https://developer.mozilla.org/en-US/docs/Web/HTTP/CORS/cors_principle.png
```

<img src="https://user-images.githubusercontent.com/17373064/228287384-596ba325-cb65-404d-afe7-abf4780aaa13.png" height='305px' width='540px' alt="CORS_principle">

Creating the XMLHttpRequest object [Client | Browser](https://developer.mozilla.org/en/docs/Web/HTTP/Access_control_CORS) [Example:](https://www.html5rocks.com/en/tutorials/cors/):

#### Request headers

* Origin
* Access-Control-Request-Method
* Access-Control-Request-Headers

```javascript
var method = GET;
var url = "https://developer.mozilla.org/en/docs/Web/HTTP/Access_control_CORS";

var xhr = new XMLHttpRequest();
xhr.open(method, url, true);
xhr.setRequestHeader('X-PINGOTHER', 'pingpong');
xhr.setRequestHeader("Content-type","application/x-www-form-urlencoded");

var form_urlencoded =  encodeURIComponent("Sensitive Information");
xhr.send("queryParamUserData="+form_urlencoded+
			"&queryParamDate="+ new Date() );
			
xhr.onreadystatechange = function() {
	// xhr.onload = function() {} When the request has successfully completed.
	if (xhr.readyState == 4 && xhr.status == 200) { 
		var responseText = xhr.responseText;
		console.log(responseText);
		
		// process the response.
	}
}
```

JAVA Response headers:

Unlike simple requests (discussed above), **`"preflighted"`** requests first send an HTTP request by the OPTIONS method to the resource on the other domain, in order to determine whether the actual request is safe to send. 

```
https://www.html5rocks.com/static/images/cors_flow.png
```

![CORS support](https://www.html5rocks.com/static/images/cors_flow.png)

[Server Example:](http://stackoverflow.com/a/16380492/5081877)
#### [Response headers](https://en.wikipedia.org/wiki/Cross-origin_resource_sharing#Response_headers)

* [Access-Control-Allow-Origin](https://www.w3.org/TR/cors/#toc)
* Access-Control-Allow-Credentials
* Access-Control-Expose-Headers
* Access-Control-Max-Age
* [Access-Control-Allow-Methods](https://en.wikipedia.org/wiki/XMLHttpRequest#The_open_method)
* Access-Control-Allow-Headers

```java
private void addCorsHeader(HttpServletResponse response) {
	// An Access-Control-Allow-Origin (ACAO) header with a wild-card that allows all domains:
	response.addHeader("Access-Control-Allow-Origin", "*");
	//CORS also supports other types of HTTP requests [ GET, POST, PUT, DELETE, OPTIONS, HEAD ]
	response.addHeader("Access-Control-Allow-Methods", "GET, POST, PUT, DELETE, OPTIONS, HEAD");
	// The list of non-standard | custom HTTP headers.
	response.addHeader("Access-Control-Allow-Headers", "X-PINGOTHER, Origin, X-Requested-With, Content-Type, Accept");
	// Tell client that this Pre-flight info is valid for 86400 seconds is 24 hours.
	response.addHeader("Access-Control-Max-Age", "86400");
}

public void sendResponse( String text ) {
    PrintWriter pw = response.getWriter();
    pw.print( text );
}
```

```
https://mdn.mozillademos.org/files/14289/prelight.png
https://developer.mozilla.org/en-US/docs/Web/HTTP/CORS/preflight_correct.png
```


![CORS support Client & Server](https://user-images.githubusercontent.com/17373064/228288942-cae955c1-4f6d-490a-a4ff-8a0f8241c07f.png)