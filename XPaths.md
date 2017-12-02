* [XPATH](https://www.w3.org/TR/1999/REC-xpath-19991116/#location-paths)

Find the child-siblink elements of an parent element, Untill other element comes.

[Test XML](http://videlibri.sourceforge.net/cgi-bin/xidelcgi):
```
<div id="one">
	<p>a</p>
	<p>b</p>
	<p>c</p>
	<h2> node type</h2>
	<p>d</p>
	<p>e</p>
</div>
<div id="two">
	<p>aa</p>
	<p>b</p>
	<label>This Is A Test</label>
	<p>c</p>
</div>
```
Out Put XPath using [intersect](https://stackoverflow.com/a/26282437/5081877):

```
//div[2]/child::p intersect //div[2]/child::*[name()!='p'][1]/preceding-sibling::p
```




