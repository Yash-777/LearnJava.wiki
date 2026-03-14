# 📘 GitHub Wiki — Markdown Reference Guide
 
<details><summary>A complete reference for GitHub-flavored Markdown: emojis, tables, alerts, collapsibles, code blocks, keyboard keys, and branch naming conventions.</summary> 
---
 
## 🔣 Emojis & Icon Reference
 
| Icon | Meaning | Icon | Meaning |
| :--: | :------ | :--: | :------ |
| ✅ | Correct / Yes | ❌ | Wrong / Problem |
| 💡 | Idea / Explanation | 🔍 | Search |
| 📌 | Pin / Important | 🛑 | Warning / Stop |
| ⚠️ | Caution | 🔁 | Repeat / Loop |
| 🚨 | Note / Alert | 🚫 | Not used / Blocked |
| ❓ | Why? / Question | ➕ | Add / Extra |
| 📚 | Summary / Docs | 🧠 | Explanation |
| 📊 | Chart / Stats | 📅 | Date / Schedule |
| 🧪 | Sample / Test | 🧮 | Quick Comparison |
| 📐 | Estimated | 🧰 | Optional / Tools |
| 🔑 | Key / Auth | 🔐 | Secure endpoint |
| 🔓 | Public endpoint | 📦 | Package |
| ⚙️ | Settings | 🛠️ | Fix / Refactor |
| 🐬 | MySQL-only field | 🧑‍💻 | Developer / Code |
| 📋 | `.java` file | 🧾 | Full JavaDoc |
| 🏷️ | Branch naming | 🪪 | Jira Ticket Type |

## 🏷️ Branch Naming Convention — Jira-Based
 
> Maps Jira ticket types → Git branch prefixes.
> Format: `prefix/JIRA-123-short-description`
 
| 🪪 Jira Ticket Type | 🔧 Git Branch Prefix | 📋 Example Branch | 📝 Notes |
| :-- | :-- | :-- | :-- |
| 🐛 Bug | `fix/` | `fix/PROJ-101-login-error` | Fixing a reported defect |
| ✨ Story / Feature | `feature/` | `feature/PROJ-202-user-dashboard` | New feature or user story |
| 🚑 Hotfix | `hotfix/` | `hotfix/PROJ-303-prod-crash` | Urgent production fix |
| 🔧 Task / Chore | `chore/` | `chore/PROJ-404-upgrade-deps` | Maintenance, dependency updates |
| ♻️ Refactor | `refactor/` | `refactor/PROJ-505-service-layer` | Code restructuring, no behavior change |
| 📖 Documentation | `docs/` | `docs/PROJ-606-api-readme` | Wiki, README, inline docs |
| 🧪 Test | `test/` | `test/PROJ-707-payment-unit` | Adding or updating test coverage |
 
---
 
## ➤ Special Characters & Arrows
 
| Symbol | Description |
| :--: | :-- |
| `➤` | Bold right arrow — section pointer |
| `✔` | Check mark — quick yes/done |
| `→` | Right arrow — flow / next step |
| `➩` | Curved arrow — redirect / alias |
| `① ② ③` | Circled numbers — ordered visual steps |
| `⌘` `⌥` | macOS Command / Option keys |
| `↑` `↵` | Up arrow / Enter key |
 
---
 
## 🧰 Optional Annotations Reference
 
> These are shorthand markers used inline throughout documentation to signal meaning at a glance.
 
| Marker | Meaning |
| :-- | :-- |
| 🔐 | Author/Secure — authenticated endpoint |
| 🔓 | Publicly accessible endpoint |
| 🐬 | MySQL-only field |
| 🛠 | Refactored |
| 🛠️ | Fix applied |
| 📋 `.java` | Reference to a `.java` source file |
| 🧾 | Full JavaDoc available |
| ⚙️ | Configuration / settings |

Images [💪 🧬  🔢 🔚 🧑‍💻 🚦  ➤ ✔ → ➩ ⌘ ⌥ ↑ ↵ ① ② ③ ]

<ul>
<li>✅ Correct/Yes, 💡 Idea/Explanation,  🔍 search, 📌 Pin, , 🛑 Warning, ⚠️ warn, 🔁 , 🚨 Note, 🚫 Not used
 <li> ❓ Why, ✔, ❌ Wrong/Problem, ➕
<li>📚 Summary, 📘 , 🧠 Explanation, 📊 , 📅
<li>🧪 Sample
<li> 🧮 Quick Comparison, 📐 Estimated, 🧰 Optional
<li>🔑 Key, 🔐 Author/Secure Authenticated endpoints, 🔓 Publicly accessible endpoints
<li>📦 📁 Package, 🧾🧾 Full JavaDoc, ⚙️ Setting / 📋 `.java file`, 🛠️ Fix, 🛠 Refactored
<li>🏷️ Branch Naming Convention Based on Jira Tickets :: 🪪 Jira Ticket Types → 🔧 Git Branch Prefix
<li>🐬 MySQL-only field, Spring frame work(bean container injection)

