## Kotlin Basic

### _Var and Val_

- **What is the difference between Var and Val**
   
    \-In Kotlin We can declare variable through Var and Val keyword
      -**Var** 
      -**Val** 
    ```kotlin
    Var name = 
  ```
- **What is const what is the different B/w val and const.**

### _OOPS in Kotlin_

- **Different types of classes**
- **Different type of Functions**
- **Variables, Access Modifiers**
- **What is an Init block in Kotlin**
- **Any, Nothing, Unit,Type-Alis, Inline value class**
- **run let with also apply lazy lateinit**
- **What is destruction in kotlin android**
- **What is an Init block in Kotlin**

   **====> OOPS Practical<====**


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
- **Collections API in Kotlin**


***

***

***
