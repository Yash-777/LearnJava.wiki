


<table>
  <tr>
    <th>Moving Features<br/>between Objects</th>
    <th>Problem</th>
    <th>Solution</th>
  </tr>

<tr>
<td><a href="https://refactoring.guru/remove-middle-man"><b>Remove Middle Man</b></a>  <sup><a href="https://www.jetbrains.com/help/idea/remove-middleman.html">JetBrains</a></sup><p>Removing the "middle man" by simplifying the method calls and eliminating unnecessary indirection.</p><br/><p>The "Remove Middleman" refactoring simplifies the design by eliminating unnecessary intermediary method calls.<p></td>
<td>A class has too many methods that simply delegate to other objects.<pre class="code cm-s-default CodeMirror" lang="java" style="height: 327.333px;">// Original call hierarchy:
applicationServiceImpl.validate() 
  -> applicationDaoImpl.recordExists()
     -> jdbcTemplateHelper.recordExists()
</pre></td>
<td>Delete these methods and force the client to call the end methods directly.<pre class="code cm-s-default CodeMirror" lang="java" style="height: 327.333px;">// After refactoring:
applicationServiceImpl.validate()
      -> jdbcTemplateHelper.recordExists()</pre><p>By removing <code>ApplicationDaoImpl.recordExists()</code>, you're making the code more direct and reducing unnecessary layers of abstraction.</p></td>
</tr>


<tr>
<td><a href="https://refactoring.guru/move-method">Move Method</a></td>
<td>A method in a class is used more in another class than in its own class, indicating that it would be better placed in the class where it is used more frequently.<pre class="code cm-s-default CodeMirror" lang="java" style="height: 327.333px;">
// File: OrderService.java
public class OrderService {
    public double calculateDiscount(Order order) {
        // Some complex discount calculation logic
        return order.getTotal() * 0.1;
    }
}

// File: InvoiceService.java
public class InvoiceService {
    OrderService order = new OrderService();
    
    public void generateInvoice(Order order) {
// Uses the method from OrderService more 
// frequently than OrderService itself
        double discount 
           = order.calculateDiscount(order);
        // Additional invoice generation logic
    }
}
</pre></td>
<td>The method is moved to the class where it is used more. The original method is either removed or replaced with a call to the new method in the other class.<pre class="code cm-s-default CodeMirror" lang="java" style="height: 327.333px;">
// File: OrderService.java
public class OrderService {
    // No longer has calculateDiscount(),
    // since it's moved to InvoiceService
}

// File: InvoiceService.java
public class InvoiceService {
    double calculateDiscount(Order order) {
        // Moved the discount calculation logic here
        return order.getTotal() * 0.1;
    }

    public void generateInvoice(Order order) {
// Now directly calls cD() in the same class
        double discount = calculateDiscount(order);
        // Additional invoice generation logic
    }
}
</pre></td>
</tr>

</table>

----

<details open>
  <summary></summary>

> :+1: Hi

</details>


<table>
  <tr>
    <th>Composing Methods</th>
    <th>Problem</th>
    <th>Solution</th>
  </tr>

<tr>
<td><a href="https://refactoring.guru/extract-method">Extract Method</a></td>
<td><pre class="code cm-s-default CodeMirror" lang="java" style="height: 327.333px;">

</pre></td>
<td><p>My favorite color is <del>blue</del> <ins>red</ins>!</p>
<s>Only 50 tickets left!</s>
<strike>->applicationDaoImpl.recordExists()</strike></td>
</tr>

</table>