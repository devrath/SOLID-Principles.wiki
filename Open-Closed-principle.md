Certainly! Let's consider another example involving a hypothetical scenario of processing payments. We'll focus on a `PaymentProcessor` class that follows the Open/Closed Principle.

```kotlin
// Payment interface representing a payment method
interface Payment {
    fun processPayment(amount: Double): String
}

// CreditCardPayment class implementing the Payment interface
class CreditCardPayment : Payment {
    override fun processPayment(amount: Double): String {
        // Logic to process credit card payment
        return "Credit card payment processed for $amount"
    }
}

// PayPalPayment class implementing the Payment interface
class PayPalPayment : Payment {
    override fun processPayment(amount: Double): String {
        // Logic to process PayPal payment
        return "PayPal payment processed for $amount"
    }
}

// PaymentProcessor class responsible for processing payments
class PaymentProcessor {
    private val paymentMethods: MutableList<Payment> = mutableListOf()

    fun registerPaymentMethod(paymentMethod: Payment) {
        paymentMethods.add(paymentMethod)
    }

    fun processPayments(amount: Double) {
        for (paymentMethod in paymentMethods) {
            val result = paymentMethod.processPayment(amount)
            println(result)
        }
    }
}

fun main() {
    val creditCardPayment = CreditCardPayment()
    val payPalPayment = PayPalPayment()

    val paymentProcessor = PaymentProcessor()

    // Register payment methods without modifying PaymentProcessor class
    paymentProcessor.registerPaymentMethod(creditCardPayment)
    paymentProcessor.registerPaymentMethod(payPalPayment)

    // Process payments without modifying PaymentProcessor class
    paymentProcessor.processPayments(100.0)
}
```

In this example, the `Payment` interface represents a payment method, and the `CreditCardPayment` and `PayPalPayment` classes implement this interface. The `PaymentProcessor` class is responsible for processing payments without knowing the specific details of each payment method.

If you need to add a new payment method, you can create a new class that implements the `Payment` interface without modifying the existing code for the `PaymentProcessor` or any other payment method classes. This adheres to the Open/Closed Principle, allowing the system to be easily extended with new functionality (new payment methods) without modifying existing code.