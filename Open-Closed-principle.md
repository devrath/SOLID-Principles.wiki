The Open/Closed Principle (OCP) is one of the SOLID principles of object-oriented design, and it states that a class should be open for extension but closed for modification. In other words, you should be able to extend the behavior of a class without modifying its source code.

Here's an example in Kotlin to illustrate the Open/Closed Principle:

```kotlin
// Shape interface representing a geometric shape
interface Shape {
    fun area(): Double
}

// Rectangle class implementing the Shape interface
class Rectangle(val width: Double, val height: Double) : Shape {
    override fun area(): Double {
        return width * height
    }
}

// Circle class implementing the Shape interface
class Circle(val radius: Double) : Shape {
    override fun area(): Double {
        return Math.PI * radius * radius
    }
}

// AreaCalculator class responsible for calculating the total area of shapes
class AreaCalculator {
    fun calculateTotalArea(shapes: List<Shape>): Double {
        var totalArea = 0.0
        for (shape in shapes) {
            totalArea += shape.area()
        }
        return totalArea
    }
}

fun main() {
    val rectangle = Rectangle(5.0, 10.0)
    val circle = Circle(7.0)

    val shapes = listOf(rectangle, circle)

    val areaCalculator = AreaCalculator()
    val totalArea = areaCalculator.calculateTotalArea(shapes)

    println("Total area of shapes: $totalArea")
}
```

In this example, the `Shape` interface represents a geometric shape, and the `Rectangle` and `Circle` classes implement this interface. The `AreaCalculator` class is responsible for calculating the total area of a list of shapes without modifying the existing code for each shape class.

If you need to add a new shape, you can create a new class that implements the `Shape` interface without modifying the existing code for the `AreaCalculator` or any other shape classes. This adheres to the Open/Closed Principle by allowing the system to be easily extended with new functionality (new shapes) without modifying existing code.