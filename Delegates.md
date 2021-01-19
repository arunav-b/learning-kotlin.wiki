## 8. Delegation

> In delegation, two objects are involved in handling a request: a receiving object delegates operations to a delegate object. Kotlin inherently provides support for Delegation. In this section we'll take a look at it.
>
> **Inheritance vs Delegation:**
>
> - We should be using **_inheritance_** if we want an object of a class to be used in place of an object of another class.
> - We should be using **_delegation_** if we want an object of a class to simply make use of an object of another class.
>

### 8.a Delegation in Kotlin using `by`

- Kotlin requires the left side of the `by` to be an `interface`. The right side is an implementor of that `interface`.
- In the below example, `Manager` class routes all calls to `work()` and `takeVacation()` methods to `JavaProgrammer`
  which was specified when defining the `Manager` class.

    ```kotlin
        interface Worker{
            fun work()
            fun takeVacation()
        }
        
        class JavaProgrammer : Worker {
            override fun work(){
                println("Writing Java Code..")
            }
            override fun takeVacation(){
               println("Writing Java Code in vacation..")
            }
        }
        
        class Manager() : Worker by JavaProgrammer()
    ```

### 8.b. Delegating to a Parameter

- In the previous example, the `JavaProgrammer` is tightly coupled with the `Manager` class. Kotlin delegates also
  provides the flexibility to pass a parameter or property to which the called class can delegate to. Let's take a look
  at the below example -

    ```kotlin
        class Manager(val staff: Worker) : Worker by staff { 
            fun meeting() = println("organizing meeting with ${staff.javaClass.simpleName}") 
        }
    ```

- The constructor of the `Manager` class receives a parameter named `staff` which also serves as a property, due
  to `val` in the declaration.
- If the `val` is removed, `staff` will still be a parameter, but not a property of the class.
- Irrespective of whether or not `val` is used, the `class` can delegate to the parameter `staff`.

### 8.c. Dealing with Method Collisions

- A delegating class if it decides to implement one of the methods from the delegate class, it can do so. So when that
  particular method is called on the delegating class, then the method on the delegating class will be called.

- In case a delegating class is implementing multiple interfaces, and if there is a method collision in the two
  interfaces, then the delegating class must override that particular colliding method inside the class. If the method
  is not overridden inside the delegating class then we'll get a compilation error.

### 8.d. Caveats of Kotlin Delegation

- The delegating `class` implements the delegating `interface`, so a reference of the delegating `class` may be assigned
  to a reference of the delegating `interface`. Likewise, a reference of a delegating `class` may be passed to methods
  that expect a delegate `interface`.
  
    ```kotlin
        val manager = Manager(JavaProgrammer())
        val coder : JavaProgrammer = manager // ERROR: type mismatch
        val employee : Worker = manager // This is OK    
    ```
  
- Kotlin doesn't delegate to a property of an object but to the parameter passed to the primary constructor. If we change the property that's used as delegate from `val` to `var`, the behavior is going to be different. Let's look at the following example -

    ```kotlin
        interface Worker {
          fun work()
          fun takeVacation()
          fun fileTimeSheet() = println("Why? Really?")
        }
  
        class JavaProgrammer : Worker {
          override fun work() = println("Write Java")
          override fun takeVacation() = println("...code at the beach...")
        }
  
        class KotlinProgrammer : Worker {
          override fun work() = println("Write Kotlin")
          override fun takeVacation() = println("...branch at the ranch...")
        }    

        class Manager(var staff: Worker) : Worker by staff
   
        val manager = Manager(JavaProgrammer())
  
        println("Staff is ${manager.staff.javaClass.simpleName}") // Staff is JavaProgrammer 
        manager.work() // Write Java
  
        //Changing staff
        manager.staff = KotlinProgrammer()
        println("Staff is ${manager.staff.javaClass.simpleName}") // Staff is KotlinProgrammer 
        manager.work() // Write Java      
    ```
  
  - The delegate at the far right in `Manager` class declaration is a parameter and not a property. It is taking a parameter `staff` and assigning it to a member named `staff` (like, `this.staff=staff`). So there are two references to the given object - _**one held inside the class as backing field**_ and _**one held for the purpose of delegation**_. When we changed the property `staff` to an instance of `KotlinProgrammer`, though, we only modified the field, but not the reference to the delegate.
  - When we replaced the property `staff` with `KotlinProgrammer`, the originally assigned `JavaProgrammer` is no longer attached to the object as its property. But it can't be garbage collected as well because the delegate holds on it. _Thus a delegate's lifetime is same as object's lifetime_, though properties may come and go.

### 8.e. Delegating variables & properties

- When delegating properties, the delegated class needs to implement two functions `getValue()` and `setValue()`.

> For knowing more about the property type passed in the `getValue()` and `setValue()` methods, visit this part after learning reflection in Kotlin.

[Additional Reading](https://kotlinlang.org/docs/reference/delegated-properties.html)

[More Reading](https://learning.oreilly.com/library/view/programming-kotlin/9781680507287/f_0079.xhtml)

### 8.f. Built-in Standard Delegates in Kotlin

- **`lazy`** :
    - Deferring creation of objects or executing computations until the time the result is truly needed. The `lazy` function takes as argument a lambda expression that will perform the computation, but only on demand and not eagerly or immediately.
    - The `lazy` function by default synchronizes the execution of the lambda expression so that at most one thread can execute it.

- **`observable`** :
    - This is useful to observe or monitor changes to the value of a property.
    - The singleton object `kotlin.properties.Delegates` has an `observable()` convenience function to create a `ReadWriteProperty` delegate that will intercept any change to the variable or property it’s associated with. When a change occurs, the delegate will call an event handler you register with the `observable()` function.
    - The event handler receives three parameters - type `KProperty` which hold the metadata about the property, the old value, and the new value. It doesn’t return anything, i.e., it’s a `Unit` or `void` function.

- **`vetoable`** :
    - Unlike the handler registered with `observable`, whose return type is `Unit`, the handler we register with `vetoable` returns a `Boolean` result.
    - A return value of `true` means a favorable nod to accept the change; `false` means reject. The change is discarded if we reject.
    - Is used to reject changes to properties based on some rules or business logic.