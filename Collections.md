## 3. Collections

> We'll explore different types of collections in Kotlin, including 
> - Tuples - Pair & Triple
> - Array
> - List
> - Set
> - Map

- Kotlin does not have its own collections. What it has is some interfaces on top of Java collections - 
    - Mutable 
    - Immutable

- Collections are 
    - List
    - Array (including equivalent primitive type)
    - Set
    - Map
    - HashMap
    - HashSet, etc...
    
- Use Kotlin helper functions when working with Collections. It automatically determines which class to call. For example when defining an empty list using `emptyList<>()`, it uses `kotlin.collections.EmptyList`, whereas when defining using `Arrays.asList()` it uses `java.util.Arrays$ArrayList`

![collections](https://github.com/arunav-b/learning-kotlin/blob/master/images/collections.png "collections")

### 3.a Tuples - `Pair` & `Triple`

- Tuples are sequences of objects of small, finite size.
- `Pair` is a tuple of size two and `Triple` is a tuple of size three.
- Both `Pair` & `Triple` are immutable. For mutability we can use `Array`.

    ```kotlin
       println(Pair("Tom", "Jerry"))
       println(Triple("Tom", "Dick", "Harry"))    
    ```

### 3.b. Arrays

- Example of Array

    ```kotlin
        // Array of Strings
        val friends = arrayOf("Sanjoy", "Kaushik", "Ayon", "Debanjan")
        println(friends::class)
        println(friends.javaClass)
        println("${friends[0]}, ${friends[1]}, ${friends[2]}, ${friends[3]}")
    ```

[Arrays](https://learning.oreilly.com/library/view/programming-kotlin/9781680507287/f_0044.xhtml)

### 3.c. Lists

- Example of List

    ```kotlin
        val fruits: List<String> = listOf("Apple", "Banana", "Grape")
        println(fruits) //[Apple, Banana, Grape]
    
        // Using the `index` operator to fetch from list
        println("${fruits[0]} == ${fruits.get(0)}")
    
        // Using the `in` operator to check if a value exists in list
        println("Apple" in fruits)
        println(fruits.contains("Apple")) // Same as the line above
    ```

[Lists](https://learning.oreilly.com/library/view/programming-kotlin/9781680507287/f_0045.xhtml)

### 3.d. Sets

- Example of Set

    ```kotlin
        val fruits: Set<String> = setOf("Apple", "Banana", "Apple")
        println(fruits) //[Apple, Banana]
    ```

[Sets](https://learning.oreilly.com/library/view/programming-kotlin/9781680507287/f_0046.xhtml)

### 3.e. Maps

- The key-value pairs are created using the `to()` extension function, available on any object in Kotlin. 
- Using `mapOf()`, that takes a vararg of `Pair<K, V>`, we can create a map of key-values of different objects.

    ```kotlin
        val products = mapOf("PID1" to "Phone", "PID2" to "Watch", "PID3" to "Laptop")
        println(products)
        println(products.size)
    
        println(products.containsKey("PID1")) //true
        println(products.containsValue("Tablet")) //false
        println(products.containsValue("Watch")) //true
        println(products.contains("PID2")) //true - Checks if the key is present in the map
        println("PID3" in products) //true - Checks if the key is present in the map
    
        val unknownProduct: String? = products.get("PID4")  // Using the get() method to fetch a value from map
        println("unknownProduct=$unknownProduct")
    
        val someProduct: String? = products["PID1"]  // Using the index operator [] to fetch a value from map
    
        // Iterating over products
        for (product in products)
            println("${product.key} --> ${product.value}")
    
        // Iterating over the destructed map of products
        for ((pid, product) in products)
            println("$pid --> $product")  
    ```

[Maps](https://learning.oreilly.com/library/view/programming-kotlin/9781680507287/f_0047.xhtml)


[Additional Reading](https://kotlinlang.org/docs/reference/collections-overview.html)
    
### 3.f. Collection Common Operations

- Common operations are available for both read-only and mutable collections. Common operations fall into these groups:
    - [Transformations](https://kotlinlang.org/docs/reference/collection-transformations.html)
    - [Filtering](https://kotlinlang.org/docs/reference/collection-filtering.html)
    - [plus and minus operators](https://kotlinlang.org/docs/reference/collection-plus-minus.html)
    - [Grouping](https://kotlinlang.org/docs/reference/collection-grouping.html)
    - [Retrieving collection parts](https://kotlinlang.org/docs/reference/collection-parts.html)
    - [Retrieving single elements](https://kotlinlang.org/docs/reference/collection-elements.html)
    - [Ordering](https://kotlinlang.org/docs/reference/collection-ordering.html)
    - [Aggregate operations](https://kotlinlang.org/docs/reference/collection-aggregate.html)
    - [Write Operations](https://kotlinlang.org/docs/reference/collection-write.html)
    - [List Operations](https://kotlinlang.org/docs/reference/list-operations.html)
    - [Set Operations](https://kotlinlang.org/docs/reference/set-operations.html)
    - [Map Operations](https://kotlinlang.org/docs/reference/map-operations.html)
    
- Some of the more frequently used operations are - 
    - `forEach`
    - `map`
    - `filter`
    - `reduce`
    - `flatMap`
    - `take`, etc...

[Additional Reading](https://kotlinlang.org/docs/reference/collection-operations.html)
