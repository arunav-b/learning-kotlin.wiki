## 9. Functional Programming with Lambdas

> We'll get functional in this section. Learn about some key concepts how Kotlin supports functional programming.

### 9.a. Higher Order Functions

- A higher order function is a function that takes a function as an argument, or return a function.

### 9.b. Lambda Expressions

- **Passing Lambdas to higher-order functions**: In Kotlin, lambda expressions are expressed with "`->`", similar to
  Java. In the below example `2 until n` returns an `IntRange` class. The class has a method `none()` that takes
  a `Predicate` and returns `false` if the `Predicate` is evaluated as `true` and vice-versa.

    ```kotlin
        fun isPrime(n: Int) = n==1 || (n > 1 && (2 until n).none({ i: Int -> n % i == 0 }))
    ```

- **Implicit Parameter - `it`**: For single parameter in a lambda expression, we don't have to explicitly define the
  parameter in the lambda expression and instead, we can refer to the parameter as `it` in the body of the expression.
  Let's see an example -

    ```kotlin
        someFunc(3, {x -> x*x})
        someFunc(3, {it * it})
    ```

- **Receiving Lambdas**: Let's take a look at a function that takes a lambda as a parameter.

    ```kotlin
        fun actionFromOneTo(action: (Int) -> Unit, n: Int) = (1..n).forEach {action(it)}
    ```

- **Lambda as Last Parameter - Dropping the brackets**: When the last or the only parameter of a function is a function,
  then when calling the higher-order function, the function parameter can be passed outside the parentheses of the
  function call

    ```kotlin
        operation(5) { it * it }
    ```

- **Function References**: In Kotlin, method references are denoted as `::`, similar to Java. We can pass a method
  reference or a lambda expression to a function that accepts a function as an argument.

- **Function returning functions**: A function returning a function is also a higher-order function. This might come in
  handy when we have multiple lambdas with same functionality but varies on some parameter. We can extract that
  particular lambda and return it from another function, but provide some parameter on which that lambda will work on.
  Let's look at the following function -

    ```kotlin
        fun predicateOfLength(length: Int): (String) -> Boolean { 
          return { input: String -> input.length == length }
        }
        println(names.find(predicateOfLength(5)))  
        println(names.find(predicateOfLength(4)))
    ```

### 9.c. Lambdas & Anonymous Expressions

- We can pass functions with no names as a parameter to higher-order functions. These are called _anonymous functions_.
- Instead of lambdas we can use anonymous functions. But because of its verbosity it should be avoided in most cases,
  except for some cases which we'll discuss in following sections.
- The `return` keyword is required for block-body anonymous functions that returns a value.
- The `return` will always return from the anonymous function and not from the encompassing function.

    ```kotlin
        val checkLength5 = fun(name: String): Boolean { return name.length == 5 }
    ```

### 9.d. Closures & Lexical Scoping

- A lambda is stateless; the output is dependent on the inputs parameters.
- A lambda expression or anonymous function (as well as a local function and an object expression) can access its
  closure, i.e. the variables declared in the outer scope, also known as **lexical scoping**.
- Sometimes we want to depend on external state. Such a lambda is called a **closure** — that’s because it closes over
  the defining scope to bind to the properties and methods that aren’t local.
- The variables captured in the closure can be modified in the lambda, but this should be avoided.

    ```kotlin
        val factor = 2
        val doubleIt = { e: Int -> e * factor }
    ```

> **Note**
>
> - In lambdas as well we can use object destructuring.
> - Keep closure as pure functions to avoid confusion and to minimize errors

[Additional Reading](https://kotlinlang.org/docs/reference/lambdas.html)

### 9.e. Labeled and Non-local`return`

By default, lambdas aren’t allowed to have the `return` keyword, even if they return a value. This is a significant
difference between lambdas and anonymous functions - the latter is required to have return if returning values and it
signifies only a return from the immediate lambda and not the outer calling function.

#### Labeled `return`

- In order to return from an enclosing lambda, we can use _labeled_ `return`, i.e., `return@myLabel` where `myLabel` is
  some label that we can create using syntax `myLabel@`.
- We can also use implicit label, i.e., name of the function to which the lambda is passed.
- Prefer explicit labels over implicit as it makes the intention clear and code more readable.
- In the below example, the label `myLabel` behaves as a `continue` statement as in case of imperative programming.

    ```kotlin
        fun caller() {
            (1..5).forEach { i ->
                invokeWith(i) myLabel@{ 
                    if (it == 2) {
                        return@myLabel // Return without a label will not be allowed here
                    }
                }
            }
        }    
    ```

#### Non-local `return`

- Non-local `return` is useful to break out of the current function that's being implemented, right from within a
  lambda.
- Non-local returns, i.e., `return` from a lambda function is allowed only when the function in which lambda expression
  is invoked is an `inline` function. In the below example `forEach()` is an `inline` function.

    ```kotlin
        fun containingFunction(){
            val numbers = 1..100
            numbers.forEach{
                if(it % 5 == 0) return
            }
            println("After forEach")
        }
    ``` 

> **Recap:**
>
> - `return` is **not allowed by default** within lambdas.
> - We may use a **labeled return** to step out of the encompassing lambda.
> - Use of **non-local `return` to exit from the encompassing function** being defined is possible only if the function to which the lambda is passed is defined with **`inline`**.
> - When a local `return` is called from an **anonymous function** it returns to the enclosing function and not to the outer function.

### 9.f. Inlining Functions with Lambdas

#### `inline` functions

- Functions prefixed with `inline` are inline functions.
- When bytecode is generated for `inline` functions, the body of the function is copied to the place from where the
  actual function call is done. This reduces the call stack.
- Performance can be improved for functions by making it `inline`, if they have another function as a parameter.
- `inline` functions without function as parameters will not have performance improvement.
- When an exception is thrown from an `inline` function the stacktrace doesn't show the function separately.

#### Selective `noinline`

- A particular lambda-function parameter in `inline` function can be made non-inline by prefixing the parameter
  with `noinline`.
- We can use the `noinline` keyword only on function parameters and the function is itself marked as `inline`.
- The will be no stack call optimization if the function parameter is marked as `noinline`.  
- We cannot reference the function parameter with another variable inside an `inline` function. If the function
  parameter is declared as `noinline` then this is possible.
  
#### `crossinline` Parameters

- By default the functions defined as parameters in an `inline` function is also `inline` unless specified otherwise.
- Lets look at the following scenario -
  
  _An `inline` function is accepting a function (by default `inline`) as a parameter, and is not invoking the passed-in function inside the function body but rather passing it to another function or returning back to the calling function._
    - In such a scenario, the Kotlin compiler will be in conflict and give a compilation error. In order to overcome this there are 2 options -
      - i. Make the particular function that is passed as parameter to the `inline` function as `noinline`.
      - ii. The other option is to make the function parameter `crossinline`. This will make the function to be called as `inline` wherever it will be invoked.

- A non-local `return` is not allowed in a lambda that is passed as a `crossinline` parameter.


> **Recap:**
> 
> - `inline` performs inline optimization, to remove function call overhead. 
> - `crossinline` also performs inline optimization, not within the function to which the lambda is passed, but wherever it is eventually called. 
> - Only lambdas passed for parameters not marked `noinline` or `crossinline` can have non-local `return`.

[Additional Reading](https://kotlinlang.org/docs/reference/inline-functions.html)