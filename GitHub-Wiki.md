
Images [💪 🧬  🔢 🔚 🧑‍💻 🚦  ➤ ✔ → ]

<ul>
<li>✅ Correct/Yes, 💡 Idea/Explanation,  🔍 search, 📌 Pin, , 🛑 Warning, ⚠️ warn, 🔁 , 🚨 Note, 🚫 Not used
 <li> ❓ Why, ✔, ❌ Worng/Problem, ➕
<li>📚 Summary, 📘 , 🧠 Explanation, 📊 , 📅
<li>🧪 Sample
<li> 🧮 Quick Comparison, 📐 Estimated, 🧰 Optional
<li>🔑 Key, 🔐 Author/Secure Authenticated endpoints, 🔓 Publicly accessible endpoints
<li>📦 📁 Package, 🧾🧾 Full JavaDoc, ⚙️ Setting / 📋 `.java file`, 🛠️ Fix, 🛠 Refactored
<li>🏷️ Branch Naming Convention Based on Jira Tickets :: 🪪 Jira Ticket Types → 🔧 Git Branch Prefix
<li>🐬 MySQL-only field

</ul>


-----

#### Tables
> Single line code

| Code| Information |
| :-- | :-- |
| `String s = "Yash";` | String literal |

💡 A blank/empty line that contains only whitespace (such as tabs or spaces) inside a `<pre>` block can cause formatting or rendering issues, like:
 * Collapsed formatting
 * Misaligned indentation
 * Extra spacing or unexpected behavior in GitHub Wiki

```html
<table>
  <tr>
    <th>Interface 1 <code>default print():void</code></th>
    <th>Interface 2 <code>default print():void</code></th>
  </tr>
<tr>
<td><pre lang="java">
interface I1 {
    static void i1() {
        System.out.println("I1 static function");
    }
    default void print() {
        System.out.println("I1 print");
    }
}
</pre></td>
<td><pre lang="java">
interface I2 {
    static void i2() {
        System.out.println("I2 static function");
    }
    default void print() {
        System.out.println("I2 print");
    }
}
</pre></td>
</tr>
<tr>
<td colspan="2"><pre lang="java">
public class MultipleInheritance implements I1, I2 {
    public static void main(String[] args) {
        System.out.println("Main Thread start...");
        (new MultipleInheritance()).print();
    }
    @Override
    public void print() {
        I1.super.print(); // Calling print of I1 interface
    }
}
</pre></td>
</tr>
</table>
```

<table>
  <tr>
    <th>Header 1</th>
    <th>Header 2</th>
  </tr>

  <tr>
    <td>
      <pre lang="java">
public class HelloWorld {
    public static void main(String[] args) {
        System.out.println("Hello, world!");
    }
}
      </pre>
    </td>
    <td>
      <pre lang="java">
public class Calculator {
    public int add(int a, int b) {
        return a + b;
    }
}
      </pre>
    </td>
  </tr>
<tr>
    <th>Stream</th>
    <th>Stream in Detail <sup><a href="https://www.oracle.com/technical-resources/articles/java/ma14-java-se-8-streams.html" rel="nofollow">oracle article</a></sup></th>
  </tr>
 <tr>
<td><pre lang="java">
List<Integer> transactionsIds = 
    transactions.stream()
                .filter(t -> t.getType() == Transaction.GROCERY)
                .sorted(comparing(Transaction::getValue).reversed())
                .map(Transaction::getId)
                .collect(toList());
</pre></td>
<td>
<img src="https://user-images.githubusercontent.com/17373064/224510169-6b318147-4bb0-4cb3-a7b4-a180502d21b9.png" alt="image">
</td>
  </tr>


<tr><td colspan="2"> 

[Task lists](https://docs.github.com/en/get-started/writing-on-github/getting-started-with-writing-and-formatting-on-github/basic-writing-and-formatting-syntax#task-lists) 

</td></tr>
<tr>
    <td>
- [x] #739<br/>
- [ ] Add delight to the experience when all tasks are complete :tada:</td>
    <td>

- [x] #739
- [ ] Add delight to the experience when all tasks are complete :tada:

</td>
  </tr>

<tr><td >

[Using emojis](https://docs.github.com/en/get-started/writing-on-github/getting-started-with-writing-and-formatting-on-github/basic-writing-and-formatting-syntax#using-emojis)

</td></tr>

<tr>
    <td><pre>
@octocat :+1: This PR looks great - it's ready to merge! :shipit:
</pre></td>
    <td>

@octocat :+1: This PR looks great - it's ready to merge! :shipit:

</td>
  </tr>

</table>


----

#### [Alerts](https://docs.github.com/en/get-started/writing-on-github/getting-started-with-writing-and-formatting-on-github/basic-writing-and-formatting-syntax#alerts)

<table>
  <tr>
    <th>Header 1</th>
    <th>Header 2</th>
  </tr>

  <tr> <td> <pre>
&gt; [!NOTE]
&gt; Useful information that users should know, even when skimming content.
</pre> </td>
    <td>

> [!NOTE]
> Useful information that users should know, even when skimming content.

</td> </tr>

<tr> <td> <pre>
&gt; [!TIP]
&gt; Helpful advice for doing things better or more easily.
</pre> </td>
    <td>

> [!TIP]
> Helpful advice for doing things better or more easily.

</td> </tr>

<tr> <td> <pre>
&gt; [!IMPORTANT]
&gt; Key information users need to know to achieve their goal.
</pre> </td>
    <td>

> [!IMPORTANT]
> Key information users need to know to achieve their goal.

</td> </tr>

<tr> <td> <pre>
&gt; [!WARNING]
&gt; Urgent info that needs immediate user attention to avoid problems.
</pre> </td>
    <td>

> [!WARNING]
> Urgent info that needs immediate user attention to avoid problems.

</td> </tr>

<tr> <td> <pre>
&gt; [!CAUTION]
&gt; Advises about risks or negative outcomes of certain actions.
</pre> </td>
    <td>

> [!CAUTION]
> Advises about risks or negative outcomes of certain actions.

</td> </tr>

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

```html
<details>
  <summary>Click to expand!</summary>

  ...

</details>
```

<details>
  <summary>Click to expand!</summary>
  
```javascript
function logSometing(something) {
   console.log(`Logging: ${something}`);
}
```
</details>

```html
<details open>
  <summary>Click to close! - Already open...</summary>
  
  ...

</details>
```

<details open>
  <summary>Click to close! - Already open...</summary>
  
```javascript
function logSometing(something) {
   console.log(`Logging: ${something}`);
}
```
</details>


#### [Show Some Code then Expand](https://gist.github.com/ImminentFate/931bd780de7fb2aecc376e7af446c5df#file-readme-md)

```html
<table ><tbody ><tr></tr>
        <tr><td>
<details ><summary><sub><b>Click to see more:</b></sub><h6> Given the following python code </h6>

  ...

  </summary>
  <hr>

  ...

</details>
        </td></tr>
</tbody>
</table>
```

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



