# Object-Oriented Programming (OOP) in Java

## Introduction

Object-Oriented Programming (OOP) is a programming paradigm based on the concept of objects. Java is a fully object-oriented language that follows OOP principles to model real-world entities and relationships.

### Key OOP Principles in Java:
1. **Encapsulation** - Data hiding using access modifiers.
2. **Abstraction** - Hiding implementation details and showing only essential features.
3. **Inheritance** - Reusing existing code by creating hierarchical relationships.
4. **Polymorphism** - Ability to take multiple forms (method overloading and overriding).

---

## 1. Encapsulation

Encapsulation is the bundling of data (variables) and methods (functions) that operate on the data into a single unit, typically a class. It also restricts direct access to data and enforces controlled modification using getters and setters.

### Example:
```java
class Person {
    private String name;
    private int age;

    public Person(String name, int age) {
        this.name = name;
        this.age = age;
    }

    public String getName() {
        return name;
    }

    public void setName(String name) {
        this.name = name;
    }

    public int getAge() {
        return age;
    }

    public void setAge(int age) {
        if (age > 0) {
            this.age = age;
        }
    }
}
```

### Benefits of Encapsulation:
- Protects data from unintended modifications.
- Increases maintainability and flexibility.
- Enhances code modularity.

---

## 2. Abstraction

Abstraction hides implementation details and exposes only the essential features of an object. It is achieved using **abstract classes** and **interfaces**.

### Example using Abstract Class:
```java
abstract class Vehicle {
    abstract void start();
}

class Car extends Vehicle {
    @Override
    void start() {
        System.out.println("Car is starting with a key");
    }
}

public class Main {
    public static void main(String[] args) {
        Vehicle myCar = new Car();
        myCar.start();
    }
}
```

### Example using Interface:
```java
interface Animal {
    void makeSound();
}

class Dog implements Animal {
    public void makeSound() {
        System.out.println("Woof!");
    }
}

public class Main {
    public static void main(String[] args) {
        Animal myDog = new Dog();
        myDog.makeSound();
    }
}
```

### Benefits of Abstraction:
- Reduces complexity by separating concerns.
- Improves code reusability.
- Enhances security by hiding implementation details.

---

## 3. Inheritance

Inheritance is the mechanism of acquiring properties and behavior from an existing class (superclass) into a new class (subclass). This promotes code reusability and a hierarchical structure.

### Example:
```java
class Animal {
    void eat() {
        System.out.println("This animal eats food");
    }
}

class Dog extends Animal {
    void bark() {
        System.out.println("The dog barks");
    }
}

public class Main {
    public static void main(String[] args) {
        Dog myDog = new Dog();
        myDog.eat();  // Inherited method
        myDog.bark(); // Own method
    }
}
```

### Types of Inheritance:
- **Single Inheritance**: One class inherits from another.
- **Multilevel Inheritance**: A class inherits from another, which inherits from another.
- **Hierarchical Inheritance**: Multiple classes inherit from a common superclass.
- **Multiple Inheritance via Interfaces**: Java doesn’t support multiple inheritance with classes but allows it through interfaces.

### Benefits of Inheritance:
- Code reusability.
- Method overriding for enhanced functionality.
- Better organization of code.

---

## 4. Polymorphism

Polymorphism allows objects to take multiple forms. It can be achieved in two ways:

1. **Method Overloading (Compile-time Polymorphism)**: Multiple methods with the same name but different parameters.
2. **Method Overriding (Runtime Polymorphism)**: A subclass provides a specific implementation of a method defined in the superclass.

### Example of Method Overloading:
```java
class MathOperations {
    int add(int a, int b) {
        return a + b;
    }

    double add(double a, double b) {
        return a + b;
    }
}

public class Main {
    public static void main(String[] args) {
        MathOperations math = new MathOperations();
        System.out.println(math.add(5, 10));
        System.out.println(math.add(5.5, 2.3));
    }
}
```

### Example of Method Overriding:
```java
class Animal {
    void makeSound() {
        System.out.println("Animal makes a sound");
    }
}

class Dog extends Animal {
    @Override
    void makeSound() {
        System.out.println("Dog barks");
    }
}

public class Main {
    public static void main(String[] args) {
        Animal myDog = new Dog();
        myDog.makeSound();
    }
}
```

### Benefits of Polymorphism:
- Code flexibility and scalability.
- Reduces code duplication.
- Enhances maintainability.

---

## Advanced OOP Concepts in Java

### 1. Association, Aggregation, and Composition

- **Association**: A general relationship between two classes.
- **Aggregation**: A weak association where the child object can exist independently of the parent.
- **Composition**: A strong association where the child object cannot exist without the parent.

### 2. Object Cloning
```java
class Person implements Cloneable {
    String name;
    int age;

    public Person(String name, int age) {
        this.name = name;
        this.age = age;
    }

    @Override
    protected Object clone() throws CloneNotSupportedException {
        return super.clone();
    }
}

public class Main {
    public static void main(String[] args) throws CloneNotSupportedException {
        Person p1 = new Person("John", 30);
        Person p2 = (Person) p1.clone();
        System.out.println("Cloned Person: " + p2.name + ", " + p2.age);
    }
}
```

### 3. Inner Classes
```java
class OuterClass {
    class InnerClass {
        void display() {
            System.out.println("Inside Inner Class");
        }
    }
}

public class Main {
    public static void main(String[] args) {
        OuterClass.InnerClass inner = new OuterClass().new InnerClass();
        inner.display();
    }
}
```

---

## Conclusion

Object-Oriented Programming (OOP) is the foundation of Java programming. Mastering these concepts helps in writing scalable, maintainable, and efficient code.

Understanding **Encapsulation, Abstraction, Inheritance, and Polymorphism** is crucial for designing robust applications in Java.

---

This document serves as a comprehensive guide to OOP in Java. Let me know if you need further explanations or modifications! 🚀

