
## Kotlin Basic

### _Var and Val_

<details>
<summary><strong>What is the difference between Var and Val.</strong></summary>  
We can delcared variable in kotlin through Var and Val the key diffence b/w them is

 - **Var** - is Multable in nature means after delcaration we can change variable value
```kotlin
val name: String = "Vishal"
val age = 30  // Type inference (Int)
```

 - **Val** - is InMultable in nature means after delcaration we cannot change variable value
```kotlin
var score: Int = 100
score = 120  // Allowed
```

 
</details>

<details>
<summary><strong>What is const what is the different B/w val and const.</summary></strong>

</details>


<details>
<summary><strong>Different types of classes</summary></strong>

Different type of classes in kotlin are 
1. Normal/Regulare class
2. DataClass
3. [Singleton/Object Class](#singletonobject-class)
4. Abstract class
5. Interface 
6. Sealed Class
7. Enum Class
8. Companion Class

</details>


<details><summary>
<a id="singletonobject-class"></a>
<strong>Singleton/Object Class
</strong></summary>


```kotlin
object Database {
    fun connect() {
        println("Connected to the database")
    }
}
```
</details> 

	
<details>
<summary><strong>Different type of Functions</summary></strong>

1. Normal regular function
2. Single Expression function
3. Inline function
4. High-order function
5. Lamda function
6. extension function
7. Default parameter 
8. Named argument 
  
</details>
  
<details>
<summary><strong>What are Access Modifiers</summary></strong>

- Public 
- Protected
- Private
- Internal 

| Modifier   | Scope                     | Access in Subclass | Access Outside Class | Access Outside Module |
|-----------|--------------------------|--------------------|----------------------|----------------------|
| **public**   | Everywhere               | ✅ Yes             | ✅ Yes               | ✅ Yes               |
| **private**  | Within class/file        | ❌ No              | ❌ No                | ❌ No                |
| **protected** | Within class & subclass | ✅ Yes             | ❌ No                | ❌ No                |
| **internal**  | Within the same module  | ✅ Yes             | ✅ Yes               | ❌ No                |

</details>



### _OOPS in Kotlin_

- **Different types of classes**
- **Different type of Functions**
- **Variables, Access Modifiers**
- **What is an Init block in Kotlin**
- **Any, Nothing, Unit,Type-Alis, Inline value class**
- **run let with also apply lazy lateinit**
- **What is destruction in kotlin android**
- **What is an Init block in Kotlin**




   _**====> OOPS Practical <====**_


### _Kotlin Functions_

- **What is Extension functions.**
- **What is inline function.**
- **What are scope functions.**
- **What is infix function.**
- **What is High order function in kotlin**

====> Function Practical<====

- **Create inline funtion and use that**
- **Create any String extension funtion and use that**
- **Create Lambda function to validate string length is 10**
- **Create Lambda function to sum the list of Integer**
- **Write a string Extension function with a return Vovel are present or not.**
- **Write a sample high order function.**
- **Write a Basic Example Of High order function.**


### _Kotlin Language feature_
- **What is lateinit and lazy keyword.**
- **What is the Elvis operator in Kotlin**
- **Whats is nullable in kotlin.**
- **What are the Kotlin-scoped functions**
- **Explain Safe call, Elvis and Not Null Assertion operator in the context of Kotlin.**
- **Explain the concept of null safety in Kotlin.**
- **What is dataclass in kotlin.**
- **How to declare Static variable in kotlin.**
- **What are compainion objects.**
- **What is sceald class in kotlin.**
- **Write a singleton class in kotlin.**
- **Write a singleton property and method in normal class in kotlin.**
- **What is the singleton class in Kotlin, and how do we create it**



 Practical

- **Create Sealed class and use that**
- **Create data class and show the use of copy funtion**
- **Given user data class with id, name and salary, how to get all user names from list of user.**
- **Show the use of kotlin let, run, with, also and apply function by example.**
- **Show the use of kotlin also and apply function by example**
- **Write a singleton property and method in normal class in kotlin**
- **How to choose between apply and with**
- **Show the use of kotlin let, run, with, also and apply function by example**
- **Write extension function to get all greater number from integer list which are the greater then pass argumet**
   
   list = {1, 5, 7,9,2,3}
   
   for example     greaterThan(5)   == returns list {7,9}


Que : Given user data class with id, name and salary, how to get all user names from list of user

Ans : 

`data class User(val id: Int, val name: String, val salary: Int)`
`val u1 = User(1, "AAA", 1000)```
`val u2 = User(2, "BBB", 2000)`
`val u3 = User(3, "CCC", 3000)`
`val u4 = User(4, "DDD", 4000)`
`val userList = listOf<User>(u1, u2, u3, u4)`
`val allUserNames = userList.map { user -> user.name }`
`println(allUserNames)`


### _Kotlin Collection_



<details>
<summary><strong>Collections API in Kotlin</summary></strong>

</details>

<details>
<summary><strong>What are the differences among flatMap(), map() and flatten() in Kotlin? Explain with code example.</strong></summary>  

- `flatMap()` merges two collections into a single one 
- `map()` results in a list of lists
- `flatten()` produces the same result as `flatMap()`. So `flatMap()` is a combination of the two functions: `map()` and then `flatten()`

The following code example with commented output illustrates their use cases:

```kotlin
class Data(val items : List<String>)

val dataObjects = listOf(
    Data(listOf("a", "b", "c")), 
    Data(listOf("1", "2", "3"))
)

val items: List<String> = dataObjects.flatMap { it.items } //[a, b, c, 1, 2, 3]
val items2: List<List<String>> = dataObjects.map { it.items } //[[a, b, c], [1, 2, 3]] 

val nestedCollections: List<Int> = listOf(listOf(1,2,3), listOf(5,4,3)).flatten() //[1, 2, 3, 5, 4, 3]
```

</details>
