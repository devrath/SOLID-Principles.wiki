<div align="center">

| `𝙲𝙾𝙽𝚃𝙴𝙽𝚃𝚂` |
| ---------- |
| [`What is Open Closed Principle ?`](https://github.com/devrath/SOLID-Principles/wiki/Open-Closed-principle#what-is-open-closed-principle-) |
| [`Structure`](https://github.com/devrath/SOLID-Principles/wiki/Open-Closed-principle#structure) |
| [`How open/closed principle is used here`](https://github.com/devrath/SOLID-Principles/wiki/Open-Closed-principle#how-openclosed-principle-is-used-here) |
| [`Code`](https://github.com/devrath/SOLID-Principles/wiki/Open-Closed-principle#code) |
| [`How the open-closed principle is used here`](https://github.com/devrath/SOLID-Principles/wiki/Open-Closed-principle#how-the-open-closed-principle-is-used-here) |

</div>

## `What is Open Closed Principle ?`
A class must be open for extension and closed for modification

## `Structure`
* We define the `Payment` interface.
* We have `CreditCard` and `DebitCard` implementations for the `Payment` specific for that type.
* We have a Payment processor class that handles the payment and initiates it by redirecting it to appropriate implementations.

## `How open/closed principle is used here`
* Suppose you need to add a new payment method. In that case, you can create a new class that implements the `Payment` interface without modifying the existing code for the `PaymentProcessor` or any other payment method classes. 
* This adheres to the Open/Closed Principle, allowing the system to be easily extended with new functionality (new payment methods) without modifying existing code.

## `Code`
**Payment.kt**
```kotlin
interface Payment {
    fun processPayment(int : Int) : String
}
```
**CreditCard.kt**
```kotlin
class CreditCard : Payment {
    override fun processPayment(int: Int): String {
        // Logic for processing the payment of credit card
        return "Result of acknowledgement"
    }

}
```
**DebitCard.kt**
```kotlin
class DebitCard : Payment {
    override fun processPayment(int: Int): String {
        // Logic for processing the payment of debit card
        return "Result of acknowledgement"
    }

}
```
**PaymentProcessor.kt**
```kotlin
class PaymentProcessor {

    private val paymentMethods : MutableList<Payment> = arrayListOf()

    /**
     * Add a new payment method
     */
    fun addPaymentMethod(payment : Payment){
        paymentMethods.add(payment)
    }

    /**
     * Process the payment
     */
    fun processPayment(amount : Int){

        for (payment in paymentMethods){
            val result = payment.processPayment(amount);
            println(result)
        }

    }

}
```
**Demo**
```kotlin
   fun demo() {
        // Amount to pay
        val amountToPay = 100

        // We shall assume that we are paying via credit card
        val creditCardPayment = CreditCard()
        // Payment processor is used to process the payments
        val paymentProcessor = PaymentProcessor()

        // Add the payment method
        paymentProcessor.addPaymentMethod(creditCardPayment)
        // Process the payment
        paymentProcessor.processPayment(amountToPay)

    }
```

## `How the open-closed principle is used here`
* Notice when you want to add a new payment method, We can just extend the interface with a new implementation.
* Also when we added the new implementation, We did not modify the `PaymentProcessor` class.