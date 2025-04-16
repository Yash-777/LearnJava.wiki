Images [💪 🧬  🔢  ]

✅ Yes, 💡 Idea, 🔍 search
📚 Summary
🧪 Sample
🔑 Key, 🔐 Author/Secure
📦 Package, 🧾 Full JavaDoc, ⚙️ Setting / .java file, 🛠 Refactored


#### [Task lists](https://docs.github.com/en/get-started/writing-on-github/getting-started-with-writing-and-formatting-on-github/basic-writing-and-formatting-syntax#task-lists)
```
- [x] #739
- [ ] Add delight to the experience when all tasks are complete :tada:
```

- [x] #739
- [ ] Add delight to the experience when all tasks are complete :tada:

#### [Using emojis](https://docs.github.com/en/get-started/writing-on-github/getting-started-with-writing-and-formatting-on-github/basic-writing-and-formatting-syntax#using-emojis)

```
@octocat :+1: This PR looks great - it's ready to merge! :shipit:
```

@octocat :+1: This PR looks great - it's ready to merge! :shipit:


#### [Alerts](https://docs.github.com/en/get-started/writing-on-github/getting-started-with-writing-and-formatting-on-github/basic-writing-and-formatting-syntax#alerts)

```
> [!NOTE]
> Useful information that users should know, even when skimming content.

> [!TIP]
> Helpful advice for doing things better or more easily.

> [!IMPORTANT]
> Key information users need to know to achieve their goal.

> [!WARNING]
> Urgent info that needs immediate user attention to avoid problems.

> [!CAUTION]
> Advises about risks or negative outcomes of certain actions.
```

> [!NOTE]
> Useful information that users should know, even when skimming content.

> [!TIP]
> Helpful advice for doing things better or more easily.

> [!IMPORTANT]
> Key information users need to know to achieve their goal.

> [!WARNING]
> Urgent info that needs immediate user attention to avoid problems.

> [!CAUTION]
> Advises about risks or negative outcomes of certain actions.

#### Tables
> Single line code

| Code| Information |
| :-- | :-- |
| `String s = "Yash";` | String literal |


```html
<table>
  <tr>
    <th>Header 1</th>
    <th>Header 2</th>
  </tr>

<tr>
<td><pre><code>

Java code

</code></pre></td>
<td>

<img src="https://user-images.githubusercontent.com/17373064/224510169-6b318147-4bb0-4cb3-a7b4-a180502d21b9.png" alt="image">

</td>
</tr>
<tr>
<td colspan="2"><pre><code>

Java code

</code></pre></td>
</tr>
</table>

```

> Multi-Line Code
<table>
  <tr>
    <th>Stream</th>
    <th>Stream in Detail <sup><a href="https://www.oracle.com/technical-resources/articles/java/ma14-java-se-8-streams.html" rel="nofollow">oracle article</a></sup></th>
  </tr>
  <tr>
<td><pre><code>
List<Integer> transactionsIds = 
    transactions.stream()
                .filter(t -> t.getType() == Transaction.GROCERY)
                .sorted(comparing(Transaction::getValue).reversed())
                .map(Transaction::getId)
                .collect(toList());
</code></pre></td>
<td>
<img src="https://user-images.githubusercontent.com/17373064/224510169-6b318147-4bb0-4cb3-a7b4-a180502d21b9.png" alt="image">
</td>
  </tr>
<tr>
<td colspan="2"><pre><code>

Java code

</code></pre></td>
</tr>
</table>

-----------------

#### Example Collapsible Content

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

------



