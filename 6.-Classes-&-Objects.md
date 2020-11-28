## 6. Classes & Objects

> Kotlin is an object oriented language and it supports all the different features of object-oriented programming. In this section, we'll get started with the OO concepts in Kotlin.

### 6.a. Objects & Singletons

- In Kotlin we can directly create an object without creating a class.
- Provides an easy way to create singletons.
- Objects in an expression are initialized immediately, whereas object declarations are lazily instantiated.
- We can add methods to objects as well, but in most of the scenarios we'll use a class to do this.  

    ```kotlin
        object Circle {  // This is treated as an object declaration or singleton
            var radius = 2
        }
  
        fun draw(){
            var rectangle = object { // This is treated as object expression
                val length = 10
                val breadth = 7 
            }
            println("Drawing Rectangle of length ${rectangle.length} and breadth ${rectangle.breadth}")
            println("Drawing Circle of radius ${Circle.radius}")
        }
    ```

- With a slight change, anonymous objects can be useful as implementors of interfaces, i.e., as anonymous inner classes like in Java. Between the `object` keyword and the block `{}`, we can mention the names of the interfaces we’d like to implement, comma separated.

- In this below example, the anonymous inner class (object) is implementing more than one interfaces - `Runnable` and `AutoCloseable`, but returns `Runnable` as the return type. 

    ```kotlin
        fun createRunnable(): Runnable = object: Runnable, AutoCloseable {
            override fun run() { println("I m running...") }
  
            override fun close() { println("I m closing...") }  
        }             
    ``` 
  
- If the interface implemented by the anonymous inner class is a single abstract method interface (what Java 8 calls a functional interface), then we can directly provide the implementation without the need to specify the method name, like so:

    ```kotlin
        fun createRunnable(): Runnable = Runnable { println("You called...") }
    ```

> **Top-level functions vs Singletons**  
>
> - If a group of functions are _high level, general, and widely useful_, then placing them directly within a package as _top-level functions_ make sense. 
> - If on the other hand, a few functions are more _closely related_ to each other than the other functions, then place them within a _singleton_. 
> - If a group of functions needs to rely on state, you can place that state along with those related functions in a singleton, although a class may be a better option for this purpose. 
> - **Caution**: Placing _mutable state in a singleton_ may cause issues in multithreaded applications.

### 6.b. Classes

- `class`:  
    - Classes can be defined with or without any `{}`.
    - By default, access to a `class`, its members and its `constructor` is `public`.
    - To create instances of classes, we can simply call the Class using the className. There is no `new` keyword in Kotlin.
    - Classes have _properties and not fields_. 
    - Properties can be defined as `val` or `var`.
    - **All properties needs to be _initialized_ if they are not passed using constructor**.
    - If a parameter passed inside constructor is _not defined as_ `val` or `var`, _it can still be a parameter, but not a property_ of the class.
    - We can define member functions inside classes similar to how we defined functions. It will have access to all the properties inside the class.
    - We can create custom getters and setters inside Kotlin classes by using the `get()` and `set()` methods with each properties.
    - `field` is a special keyword in Kotlin that is used to set a value to a property.    
    - The full syntax for declaring a property is 
 
    ```kotlin
      var <propertyName>[: <PropertyType>] [= <property_initializer>]
          [<getter>]
          [<setter>]
    ``` 
    
    - Example of a Kotlin class 

    ```kotlin
        class Employee(val id: Int = Random.nextInt().absoluteValue, val name: String, val yearOfBirth: Int) {
            var age: Int = 0
                get() = Calendar.getInstance().get(Calendar.YEAR) - yearOfBirth
            var ssn: String = ""
                set(value) {
                    field = value
                }
        }
    ```

> **Backing Field** 
>
> - In Kotlin we never define fields — **_backing fields_** are synthesized automatically, but only when necessary. _If you define a field with both a custom getter and custom setter and don’t use the backing field using the_ `field` _keyword, then no backing field is created._ If you write only a getter or a setter for a property, then a backing field is synthesized.
>
> - Since Kotlin synthesizes fields internally, it doesn’t give access to that name in code. We may refer to it using the keyword `field` only within getters and setters for that `field`.

    
- `init`:
    - We can initialize properties inside an `init{}` block of code inside the class. 
    - A class may have zero or more `init` blocks. 
    - These blocks are executed as part of the primary constructor execution. The order of execution of the `init` blocks is top-down. 
    - Within an `init` block we may access only properties that are already defined above the block. 
    - Since the properties and parameters declared in the primary constructor are visible throughout the class, any `init` block within the class can use them. But to use a property defined within the class, we’ll have to write the `init` block after the said property’s definition.
    - An ideal practise will be to first declare the properties at the top, then write one `init` block, but only if needed, and then implement the secondary constructors (again only if needed), and finally create any methods that may be needed.
         
    ```kotlin
        class Car(val year: Int, var theColor: String) {
            var mileage: Int = 100
            var color = theColor
                // Custom Setter for color property. We can give any name to the parameter of the setter (value)
                set(value) {
                    if (value == "")
                        throw Exception("ERROR: Color cannot be blank")
                    field = value
                }
            init {
                  if (year > 2020) { 
                      mileage = 0 
                  }
            }
            override fun toString() = "year=$year, color=$color, mileage=$mileage "
        }          
    ```


