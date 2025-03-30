
# Solid principles in Java

The SOLID principles are five design principles that improve software quality by making code more maintainable, scalable, and flexible.

## 1. Single Responsibility Principle (SRP)
> A class should have only one reason to change.
#### ✅ Key Idea
* Each class should focus on a single responsibility or task.
* Avoid combining unrelated logic in one class.

### Example: Bad Practice (Violation of SRP)

```java
// Violates SRP: Handles both order processing and invoice generation
public class OrderService {
    public void placeOrder(Order order) {
        // Order placement logic
    }

    public void generateInvoice(Order order) {
        // Invoice generation logic (Unrelated responsibility)
    }
}

```
### Refactored Using SRP

```java
// SRP Applied: Separate responsibilities
public class OrderService {
    public void placeOrder(Order order) {
        // Order placement logic
    }
}

public class InvoiceService {
    public void generateInvoice(Order order) {
        // Invoice generation logic
    }
}
```

## 2. Open/Closed Principle (OCP)
> A class should be open for extension but closed for modification.

#### ✅ Key Idea
* Add new functionality via extension, not by modifying existing code.
* Use abstract classes, interfaces, or polymorphism to achieve this.

### Example: Bad Practice (Violation of OCP)
```java
public class DiscountService {
    public double calculateDiscount(double amount, String customerType) {
        if ("Regular".equals(customerType)) {
            return amount * 0.1;
        } else if ("VIP".equals(customerType)) {
            return amount * 0.2;
        }
        return 0;
    }
}
```

### Refactored Using OCP
```java
// Step 1: Define a Discount Strategy Interface
interface DiscountStrategy {
    double calculateDiscount(double amount);
}

// Step 2: Implement Different Strategies
class RegularDiscount implements DiscountStrategy {
    public double calculateDiscount(double amount) {
        return amount * 0.1;
    }
}

class VIPDiscount implements DiscountStrategy {
    public double calculateDiscount(double amount) {
        return amount * 0.2;
    }
}

// Step 3: Use Strategy in Discount Service
public class DiscountService {
    public double calculateDiscount(double amount, DiscountStrategy strategy) {
        return strategy.calculateDiscount(amount);
    }
}
```

## 3. Liskov Substitution Principle (LSP)
> Objects of a superclass should be replaceable with objects of its subclasses without affecting functionality.
#### ✅ Key Idea
* Derived classes should extend the behavior of the base class without breaking its functionality.
* Avoid overriding methods with incompatible behavior.

### Example: Bad Practice (Violation of LSP)
```java
// Base class
class Rectangle {
    protected int width, height;

    public void setWidth(int width) {
        this.width = width;
    }

    public void setHeight(int height) {
        this.height = height;
    }

    public int getArea() {
        return width * height;
    }
}

// Derived class (Breaks LSP)
class Square extends Rectangle {
    @Override
    public void setWidth(int width) {
        this.width = this.height = width;
    }

    @Override
    public void setHeight(int height) {
        this.width = this.height = height;
    }
}
```
**Issue**: Using Square where Rectangle is expected will break behavior.

### Refactored Using LSP
```java
interface Shape {
    int getArea();
}

class Rectangle implements Shape {
    protected int width, height;

    public Rectangle(int width, int height) {
        this.width = width;
        this.height = height;
    }

    public int getArea() {
        return width * height;
    }
}

class Square implements Shape {
    private int side;

    public Square(int side) {
        this.side = side;
    }

    public int getArea() {
        return side * side;
    }
}
```

## 4. Interface Segregation Principle (ISP)
> Clients should not be forced to depend on interfaces they do not use.
#### ✅ Key Idea
* Create specific, smaller interfaces rather than one large interface with unrelated methods.

### Example: Bad Practice (Violation of ISP)
```java
// Too generic; forces unused methods on some classes
interface Worker {
    void work();
    void eat();
}

class Developer implements Worker {
    public void work() {
        System.out.println("Coding...");
    }

    public void eat() {
        // Developers may or may not eat in the office, unnecessary for some
        System.out.println("Eating...");
    }
}
```

### Refactored Using ISP
```java
interface Workable {
    void work();
}

interface Eatable {
    void eat();
}

class Developer implements Workable {
    public void work() {
        System.out.println("Coding...");
    }
}

class Chef implements Workable, Eatable {
    public void work() {
        System.out.println("Cooking...");
    }

    public void eat() {
        System.out.println("Eating after cooking...");
    }
}
```

## 5. Dependency Inversion Principle (DIP)
> Depend on abstractions, not on concrete implementations.
#### ✅ Key Idea
* High-level modules should not depend on low-level modules. Both should depend on abstractions.
* Promotes loose coupling via interfaces or abstract classes.

### Example: Bad Practice (Violation of DIP)
```java
class Keyboard {
    public void connect() {
        System.out.println("Keyboard connected.");
    }
}

class Computer {
    private Keyboard keyboard;

    public Computer() {
        this.keyboard = new Keyboard(); // Tightly coupled
    }

    public void start() {
        keyboard.connect();
    }
}
```

### Refactored Using DIP
```java
// Abstraction
interface InputDevice {
    void connect();
}

// Concrete Implementations
class Keyboard implements InputDevice {
    public void connect() {
        System.out.println("Keyboard connected.");
    }
}

class Mouse implements InputDevice {
    public void connect() {
        System.out.println("Mouse connected.");
    }
}

// Dependency Injection via Constructor
class Computer {
    private InputDevice inputDevice;

    public Computer(InputDevice inputDevice) {
        this.inputDevice = inputDevice;
    }

    public void start() {
        inputDevice.connect();
    }
}
```
### Usage
```java
public class Main {
    public static void main(String[] args) {
        Computer computer = new Computer(new Keyboard());
        computer.start(); // Output: Keyboard connected.

        computer = new Computer(new Mouse());
        computer.start(); // Output: Mouse connected.
    }
}
```

## Summary of SOLID Principles
Principle | Key Focus | Main Benefit
-- | -- | --
Single Responsibility | One class = One responsibility | Easier maintenance
Open/Closed | Extend behavior without modifying existing code | Flexibility
Liskov Substitution | Subtypes must behave like their base class | Ensures consistency
Interface Segregation | Use multiple smaller interfaces | Reduces unused methods
Dependency Inversion | Depend on abstractions, not implementations | Increases testability