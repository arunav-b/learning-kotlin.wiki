## 4. Type Safety & Null Handling

### `Any`

- All classes in Kotlin extend from the base class `Any` similar to `Object` class in Java.
- Methods like `hashCode()`, `equals()` and `toString()` are already implemented in `Any`.
- In addition to these, `Any` has extension functions like `to()`, `let()`, `run()`,`apply()`, `also()`.  

### `Nothing`

- When a function returns nothing, the corresponding return type in Kotlin is `Nothing`. There is nothing similar in Java.
- `Nothing` actually returns nothing, not even `void` (or `Unit` in Kotlin). `Nothing` is literally deeper than `void`.
- `Nothing` can be substituted for any class (`Int`, `Double`, etc).
- When used as a function return type that means that the function call will result in an exception.

    ```kotlin
      fun computeSqrt(n: Double): Double { 
          if(n >= 0) {
              return Math.sqrt(n) 
          } else {
              throw RuntimeException("No negative please") 
          }
      }
    ```
- In the above example `if` returns `Double`, but the `else` throws an Exception.

### `null` Handling

- By default all objects in Kotlin is defined as not nullable unless specified otherwise. Every non-nullable Koltin object have a nullable counterpart. The nullable types have a `?` suffix.
- Kotlin does `null` check during compile time -
    - If the return type of a function is not defined as nullable and the function is returning `null`, the Kotlin code doesn't compile and throws an error.
    - If `null` is passed in a function parameter when the parameter in the function is defined as not nullable.
- **Safe-Call `(?.)` Operator**: The `null` check and call to a method or property can be merged in a single step using the `?.` operator. If the reference is `null`, the safe-call operator will result in `null`, otherwise the result will be the result of the method call or property.

    ```kotlin
      fun getNickName(name: String?) : String? {
          return name?.reversed()?.toUppercase()
      }
    ```
  
- **Elvis `(?:)` Operator**: If we want to return something instead of `null`, when the reference is `null`, we can do that using the Elvis operator.

    ```kotlin
      fun getNickName(name: String?): String {
          return name?.reversed()?.toUppercase()?:"What's there in a name ?"
      }
    ```
 
- **Unsafe Assertion `(!!)` Operator**: It is NOT advisable to use this operator. This operator tells Kotlin compiler that it doesn't have to do any `null` check on a particular reference during compile time. If that reference is `null` during runtime and we are calling a method or property on that reference then that will result in a `NullPointerException` at runtime.

    ```kotlin
      fun getNickName(name: String?): String {
          return name!!.reversed().toUppercase()
      }
    ```

### Type Checking & Casting

- **Smart Casts:**

    - Using the `is` operator we can do type-checking in Kotlin.
    - We can check whether an object conforms to a given type at runtime by using the `is` operator or its negated form `!is`
    - Once Kotlin determines the type during compile-time, Kotlin does a smart cast wherever possible.
    - The Kotlin compiler tracks `is`-checks and explicit casts for immuatable values and automatically inserts safe-casts

        ```kotlin
            fun demo(x: Any) {
                if (x is String) {
                    print(x.length) // x is automatically cast to String
                }
            }
        ```
    
    - The compiler is smart enough to know a cast to be safe if a negative check leads to a return

        ```kotlin
            if (x !is String) return            
            print(x.length) // x is automatically cast to String
        ```
              
    - or in the right-hand side of `&&` and `||`

        ```kotlin
            // x is automatically cast to string on the right-hand side of `||`
            if (x !is String || x.length == 0) return
        ```
      
    - Such smart casts work for when-expressions and while-loops as well
    
        ```kotlin
            when (x) {
                is Int -> print(x + 1)
                is String -> print(x.length + 1)
                is IntArray -> print(x.sum())
            }
        ```  

- **Explicit Casts:**

    - Similarly, once an object reference is not `null`, it can apply smart casts to automatically cast a nullable type to a non-nullable type, saving an explicit cast. 
    
        ```kotlin
        fun whatToDo(dayOfWeek: Any) = when (dayOfWeek) {
          "Saturday", "Sunday" -> "Relax"
          in listOf("Monday", "Tuesday", "Wednesday", "Thursday") -> "Work hard" 
          in 2..4 -> "Work hard"
          "Friday" -> "Party"
          is String -> "What?"
          else -> "No clue"
        }
        ```
    - Using the `as` and `as?` operator we can do explicit type-casting in Kotlin. This might be required when Kotlin compiler is unable to do a smart cast.
    - In Kotlin there is nothing as implicit casting. It either has to be a smart cast or an explicit cast.
