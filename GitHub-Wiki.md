#### Example Collapsible Content

| Gson | Jackson |
| :-- | :-- |
|
```java
//With Gson
Gson gson = new Gson();
String gsonJson = gson.toJson(article);

//Prints {"id":1,"title":"Test Article","tags":["Test Tag"]}
System.out.println(gsonJson); 
```

|

```java

```

|
#### A [collapsible section with markdown](https://gist.github.com/pierrejoubert73/902cc94d79424356a8d20be2b382e1ab)

<details>
  <summary>Click to expand!</summary>
  
  ## Heading
  1. A numbered
  2. list
     * With some
     * Sub bullets
</details>

> NB: Make sure you have an empty line after the closing </summary> tag, otherwise the markdown/code blocks won't show correctly.

<details>
  <summary>Click to expand!</summary>
  
```javascript
function logSometing(something) {
   console.log(`Logging: ${something}`);
}
```
</details>

<details open>
  <summary>Click to close! - Already open...</summary>
  
```javascript
function logSometing(something) {
   console.log(`Logging: ${something}`);
}
```
</details>


#### [Show Some Code then Expand](https://gist.github.com/ImminentFate/931bd780de7fb2aecc376e7af446c5df#file-readme-md)

<table ><tbody ><tr></tr><tr><td><details ><summary><sub><b>Click to see more:</b></sub><h6> Given the following python code </h6>

```python
from pychartjs import BaseChart

class myChart(BaseChart):
    pass
chartJSON = myChart().get()

```
</summary><hr>
<h6>Write the following HTML</h6>

 ```html
<div class="container">
    <canvas id="myChart"></canvas>
</div>
```
<h6>... and JS</h6>

```js
var data = {{ chartJSON | safe }}
var ctx = document.getElementById("myChart").getContext('2d');
var myChart = new Chart(ctx, data);
```
</details></td></tr></tbody>
</table>
