<tr><td colspan="2"></td></tr>

> Moving Features between Objects

<table>
  <tr>
    <th>Problem</th>
    <th>Solution</th>
  </tr>

<tr><td colspan="2"><a href="https://refactoring.guru/move-method">Move Method</a></td></tr>
<tr>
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

<tr><td colspan="2"><a href="https://refactoring.guru/move-field">Move Field</a></td></tr>
<tr>
<td>A field is used more in another class than in its own class.</td>
<td>Create a field in a new class and redirect all users of the old field to it.</td>
</tr>

<tr><td colspan="2"><a href="https://refactoring.guru/extract-class">Extract Class</a><br/><br/>This refactoring method will help maintain adherence to the Single Responsibility Principle. The code of your classes will be more obvious and understandable.</td></tr>
<tr>
<td>When one class does the work of two, awkwardness results.
<pre class="code cm-s-default CodeMirror" lang="java" style="height: 327.333px;">
public class Invoice {
    private String customerName;
    private List<String> items;
    private List<Double> prices;

    public Invoice(String customerName) {
        this.customerName = customerName;
        items = new ArrayList<>();
        prices = new ArrayList<>();
    }

    public void addItem(String item, double price) {
        items.add(item);
        prices.add(price);
    }
    public double getTotalAmount() {
        return prices.stream().mapToDouble(Double::doubleValue).sum();
    }
    public void printInvoice() {
        //...
    }
}
</pre></td>
<td>Instead, create a new class and place the fields and methods responsible for the relevant functionality in it.
<pre class="code cm-s-default CodeMirror" lang="java" style="height: 327.333px;">
// InvoiceItems.java
public class InvoiceItems {
    private List<String> items = new ArrayList<>();
    private List<Double> prices = new ArrayList<>();

    public void addItem(String item, double price) {
        items.add(item);
        prices.add(price);
    }
    public double getTotalAmount() {
        return prices.stream().mapToDouble(Double::doubleValue).sum();
    }
}

// Invoice.java
public class Invoice {
    private String customerName;
    private InvoiceItems invoiceItems = new InvoiceItems();

    public void addItem(String item, double price) {
        invoiceItems.addItem(item, price);
    }
    public double getTotalAmount() {
        return invoiceItems.getTotalAmount();
    }
    public void printInvoice() {
        //...
    }
}
</pre></td>
</tr>

<tr><td colspan="2"><a href="https://refactoring.guru/inline-class">Inline Class</a><br/><br/><b>Simplifies the design</b>: The Address class was only used by Employee, so it doesn't need to exist on its own.<br/><b>Reduces complexity</b>: Fewer classes mean easier code maintenance and understanding</td></tr>
<tr>
<td>The Inline Class refactoring is used when a class is no longer useful on its own and can be merged into another class to simplify the design. The class is small, used in only one place, and does not add enough value to justify its existence.<br/><br/>In the example below, <code>Address</code> is a small class that is only used in the <code>Employee</code> class. Since it's not doing much, it might be a candidate for inlining.
<pre class="code cm-s-default CodeMirror" lang="java" style="height: 327.333px;">
// File: Address.java
public class Address {
    private String street;
    private String city;
}

// File: Employee.java
public class Employee {
    private String name;
    private Address address;

    public String getAddressDetails() {
        return address.getStreet() + ", " + address.getCity();
    }
}
</pre></td>
<td>You can eliminate the class by moving its functionality into the class that uses it.<br/><br/>We will <b>inline</b> the </code>Address</code> class into <code>Employee</code> by removing <code>Address</code> and directly adding its fields to <code>Employee</code>.
<pre class="code cm-s-default CodeMirror" lang="java" style="height: 327.333px;">
// File: Employee.java (after refactoring)
public class Employee {
    private String name;
    private String street;
    private String city;

    public Employee(String name, String street, String city) {
        this.name = name;
        this.street = street;
        this.city = city;
    }

    public String getAddressDetails() {
        return street + ", " + city;
    }
}
</pre></td>
</tr>


<tr><td colspan="2"><a href="https://refactoring.guru/hide-delegate">Hide Delegate</a><br/><p>Delegate in simple words means to assign or entrust a task or responsibility to someone else, usually someone who is more suited or specialized to handle it.<br/>For example, if you're in charge of a team project and ask a team member to take care of a specific task, you are delegating that task to them.</p></td></tr>
<tr>
<td>In some cases, a class delegates a lot of work to another class, and the client of the class is aware of this delegation. This can lead to unnecessary exposure of the delegation relationship to the client. The refactoring "Hide Delegate" aims to eliminate the need for the client to be aware of the intermediary delegate class.
<pre class="code cm-s-default CodeMirror" lang="java" style="height: 327.333px;">
// File: CustomerAddress.java
public class CustomerAddress {
    public String getAddress() {
        return "123 Main St";
    }
}

// File: Customer.java
public class Customer {
    private CustomerAddress address;

    public Customer(CustomerAddress address) {
        this.address = address;
    }

    public CustomerAddress getAddress() {
        return address;
    }
}