</ul>

</details>

-----

> 🗂️ Tables Use HTML `<table>` with `<pre lang="java">` for side-by-side code comparisons.

> Single line code

| Code| Information |
| :-- | :-- |
| `String s = "Yash";` | String literal |
| keyboard key block style `<kbd>Ctrl</kbd>` | Press <kbd>Ctrl</kbd> + <kbd>S</kbd> to save |


Tab
Shift
Alt

Space
Delete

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

---


#### A [collapsible section with markdown](https://gist.github.com/pierrejoubert73/902cc94d79424356a8d20be2b382e1ab)

📂 Collapsible Sections : Use `<details>` and `<summary>` to hide/show content.

> [!IMPORTANT]
> Always leave an empty line after the closing `</summary>` tag, otherwise `markdown/code` blocks won't render correctly.

> [Show Some Code then Expand](https://gist.github.com/ImminentFate/931bd780de7fb2aecc376e7af446c5df#file-readme-md)

<table>
  <tr>
    <th><code>Code sample HTML</code></th>
    <th><code>Code Preview HTML</code></th>
  </tr>
<tr>
<td><pre lang="xml">
&lt;details&gt;
  &lt;summary&gt;Click to expand!&lt;/summary&gt;
<br/>
&lt;pre lang=&quot;javascript&quot;&gt;
function logSometing(something) {
   console.log(`Logging: ${something}`);
}
&lt;/pre&gt;
<br/>
&lt;/details&gt;
</pre></td>
<td><details>
  <summary>Click to expand!</summary>
  
<pre lang="javascript">
function logSometing(something) {
   console.log(`Logging: ${something}`);
}
</pre>

</details></td>
</tr>
<tr>
<td><pre lang="xml">
&lt;details open&gt;
  &lt;summary&gt;Click to close! - Already open...&lt;/summary&gt;
<br/>
&lt;pre lang=&quot;javascript&quot;&gt;
function logSometing(something) {
   console.log(`Logging: ${something}`);
}
&lt;/pre&gt;
<br/>
&lt;/details&gt;
</pre></td>
<td><details open>
  <summary>Click to close! - Already open...</summary>
  
<pre lang="javascript">
function logSometing(something) {
   console.log(`Logging: ${something}`);
}
</pre>
</details></td>
</tr>
<tr>
<td><pre lang="html">
&lt;table &gt;&lt;tbody &gt;&lt;tr&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td&gt;
&lt;details &gt;
&lt;summary&gt;&lt;sub&gt;&lt;b&gt;Click to see more:&lt;/b&gt;
&lt;/sub&gt;&lt;h6&gt; Given the following python code &lt;/h6&gt;
<br/>
&lt;pre lang=&quot;python&quot;&gt;
from pychartjs import BaseChart
class myChart(BaseChart):
chartJSON = myChart().get()
&lt;/pre&gt;
&lt;/summary&gt;
&lt;hr&gt;
&lt;h6&gt;Write the following JS&lt;/h6&gt;
&lt;pre lang=&quot;js&quot;&gt;
var data = {{ chartJSON | safe }}
var ctx = document.getElementById(&quot;myChart&quot;).getContext('2d');
var myChart = new Chart(ctx, data);
&lt;/pre&gt;
&lt;/details&gt;&lt;/td&gt;&lt;/tr&gt;&lt;/tbody&gt;
&lt;/table&gt;
</pre></td>
<td><table ><tbody ><tr></tr><tr><td><details ><summary>
<sub><b>Click to see more:</b></sub><h6> Given the following python code </h6>

<pre lang="python">
from pychartjs import BaseChart
class myChart(BaseChart):
chartJSON = myChart().get()
</pre>
</summary><hr>
<h6>Write the following JS</h6>

<pre lang="js">
var data = {{ chartJSON | safe }}
var ctx = document.getElementById("myChart").getContext('2d');
var myChart = new Chart(ctx, data);
</pre>
</details></td></tr></tbody>
</table></td>
</tr>

</table>

----

<table>
  <tr>
    <th>Header 1</th>
    <th>Header 2</th>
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

#### [🚦 GitHub Alert Blocks](https://docs.github.com/en/get-started/writing-on-github/getting-started-with-writing-and-formatting-on-github/basic-writing-and-formatting-syntax#alerts)

Use `> [!TYPE]` syntax to render colored alert callouts. Only supported in GitHub-flavored Markdown.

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





