Java 8 ships with several new features but the most significant are the following:

 * Lambda Expressions − a new language feature allowing treating actions as objects
 * Method References − enable defining Lambda Expressions by referring to methods directly using their names
 * Optional − special wrapper class used for expressing optionality
 * Functional Interface – an interface with maximum one abstract method, implementation can be provided using a Lambda Expression
 * Default methods − give us the ability to add full implementations in interfaces besides abstract methods
 * Nashorn, JavaScript Engine − Java-based engine for executing and evaluating JavaScript code
 * Stream API − a special iterator class that allows processing collections of objects in a functional manner
 * Date API − an improved, immutable JodaTime-inspired Date API

#### [Functional Interface](http://www.baeldung.com/java-8-functional-interfaces#Functional)
All functional interfaces are recommended to have an informative @FunctionalInterface annotation.<br />
**Any interface with a SAM(Single Abstract Method - not matching a public method of java.lang.Object) is a functional interface, and its implementation may be treated as lambda expressions.**
```java
@FunctionalInterface
public interface BiFunction<T, U, R> {
	R apply(T t, U u);
}
```

#### Lambda Expressions

```
class LambdaExpression {
	main() {
		BiFunction<Integer, Integer, Integer> adder = LambdaExpression::add;
		Integer apply = adder.apply(10, 20);
		System.out.println("Apply : "+ apply);
	}
	public static int add(int a, int b){
		return a+b;
	}
}
```

#### Method References
Method references help to point to methods by their names. A method reference is described using :: (double colon) symbol. A method reference can be used to point the following types of methods −

 * Static methods (ContainingClass::staticMethodName)

```java
Class System {
 static PrintStream out;
}
Class PrintStream {
 println();
}

System.out::println method is a static method reference to println method of out object of System class.

Random random = new Random();
random.ints().limit(10).forEach(System.out::println);
``` 
 * Instance methods (containingObject::instanceMethodName)
 * Constructors using new operator (TreeSet::new)
```java
Stream<Integer> intStream = Stream.of(1,2,3,4);
Integer[] intArray = intStream.toArray(Integer[]::new);
```

#### 

```
parameter −> expression body
```
 
 
#### Stream API

```java
String lastItem = Stream.of(str.split("-")).reduce((first,last)->last).get();

Collections.sort(names, (s1, s2) -> s1.compareTo(s2));
Collections.sort( empList, Comparator.comparing( Employee::getCreationTime )
									 .thenComparing( Employee::getName ));

List<String> listItems = Arrays.asList("Lambdas", "Default Method", "Stream API", "Date API", "Lambdas");
System.out.println("Functional interface Predicate.");
Predicate<String> startsWith = names -> names.startsWith("D");

listItems.stream()
	.filter( endsWith )
	.forEach( System.out::println ); // .collect(Collectors.toList());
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




