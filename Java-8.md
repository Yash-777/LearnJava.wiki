Java 8 ships with several new features but the most significant are the following:

 * **Lambda Expressions** − a new language feature allowing treating actions as objects
 * **Method References** − enable defining Lambda Expressions by referring to methods directly using their names
 * **Optional** − special wrapper class used for expressing optionality
 * **Functional Interface** – an interface with maximum one abstract method, implementation can be provided using a Lambda Expression
 * **Default methods** − give us the ability to add full implementations in interfaces besides abstract methods
 * **Nashorn, JavaScript Engine** − Java-based engine for executing and evaluating JavaScript code
 * **Stream API** − a special iterator class that allows processing collections of objects in a functional manner
 * **Date API** − an improved, immutable JodaTime-inspired Date API


#### [Functional Interface](http://www.baeldung.com/java-8-functional-interfaces#Functional)
All functional interfaces are recommended to have an informative **`@FunctionalInterface`** annotation.<br />

> _**Any Interface with single abstract method is called Functional Interface. Since there is only one abstract method, there is no confusion in applying the lambda expression to that method.**_

A functional interface SAM(Single Abstract Method)
 * default methods do not count
 * not matching a public method of java.lang.Object

Where its implementation may be treated as lambda expressions.


```java
@FunctionalInterface
public interface BiFunction<T, U, R> {
    R apply(T t, U u);
    default <V> BiFunction<T, U, V> andThen(Function<? super R, ? extends V> after) {
      Objects.requireNonNull(after);
      return (T t, U u) -> after.apply(apply(t, u));
    }
}
```

