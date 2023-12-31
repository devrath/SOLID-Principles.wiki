<div align="center">

| `𝙲𝙾𝙽𝚃𝙴𝙽𝚃𝚂` |
| ---------- |
| [`What is Liskov Substitution Principle?`](https://github.com/devrath/SOLID-Principles/wiki/Liskov-Substitution-Principle#what-is-liskov-substitution-principle) |
| [`Code`](https://github.com/devrath/SOLID-Principles/wiki/Liskov-Substitution-Principle#code) |
| [`How Liskov substitution principle is used here`](https://github.com/devrath/SOLID-Principles/wiki/Liskov-Substitution-Principle#how-liskov-substitution-principle-is-used-here) |

</div>

## `What is Liskov Substitution Principle?`
This principle states that When we are extending the class the `parent` class functionality must be able to be substituted with the child class without modifying the functionality of the parent.

## `Code`
**Bird.kt**
```kotlin
abstract class Bird(private val name : String) {
    open fun move(){
        println("$name is flying")
    }
}
```
**Sparrow.kt**
```kotlin
class Sparrow(private val name : String) : Bird(name) {
    override fun move(){
        println("$name is able to fly in the sky")
    }
}
```
**Ostrich.kt**
```kotlin
class Ostrich(private val name : String) : Bird(name) {
    override fun move() {
        println("$name is not able to fly, But it is able to run")
    }
}
```
**Demo**
```kotlin
    fun demo() {

        val sparrow = Sparrow("JackSparrow")
        sparrow.move()

        val ostrich = Ostrich("MrOstrich")
        ostrich.move()
    }
```

## `How Liskov substitution principle is used here`
* Here notice How we extend the `Bird` class 
* Then override the `move` function and write a different implementation for `Sparrow` and `Ostrich`
* We `overrode` the `move` function and gave a different implementation but our parent functionality wasn't affected.