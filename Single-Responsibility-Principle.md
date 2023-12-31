Certainly! Let's consider an example related to user authentication:

```kotlin
// Example without Single Responsibility Principle

class User {
    var username: String = ""
    var password: String = ""

    fun register() {
        // Logic for registering a user
        // ...
        saveToDatabase()
    }

    private fun saveToDatabase() {
        // Logic for saving user data to the database
        // ...
    }

    fun login() {
        // Logic for user login
        // ...
    }
}
```

In this example, the `User` class has the responsibility of both registering a user and handling user login. This violates the Single Responsibility Principle because a change in the registration logic or login logic may require modifications to the same class.

Now, let's refactor the code to adhere to the Single Responsibility Principle:

```kotlin
// Example with Single Responsibility Principle

class User {
    var username: String = ""
    var password: String = ""
}

class UserManager {
    fun register(user: User) {
        // Logic for registering a user
        // ...
        saveToDatabase(user)
    }

    private fun saveToDatabase(user: User) {
        // Logic for saving user data to the database
        // ...
    }
}

class UserAuthenticator {
    fun login(user: User) {
        // Logic for user login
        // ...
    }
}
```

In this refactored example, the `User` class only represents the data structure of a user. The responsibilities of user registration and user login are moved to separate classes (`UserManager` and `UserAuthenticator`). This adheres to the Single Responsibility Principle, as each class now has only one reason to change: `UserManager` for user registration and `UserAuthenticator` for user login.