[Additional Reading on Classes](https://kotlinlang.org/docs/reference/classes.html)
    
[Additional Reading on Properties](https://kotlinlang.org/docs/reference/properties.html)

[Additional Reading on Access Modifiers](https://kotlinlang.org/docs/reference/visibility-modifiers.html)
                
### 6.c. Constructors
    
- Constructor properties can have **default** or **named** parameters similar to functions.
- Secondary constructors can be created by using the `constructor` keyword. 
- If the class has a primary constructor, each secondary constructor needs to **delegate to the primary constructor**, either directly or indirectly through another secondary constructor(s) using the `this` keyword.
- Properties cannot be defined in secondary constructors. Hence `var` or `val` is not allowed inside secondary constructors.

    ```kotlin
          class Person(val first: String, val last: String) { 
              var fulltime = true
              var location: String = "-"
              constructor(first: String, last: String, fte: Boolean): this(first, last) { 
                  fulltime = fte
              }
              constructor(first: String, last: String, loc: String): this(first, last, false) { 
                  location = loc
              }
              override fun toString() = "$first $last $fulltime $location" 
          }
    ```
    
### 6.d. `inline` classes

- `inline` classes provides the benefit of classes at compile time, but we can also get the benefits of using a primitive at runtime — the `inline` class is transformed into a primitive in the bytecode.
- `inline` classes may have properties and methods and may implement interfaces as well. 
- Under the hood, methods will be rewritten as static methods that receive the primitive types that are being wrapped by the inline class. 
- `inline` classes are required to be final and aren't allowed to extend from other classes.

    ```kotlin
        inline class SSN(val id: String) {
            fun receiveSSN(ssn: SSN) {
                println("Received $ssn")
            }
        }
    ```

### 6.e. `companion` objects

- `companion` objects are singletons defined within a class — they’re singleton companions of classes.  
- They may implement interfaces and may extend from base classes, and thus are useful for code re-usability.
- The members of the companion object of a class can be accessed using the class name as reference.
- We can access the companion of a class using `.Companion` on the class. The name `Companion` is used only if the companion object doesn’t have an explicit name.

    ```kotlin
        companion object {
            var tires = 4
        }
        val ref = Car.Companion // Referenced as .Companion
         
        companion object Wheels { 
            var tires = 0
            //...
        }
        val wheels = Car.Wheels
    ```

- We can use companion object as a factory by providing a private constructor to the class. We can then provide one or more methods in the companion object that creates the instance and carries out the desired steps on the object before returning to the caller.

    ```kotlin
        class MachineOperator private constructor(val name: String) {
        
            fun checkin() = checkedIn++
            fun checkout() = checkedIn--
        
            companion object {
                var checkedIn = 0
                fun minimumBreak() = "15 minutes every 2 hours"
        
                fun create(name: String): MachineOperator {
                    val instance = MachineOperator(name)
                    instance.checkin()
                    return instance
                }
            }
        
            override fun toString() = "${checkedIn}"
        }
    ```

- **Caution**: Placing _mutable properties within companion objects_ may lead to thread-safety issues in multithreaded scenarios.  


### 6.f. `data` Classes

- In order to reduce verbose code, Kotlin has `data` classes which automatically derives -
    - `equals()` / `hashCode()`
    - `toString()`
    - `copy()`
- We can `override` and provide explicit implementations of `equals()`, `hashCode()` or `toString()` in the `data` class body.    
- Data classes must fulfill the following requirements -
    - The primary constructor needs to have at least one parameter
    - All primary constructor parameters need to be marked as `val` or `var`
    - Data classes cannot be abstract, open, sealed or inner
- Data classes have `copy()` function, which can be used to copy an object altering some of its properties, but keeping the rest unchanged.
-  It also creates special methods that start with the word `component` — `component1()`, `component2()`, and so on, to access each property defined through the primary constructor, generally referred to as `componentN()` method.
- Any property defined within the class body `{}`, if present, will not be used in the generated `equals()`, `hashCode()`, and `toString()` methods. Also, no `componentN()` method will be generated for those.
- Unlike the other methods, the `copy()` method includes any property defined within the class, not just those presented in the primary constructor

    ```kotlin
      data class EmployeeData(var id: Int, var name: String, var email: String) {
          override fun toString(): String {
              return super.toString()
          }
      }
  
      fun main() {
          val e1 = EmployeeData(1, "Ram", "ram@gmail.com")
          val e2 = EmployeeData(2, "Shyam", "shyam@gmail.com")
          val e3 = e1.copy(email = "ram2@gmail.com")
      }    
    ```

> Destructuring in Data Classes
>
> - The main purpose of the `componentN()` methods is for destructuring. Any class, including Java classes, that has `componentN()` methods can participate in destructuring.
> - To destructure, we have to extract the properties in the same order as they appear in the primary constructor.
> 
>    ```kotlin
>        val (id, _, name) = employee
>        println("Employee Id=${id}, Employee Name=${name}")    
>    ```
>
> - The destructuring of data classes in Kotlin comes with a significant limitation. In JavaScript, object destructuring is based on property names, but, sadly, Kotlin relies on the order of properties passed to the primary constructor. If a developer inserts a new parameter in between current parameters, then the result may be catastrophic.

### 6.g. `enum` Classes

- Enum classes are used for creating a bunch of enumerated values. 
- We can customize and iterate over them as well.
- Each `enum` constant is an object. Enum constants are separated with commas.
- Enum constants can override base methods.
- **When enum class has any members, the enum constants must be separated from the member definitions with a semicolon.**

    ```kotlin
        enum class ProtocolState {
            WAITING {
                override fun signal() = TALKING
            },
            TALKING {
                override fun signal() = WAITING
            };
            abstract fun signal(): ProtocolState
        }
    ```