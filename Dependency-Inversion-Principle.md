<div align="center">

| `𝙲𝙾𝙽𝚃𝙴𝙽𝚃𝚂` |
| ---------- |
| [`What is Dependency Inversion Principle?`](https://github.com/devrath/SOLID-Principles/wiki/Dependency-Inversion-Principle#what-is-dependency-inversion-principle) |
| [`Code`](https://github.com/devrath/SOLID-Principles/wiki/Dependency-Inversion-Principle#code) |
| [`How Dependency Inversion Principle is used here`](https://github.com/devrath/SOLID-Principles/wiki/Dependency-Inversion-Principle#how-dependency-inversion-principle-is-used-here) |

</div>

## `What is Dependency Inversion Principle?`
* It states that higher-level modules must not depend on lower-level modules.
* Instead it must depend on abstractions.

## `Code`
**MessageService.kt** - `Abstraction representing a messaging service`
```kotlin
interface MessageService {
    fun sendMessage(message: String)
}
```
**EmailService.kt** - `Low-level module implementing the MessageService`
```kotlin
class EmailService : MessageService {
    override fun sendMessage(message: String) {
        println("Sending email: $message")
    }
}
```
**NotificationService.kt** - `High-level module depending on the abstraction (MessageService)`
```kotlin
class NotificationService (private val messageService: MessageService) {
    fun sendNotification(message: String) {
        // Using the abstraction to send a message
        messageService.sendMessage(message)
    }
}
```
**Demo**
```kotlin
    fun demo() {
        // Using EmailService as the implementation of MessageService
        val emailService = EmailService()
        val emailNotificationService = NotificationService(emailService)
        emailNotificationService.sendNotification("Hello via email")

        // Using SMSService as the implementation of MessageService
        val smsService = SMSService()
        val smsNotificationService = NotificationService(smsService)
        smsNotificationService.sendNotification("Hello via SMS")
    }
```


## `How Dependency Inversion Principle is used here`
* `MessageService` ---> Abstraction of the higher level module.
* `EmailService` and `SMSService` ---> Lower-level modules implementing abstraction.
* `NotificationService` ---> Higher level module that depends on the abstraction 
* Then we can use `EmailService` and `SMSService` as an implementation of `MessageService` abstraction.