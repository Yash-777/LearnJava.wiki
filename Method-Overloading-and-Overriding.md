##### [Polymorphism](https://docs.oracle.com/javase/tutorial/java/IandI/polymorphism.html)

The ability of a **`reference variable`** to change the behaviour according to what `object instance` it is holding.
<br />
The `@overriden` methods behaves differently on different objcet calls.

> Polymorphism allows you define one `interface` and have multiple `implementtations`.

There are two types of Polymorphism in Java

1. Compile time polymorphism (Static binding) – Method overloading
2. Runtime polymorphism (Dynamic binding) – Method overriding

 * **[Overloading Method Signatures](https://docs.oracle.com/javase/tutorial/java/javaOO/methods.html)** with in the same class has method's name same but with the different parameter types.

    The signature of the method declared as:
    ```
    methodName(parametersList y) 
    ```

 * **Over Ridding Method Declarations** form its parent class 

    _An instance method in a `subclass` with the **same signature and return type** as an instance method in the `superclass` overrides the `superclass's` method._ <sup>[Overriding and Hiding Methods](https://docs.oracle.com/javase/tutorial/java/IandI/override.html)</sup>
   
	```
	Method signature « It consists of method name and parameter list
		           (number of parameters, type of the parameters and order of the parameters). 
	accessModifier   « Cannot reduce the visibility of the inherited method from parent class
			   [Public, default, protected] 
	returnType       « must be same as its parent 
	throwsExceptionsList « its up to the child class code. it may throw or not
	```

     ```java
     public void M1() throws Ex { /* superclass */ }
     public void M1() { /* Child Valid */ }

     public void M2() { /* superclass */ }
            void M2() { /* Child should not use throws exception */ }
     ```
    accessModifier « Cannot reduce the visibility of the inherited method from parent class 
    > OverHiding: Static access from reference side.<br />
    > OverRiding: Instance access from constructor side.
     ```java
     accessModifier returnType methodName(paramtersList ...) throwsExceptionsList {
        methodBody
     }

     public void m1(int a) throws Exception {
        ...
     }
     ```

    > _Overriding method (method of child class) can throw unchecked exceptions, regardless of whether the overridden method(method of parent class) throws any exception or not. However the overriding method should not throw checked exceptions_
    >
    > _When overriding a method, you might want to use the `@Override` annotation that instructs the compiler that you intend to override a method in the `superclass`. If, for some reason, the compiler detects that the method does not exist in one of the `superclasses`, then it will generate an error._

	| Checked | Unchecked |
	| :-- | :-- |
	| Checked exceptions are checked at compile-time.(try-catch \| throws) | Unchecked exceptions are occurred at Runtime due to the bad data provided\|Interactions |
	| `SQLException`, `IOException-FileNotFoundException`, `ClassNotFoundException` | `NullPointerException`, `ArrayIndexOutOfBoundsException`, `ArithmeticException`, `NumberFormatException` |

    > NOTE: **Method arguments are passed by value** « Primitive arguments, such as an int or a double, are passed into methods by value. This means that any changes to the values of the parameters exist only within the scope of the method. When the method returns, the parameters are gone and any changes to them are lost.