// File: Client.java
public class Client {
    public static void main(String[] args) {
        CustomerAddress customerAddress = new CustomerAddress();
        Customer customer = new Customer(customerAddress);

        // The client knows about CustomerAddress and directly accesses it
        String address = customer.getAddress().getAddress();
        System.out.println(address);  // Output: 123 Main St
    }
}
</pre></td>
<td>Instead of making the client call methods on the delegate class directly, you can hide the delegate behind a method in the delegating class. This allows the delegating class to maintain control over the interaction, making the delegate class less visible to the client.
<pre class="code cm-s-default CodeMirror" lang="java" style="height: 327.333px;">
// File: CustomerAddress.java
public class CustomerAddress {
    // No longer needs to be exposed
    public String getAddress() {
        return "123 Main St";
    }
}

// File: Customer.java
public class Customer {
    private CustomerAddress address;

    public Customer(CustomerAddress address) {
        this.address = address;
    }

    // Hiding the delegate method
    public String getAddress() {
        return address.getAddress();  // Delegate the call internally
    }
}

// File: Client.java
public class Client {
    public static void main(String[] args) {
        CustomerAddress customerAddress = new CustomerAddress();
        Customer customer = new Customer(customerAddress);

        // Now the client interacts directly with the Customer class, without knowing about CustomerAddress
        String address = customer.getAddress();  // Direct access to getAddress() method
        System.out.println(address);  // Output: 123 Main St
    }
}

</pre></td>
</tr>


<tr><td colspan="2"><a href="https://refactoring.guru/remove-middle-man"><b>Remove Middle Man</b></a>  <sup><a href="https://www.jetbrains.com/help/idea/remove-middleman.html">JetBrains</a></sup><p>Removing the "middle man" by simplifying the method calls and eliminating unnecessary indirection.</p><br/><p>The "Remove Middleman" refactoring simplifies the design by eliminating unnecessary intermediary method calls.<p></td></tr>
<tr>
<td>A class has too many methods that simply delegate to other objects.<pre class="code cm-s-default CodeMirror" lang="java" style="height: 327.333px;">// Original call hierarchy:
applicationServiceImpl.validate() 
  -> applicationDaoImpl.recordExists()
     -> jdbcTemplateHelper.recordExists()
</pre></td>
<td>Delete these methods and force the client to call the end methods directly.<pre class="code cm-s-default CodeMirror" lang="java" style="height: 327.333px;">// After refactoring:
applicationServiceImpl.validate()
      -> jdbcTemplateHelper.recordExists()</pre><p>By removing <code>ApplicationDaoImpl.recordExists()</code>, you're making the code more direct and reducing unnecessary layers of abstraction.</p></td>
</tr>


<tr><td colspan="2"><a href="https://refactoring.guru/introduce-foreign-method">Introduce Foreign Method</a><br/>The Introduce Foreign Method refactoring is used when you want to move a method from one class to another class where it is more relevant. This is helpful when a method in a class doesn't logically belong to it but is frequently used in another class.</td></tr>
<tr>
<td>You have a method that logically belongs to another class, but it is currently located in the wrong class.<br/><br/><b>Example Before Refactoring</b>: Let’s say we have a Customer class that checks if the customer is eligible for a discount. But logically, this method should belong in the DiscountCalculator class.
<pre class="code cm-s-default CodeMirror" lang="java" style="height: 327.333px;">
// File: Customer.java
public class Customer {
    private String name;
    private int age;
    private boolean isPremium;

    // The method should logically belong to DiscountCalculator, not Customer
    public boolean isEligibleForDiscount() {
        return age > 60 || isPremium;  // Discount rule
    }
}

// File: DiscountCalculator.java
public class DiscountCalculator {
    // This class should have the method to calculate discounts, but it's not there
}
</pre></td>
<td>Move the method to the correct class and change the calling code accordingly.<br/><br/><b>After Refactoring (Introduce Foreign Method)</b>: We will move the isEligibleForDiscount() method from Customer to DiscountCalculator class.
<pre class="code cm-s-default CodeMirror" lang="java" style="height: 327.333px;">
// File: DiscountCalculator.java (after refactoring)
public class DiscountCalculator {

  public boolean isEligibleForDiscount(Customer customer) {
    return customer.getAge() > 60 || customer.isPremium();
  // Discount rule
  }
}

// File: Customer.java (after refactoring)
public class Customer {
  private String name;
  private int age;
  private boolean isPremium;

}
</pre></td>
</tr>

<tr><td colspan="2"><a href="https://refactoring.guru/introduce-local-extension">Introduce Local Extension</a></td></tr>
<tr>
<td>
<pre class="code cm-s-default CodeMirror" lang="java" style="height: 327.333px;">

</pre></td>
<td>
<pre class="code cm-s-default CodeMirror" lang="java" style="height: 327.333px;">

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

<tr><td colspan="3"></td></tr>
<tr>
<td><a href="https://refactoring.guru/"></a></td>
<td>
<pre class="code cm-s-default CodeMirror" lang="java" style="height: 327.333px;">

</pre></td>
<td>
<pre class="code cm-s-default CodeMirror" lang="java" style="height: 327.333px;">

</pre></td>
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