Functional interfaces, which are gathered in the [java.util.function](https://docs.oracle.com/javase/8/docs/api/java/util/function/package-summary.html) package, satisfy most developers’ needs in providing target types for lambda expressions and method references. Each of these interfaces is general and abstract, making them easy to adapt to almost any lambda expression.
There are a lot of functional interfaces in the java.util.function package, the more common ones include but not limited to:

 * Function – it takes one argument and returns a result
 * Consumer – it takes one argument and returns no result (represents a side effect)
 * Supplier – it takes not argument and returns a result
 * Predicate – it takes one argument and returns a boolean
 * BiFunction – it takes two arguments and returns a result
 * BinaryOperator – it is similar to a BiFunction, taking two arguments and returning a result. The two arguments and the result are all of the same types
 * UnaryOperator – it is similar to a Function, taking a single argument and returning a result of the same type

```java
class Method_References {
    main() {
        BiFunction<Integer, Integer, Integer> adder = Method_References::add;
        Integer apply = adder.apply(10, 20);
          System.out.println("Apply : "+ apply);
    }
    public static int add(int a, int b){
        return a+b;
    }
}
``` 

#### Method References
Method references help to point to methods by their names. A method reference is described using **`::`** (double colon) symbol. A method reference can be used to point the following types of methods −

 * _**Static methods**_ (Containing-Class::staticMethodName)
<br />**`System.out::println`** method is a static method reference to `println method` of out object of System class.
 
```java
Class System {
    static PrintStream out;
}
Class PrintStream {
    println();
}

public static void staticCalls() {
    Random random = new Random();
    random.ints().limit(10).forEach(System.out::println);
    
    // Static Reference @FunctionalInterface « <arg1, arg2, return>
    BiFunction<Integer, Integer, Integer> args2WithRetunVal = LambdaExpression::add;
    Integer applyArgs = args2WithRetunVal.apply(10, 20);
    System.out.println("Accepts two arguments and produces a result : "+ applyArgs);
    
    Function<Integer, Integer> args1WithRetunVal = LambdaExpression::add10;
    Integer applyArgument = args1WithRetunVal.apply(10);
    System.out.println("Accepts one argument and produces a result : "+ applyArgument);

    Consumer<Integer> args1WithNoReturnVal = LambdaExpression::printVlaue;
    args1WithNoReturnVal.accept(10);
}
```

 * **Instance methods** (containingObject::instanceMethodName)

```java
// Instance Reference
Consumer<Integer> args1WithNoReturnVal_OBJ = new LambdaExpression()::printVlaue_obj;
args1WithNoReturnVal_OBJ.accept(20);
```

 * **Constructors using new operator** (TreeSet::new)

```java
Stream<Integer> intStream = Stream.of(1,2,3,4);
Integer[] intArray = intStream.toArray(Integer[]::new);
```

Reference Class:
```java
public class LambdaExpression {
    public static int add(int a, int b){
        return a+b;
    }
    public static int add10(int a){
        return a+10;
    }
    public static void printVlaue(int a){
        System.out.println("accepts a single input argument and returns no result."+ a);
    }
    public void printVlaue_obj(int a){
        System.out.println("OBJ « accepts a single input argument and returns no result."+ a);
    }
}
```

#### Lambda Expressions

Java 8 provide support for lambda expressions only with functional interfaces. Functional Interface is also a new feature introduced in Java 8. Any Interface with single abstract method is called Functional Interface. Since there is only one abstract method, there is no confusion in applying the lambda expression to that method.

> [Note](https://docs.oracle.com/javase/tutorial/java/javaOO/arguments.html#Parameter Types): If you want to pass a method into a method, then use a lambda expression or a method reference.

Syntax:
```javascript
(parameters) -> expression
    (or) 
(parameters) -> { statements; }
```

 * [Java SE 8: Lambda Quick Start](http://www.oracle.com/webfolder/technetwork/tutorials/obe/java/Lambda-QuickStart/index.html)
 * [The Java<sup>™</sup> Tutorials : Lambda Expressions](https://docs.oracle.com/javase/tutorial/java/javaOO/lambdaexpressions.html)

<img alt="alt text" src="https://vinta-cms.s3.amazonaws.com/media/filer_public/ac/a5/aca5b611-fcb7-4391-945a-fe83e3a38ba1/arrow.png" height="180" />

 * [JavaScript's Lambda and Arrow Functions](https://www.vinta.com.br/blog/2015/javascript-lambda-and-arrow-functions/)
 * [Lambda means "function used as data"](https://gist.github.com/ericelliott/414be9be82128443f6df)

Example : 
```java
@FunctionalInterface
public interface Runnable {
    public abstract void run();
}

// Anonymous InnerClass
Runnable r = new Runnable() {
    public void run() {
        System.out.println("Anonymous InnerClass");
    }
};
Thread t = new Thread(r);
t.start();

// Runnable using Lambda expression.
Runnable r2 = () -> System.out.println("Runnable using Lambda expression.");
Thread t2 = new Thread( r2 );
t2.start();

// Iterating over collection elements.
List<String> stringList = new ArrayList<String>();
stringList.add("Yash");
stringList.add("M");

for (String string : stringList) {
    System.out.println("Contents of List : "+string);
}

stringList.stream().forEach( (string) -> { System.out.println("Contents : "+string); } );
```

[Lambda Expression and Objects](https://www.nagarro.com/en/perspectives/post/26/lambda-expressions-in-java-8-why-and-how-to-use-them)

In Java, any lambda expression is an object as is an instance of a functional interface. We can assign a lambda expression to any variable and pass it like any other object. See the example below on how a lambda expression is assigned to a variable, and how it is invoked.

```java
@FunctionalInterface 
interface TaskComparator {
    public boolean compareTasks (int al, int a2); 
}
public class TaskComparatcrImpL {
    public static void main (String[] args) {
        TaskComparator myTasComparator = (int al, int a2) -> {return al > a2;};
        
        boolean result = myTasComparator.compareTasks(5, 2);
        System.out.println ( result );
        
        boolean result2 = myTasComparator.compareTasks(5, 10);
        System.out.println ( result2 );
    }
}
```

#### Stream API

> **_The Streams API will internally decompose your query to leverage the multiple cores on your computer._**

To summarize what we’ve learned so far, working with streams, in general, involves three things: 

 * A datasource (such as a collection) on which to perform a query
 * A chain of intermediate operations, which form a stream pipeline
 * One terminal operation, which executes the stream pipeline and produces a result 

```java
String lastItem = Stream.of(str.split("-")).reduce((first,last)->last).get();

Collections.sort(names, (s1, s2) -> s1.compareTo(s2));
Collections.sort( empList, Comparator.comparing( Employee::getCreationTime )
                                     .thenComparing( Employee::getName ));
```

Example: [Lesson: Aggregate Operations](https://docs.oracle.com/javase/tutorial/collections/streams/index.html)

```java
public class Person {

    public enum Sex {
        MALE, FEMALE
    }

    String name;
    LocalDate birthday;
    Sex gender;
    String emailAddress;
    
    // ...

    public int getAge() {
        // ...
    }

    public String getName() {
        // ...
    }
}
```
**Pipelines and Streams** « A pipeline is a sequence of aggregate operations. The following example prints the male members contained in the collection roster with a pipeline that consists of the aggregate operations filter and forEach:

```java
roster
    .stream()
    .filter(e -> e.getGender() == Person.Sex.MALE)
    .forEach(e -> System.out.println(e.getName()));
```
Compare this example to the following that prints the male members contained in the collection roster with a for-each loop:

```java
for (Person p : roster) {
    if (p.getGender() == Person.Sex.MALE) {
        System.out.println(p.getName());
    }
}
```

parallelism – there is an overhead in the added complexity of identifying and breaking out the units of work and then coordinating the parallel processing. Then there is also the issue of latency in reading the data – the savings found in using parallel cores for processing is to try to keep each CPU core busy all the time – which requires reading data as and when is needed without delay. 

Spliterator interface
A new interface added to java.util is the Spliterator, which as the name implies, is a new special kind of Iterator that can traverse a Collection
<br />
Spliterator itself does not provide the parallel processing behaviour. Instead, the Spliterator is there to support parallel traversal of the suitably partitioned parts of a Collection.

```java
List<String> stringList = new ArrayList<String>();
        stringList.add("Yash");
        stringList.add("M");

Stream<String> stream = stringList.stream();
stream.forEach( (string) -> { System.out.println("Contents : "+string); } );

// Exception in thread "main" java.lang.IllegalStateException: stream has already been operated upon or closed
Spliterator<String> splitIttr = stringList.spliterator();
System.out.println("Spliterator Char : "+ splitIttr.characteristics());

```

java.util.Collections « java.util.Spliterator « Example:

```java
public interface Iterable<T> {
    default void forEach(Consumer<? super T> action) {
        Objects.requireNonNull(action);
        for (T t : this) {
            action.accept(t);
        }
    }
    default Spliterator<T> spliterator() {
        return Spliterators.spliteratorUnknownSize(iterator(), 0);
    }
}

public interface Collection<E> extends Iterable<E> {

    @Override
    default Spliterator<E> spliterator() {
        return Spliterators.spliterator(this, 0);
    }
}

public interface List<E> extends Collection<E> {
    @snice1.8
    replaceAll(UnaryOperator<E> operator) {}
    sort(Comparator<? super E> c) {}
    
    @Override
    default Spliterator<E> spliterator() {
        return Spliterators.spliterator(this, Spliterator.ORDERED);
    }
}

public class ArrayList<E> extends AbstractList<E>
                          implements List<E>, RandomAccess, Cloneable, java.io.Serializable {
    @Override
    public Spliterator<E> spliterator() {
        return new ArrayListSpliterator<>(this, 0, -1, 0);
    }

    /** Index-based split-by-two, lazily initialized Spliterator */
    static final class ArrayListSpliterator<E> implements Spliterator<E> {
     //...
    }
}
```

```java
List<String> listItems = Arrays.asList("Lambdas", "Default Method", "Stream API", "Date API", "Lambdas");

System.out.println("Functional interface Predicate.");
Predicate<String> startsWith = names -> names.startsWith("D");

listItems.stream()
    .filter( endsWith )
    .forEach( System.out::println ); // .collect(Collectors.toList());
```

Sorting Techniques (Comparable-CompareTo(obj), Comparator-comapre(obj1, obj2) )

```java
public interface Comparable<T> {
    public int compareTo(T o);
}

@FunctionalInterface
public interface Comparator<T> {
    int compare(T o1, T o2);
    boolean equals(Object obj);

    default Comparator<T> reversed() {
        return Collections.reverseOrder(this);
    }
    default Comparator<T> thenComparing(Comparator<? super T> other) {
        Objects.requireNonNull(other);
        return (Comparator<T> & Serializable) (c1, c2) -> {
            int res = compare(c1, c2);
            return (res != 0) ? res : other.compare(c1, c2);
        };
    }
}
```

#### Nashorn is a JavaScript engine developed in the Java programming language by Oracle. It is based on the Da Vinci Machine and has been released with Java 8.

[Example](https://stackoverflow.com/a/49171551/5081877)

```java
ScriptEngineManager manager = new ScriptEngineManager();
ScriptEngine engine = manager.getEngineByName("JavaScript");

// Script Variables « expose java objects as variable to script.
engine.put("strJS", str);

engine.eval("print('Script Variables « expose java objects as variable to script.', strJS)");
```

#### [Date and Time APIs](https://www.nagarro.com/de/perspectives/post/28/java-8-new-date-and-time-api) : [Joda](https://github.com/js-joda/js-joda)

 * LocalDate – Day, month, year
 * LocalTime – Time of day only
 * LocalDateTime – Both date and time
 * ZonedDateTime - timezone specific
 * Duration is a time-based amount of time, such as '34.5 seconds'.
 * Period is a date-based amount of time in the ISO-8601 calendar system, such as '2 years, 3 months and 4 days'.

```java
// Preior to Java8
Date startDate = Calendar.getInstance().getTime();
System.out.println("Calendar : "+ startDate ); // Thu Apr 26 15:42:03 IST 2018

LocalTime java8 = LocalTime.now();
System.out.println("Java 8 : "+ java8); // 15:42:04.080
```
 
Instant and Duration: Example for [method execution time](https://stackoverflow.com/a/34086460/5081877).
```java
Instant start = Instant.now();
//...
Thread.sleep(5000);
//...
Instant end = Instant.now();
System.out.println(Duration.between(start, end));
```

-----

Examples:

```java
Integer[] intArray = {1, 2, 3, 4, 5, 6, 7, 8 };
List<Integer> listOfIntegers =
    new ArrayList<>(Arrays.asList(intArray));
    System.out.println("Sum of integers: " +
        listOfIntegers
            .stream()
            .reduce(Integer::sum).get());
```

[Figure 1](http://www.oracle.com/technetwork/articles/java/ma14-java-se-8-streams-2177646.html) illustrates the Java SE 8 code. First, we obtain a stream from the list of transactions (the data) using the stream() method available on List. Next, several operations (filter, sorted, map, collect) are chained together to form a pipeline, which can be seen as forming a query on the data.

![http://www.oracle.com/ocom/groups/public/@otn/documents/digitalasset/2179048.jpg](http://www.oracle.com/ocom/groups/public/@otn/documents/digitalasset/2179048.jpg)

##### Getting Started with Streams

Let’s start with a bit of theory. What’s the definition of a stream? A short definition is “a sequence of elements from a source that supports aggregate operations.” Let’s break it down: 

 * Sequence of elements: A stream provides an interface to a sequenced set of values of a specific element type. However, streams don’t actually store elements; they are computed on demand.
Source: Streams consume from a data-providing source such as collections, arrays, or I/O resources.
 * Aggregate operations: Streams support SQL-like operations and common operations from functional programing languages, such as filter, map, reduce, find, match, sorted, and so on. 
Furthermore, stream operations have two fundamental characteristics that make them very different from collection operations:

 * Pipelining: Many stream operations return a stream themselves. This allows operations to be chained to form a larger pipeline. This enables certain optimizations, such as laziness and short-circuiting, which we explore later.
 * Internal iteration: In contrast to collections, which are iterated explicitly (external iteration), stream operations do the iteration behind the scenes for you. 

![http://www.oracle.com/ocom/groups/public/@otn/documents/digitalasset/2179051.jpg](http://www.oracle.com/ocom/groups/public/@otn/documents/digitalasset/2179051.jpg)

---
