<div align="center">

| `𝙲𝙾𝙽𝚃𝙴𝙽𝚃𝚂` |
| ---------- |
| [`What is Interface Segregation Principle?`](https://github.com/devrath/SOLID-Principles/wiki/Interface-segregation-Principle#what-is-liskov-substitution-principle) |
| [`Code`](https://github.com/devrath/SOLID-Principles/wiki/Interface-segregation-Principle#code) |
| [`How Interface segregation Principle is used here`](https://github.com/devrath/SOLID-Principles/wiki/Interface-segregation-Principle#how-interface-segregation-principle-is-used-here) |

</div>

## `What is Interface Segregation Principle?`
A class should not be forced to implement an interface that it does not use. Basically, we should not have functionalities that we do not need.

## `Code`
**Tasks.kt**
```kotlin
interface Tasks {
    interface Workable {
        fun work()
    }
    interface Eatable {
        fun eat()
    }
}
```
**Manager.kt**
```kotlin
class Manager(private val name: String) : Tasks.Eatable {
    override fun eat() {
        println("$name is eating")
    }
}
```
**Developer.kt**
```kotlin
class Developer(private val name: String) : Tasks.Workable {
    override fun work() {
        println("$name is working")
    }
}
```
**Demo**
```kotlin
    fun demo() {
        val manager = Manager("Jackson")
        manager.eat()
        val programmer = Developer("Arnold")
        programmer.work()
    }
```
## `How Interface segregation Principle is used here`
* Observe that we divided the interface `Tasks.kt` into 2 `Workable.kt` and `Eatable.kt` by nesting it(We can do it individually also as a separate interface instead of nesting).
* This helps us to use the one that we need, because there are scenarios where we might not need all the methods of the interface to be overridden by the class that uses it.
