##### Programs

 * [Find all the missing number(s)](https://codereview.stackexchange.com/q/48756/168515)
```java
Input:
int array[] = { 0, 1, 2, 3, 4, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15, 18, 20, 21, 23 };

Output:
Missing number(s): 5, 16, 17, 19, 22.
```
[Example]():
```java
List list = new ArrayList();
// To get least and highest value sort array
Arrays.sort( arr );
int least = array[0], highest = arrar[ array.length - 1 ]

list.add( ... ); // For each 0 - 23

list.remove( array[0] );  // For each of array and remove from list.

list.removeAll(Arrays.asList( array ));
//Java 8
list.removeIf(s -> s.equals( 1 )); // removes all instances, not just the 1st one
```

 * [Finding repeating numbers in an array](https://codereview.stackexchange.com/a/18939/168515)

```java
int[] numbers = { 1, 5, 23, 2, 1, 6, 3, 1, 8, 12, 3 };
Arrays.sort(numbers);

for(int i = 1; i < numbers.length; i++) {
  if(numbers[i] == numbers[i - 1]) {
    System.out.println("Duplicate: " + numbers[i]);
  }
}
```

 * [To find repeated Character's in a String](https://codereview.stackexchange.com/a/193433/168515)

```java
Map<Character, Integer> map = new LinkedHashMap<Character, Integer>();
for (char c : str.toCharArray()) {
  map.merge(c, 1, (prevValue, newValue) -> prevValue + newValue );
}
int maxValueInMap = Collections.max( map.values() );
for (Entry<Character, Integer> entry : map.entrySet()) {
  if ( entry.getValue() == maxValueInMap ) {
   System.out.format("Char ['%s'] repeated %d times\n", entry.getKey(), maxValueInMap);
  }
}
```

 * Factorial Function [n! = n × (n−1)!], Print 1-50 numbers with out using any loops.

Example: 5! = 5 * 4 * 3 * 2 * 1
```java
public static int factorial(int n) {
  if( n==0 || n==1 ) {
    return 1;
  } else {
    return n * factorial(n-1);
  }
}
public static void recurciveMethod( int val ) {
  System.out.println( val );
  if( val < 100 ) {
    recurciveMethod( ++val );
  }
}
```

 * [Fibonacci series]()
Sum of the two preceding numbers. The simplest is the series 0, 1, 1, 2, 3, 5, 8, etc.

```java
int x = 0, y = 1;
for(int i=0; i<10; i++) {
  z = x + y;
    System.out.println(z);
  x = y;
  y = x;
}
```

 * Perfect Number and Armstrong Number.
perfect number, a positive integer that is equal to the sum of its proper divisors. 
<br />The smallest perfect number is 6, which is the sum of 1, 2, and 3

 ##### Core Java

 * [String, StringBuffer, and StringBuilder](https://stackoverflow.com/a/47454051/5081877)

**intern()** « Before saving in String Constant Pool(SCP) it invokes intern() method to check object availability with same content in pool using equals method. If String-copy is available in the Pool then returns the reference. Otherwise, String object is added to the pool and returns the reference.
<br />**hash()** « String @override hash() of Object class to generate same hash code for sequence of characters.
<br />**`equals and ==`** « `==` operator is to check the hash code where as `equals()` method is to check the content of a String.
<br />**immutable** « 

<br /> [What's the difference between length and length()](https://stackoverflow.com/questions/8675629/whats-the-difference-between-length-and-length)
```java
int[] myArray = new int[10];
String myString = "hello world!";
List<int> myList = new ArrayList<int>();

myArray.length    //gives the length of the array
myString.length() //gives the length of the string
myList.size()     //gives the length of the list
```

> String reverse program.
```java
char[] charArray = reverse.toCharArray();
IntStream.range(0, charArray.length).map(i -> charArray[charArray.length - 1 - i]).toArray();
System.out.println("Reverse Stream Array : "+ Arrays.toString(charArray));
```

 * Collections
 HashMap, ConcurentHashMap, SynchronisedHashMap, UnmodifiableHashMap
<br />HashTable
<br />Push and Pop method classes in List

 * [Basics of linked list data structure in Java](http://javarevisited.blogspot.in/2015/02/simple-junit-example-unit-tests-for-linked-list-java.html)
  ![](https://2.bp.blogspot.com/-RrdZ2DGeN6I/VNnqeb9F79I/AAAAAAAACec/6kNDbBUnxMw/s1600/linked%2Blist%2BImplementation%2Bin%2BJava.jpg)
  
  * [Disadvantages LinkedList Java Example](http://javahonk.com/disadvantages-linkedlist-java-example/)
  
  ![](http://javahonk.com/wp-content/uploads/2016/09/2016-09-27-20_31_25-linkedlist.png)
