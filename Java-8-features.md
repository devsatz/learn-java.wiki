# Streams in Java (Expert-Level Explanation)

## 1. Introduction to Streams
Streams in Java were introduced in **Java 8** as part of the `java.util.stream` package. They provide a **functional programming** approach to process collections in a **declarative, parallel, and efficient** manner.

### Key Features:
- **Lazy Evaluation**: Operations are only executed when a terminal operation is invoked.
- **Parallel Execution**: Supports parallelism with `parallelStream()`.
- **Pipeline Processing**: Composable operations like filtering, mapping, and reducing.
- **Immutable & Stateless**: Does not modify the original data source.

---

## 2. Creating Streams
### 2.1 From Collections
```java
List<String> names = List.of("Alice", "Bob", "Charlie");
names.stream().forEach(System.out::println);
```

### 2.2 From Arrays
```java
int[] numbers = {1, 2, 3, 4, 5};
Arrays.stream(numbers).forEach(System.out::println);
```

### 2.3 Using `Stream.of()`
```java
Stream<String> stream = Stream.of("Java", "Python", "C++");
stream.forEach(System.out::println);
```

### 2.4 Generating Infinite Streams
```java
Stream<Integer> infiniteStream = Stream.iterate(1, n -> n + 1);
infiniteStream.limit(5).forEach(System.out::println);
```

---

## 3. Stream Operations
### 3.1 Intermediate Operations (Lazy)
These return another stream and are evaluated **only when** a terminal operation is invoked.

#### Filtering Data
```java
List<Integer> numbers = List.of(1, 2, 3, 4, 5, 6);
numbers.stream().filter(n -> n % 2 == 0).forEach(System.out::println); // 2, 4, 6
```

#### Mapping (Transforming Data)
```java
List<String> names = List.of("Java", "Spring", "Hibernate");
names.stream().map(String::toUpperCase).forEach(System.out::println);
```

#### Sorting Elements
```java
List<Integer> list = List.of(5, 3, 8, 1);
list.stream().sorted().forEach(System.out::println); // 1, 3, 5, 8
```

### 3.2 Terminal Operations
These trigger processing and return a **non-stream** result.

#### Collecting Results
```java
List<String> upperCaseNames = names.stream().map(String::toUpperCase).collect(Collectors.toList());
System.out.println(upperCaseNames);
```

#### Reducing Values
```java
int sum = numbers.stream().reduce(0, Integer::sum);
System.out.println(sum);
```

#### Finding Elements
```java
Optional<Integer> firstEven = numbers.stream().filter(n -> n % 2 == 0).findFirst();
System.out.println(firstEven.orElse(-1));
```

---

## 4. Parallel Streams
For **large datasets**, parallel execution improves performance.
```java
List<Integer> numbers = IntStream.rangeClosed(1, 1000).boxed().collect(Collectors.toList());
numbers.parallelStream().forEach(System.out::println);
```

---

## 5. Performance Considerations
- **Use parallel streams only when the dataset is large**.
- **Avoid modifying shared variables in parallel streams** to prevent race conditions.
- **Streams are not reusable**; once consumed, a new stream must be created.

---

## 6. Summary
- Streams simplify bulk data processing using functional-style operations.
- They provide efficient filtering, mapping, sorting, and reduction operations.
- Parallel streams can enhance performance for large datasets.
- Use them wisely to write **cleaner, more expressive, and performant** Java code!

# Functional Interfaces and Lambda Expressions in Java

## 1. Introduction
Functional programming was introduced in **Java 8**, bringing the power of **functional interfaces** and **lambda expressions**. This allows Java to support a more declarative and expressive way of writing code, reducing boilerplate and improving readability.

### Key Features:
- **Functional Interfaces**: Interfaces with a **single abstract method (SAM)**.
- **Lambda Expressions**: Concise syntax for implementing functional interfaces.
- **Method References**: Shortcuts to refer to methods directly.
- **Higher-Order Functions**: Functions that accept functions as parameters or return functions.

---

## 2. Functional Interfaces
A **functional interface** has exactly **one abstract method** and can be annotated with `@FunctionalInterface`.

### 2.1 Built-in Functional Interfaces
Java provides several built-in functional interfaces under `java.util.function` package:

| Interface        | Method Signature            | Description |
|-----------------|----------------------------|-------------|
| `Predicate<T>`  | `boolean test(T t)`        | Returns `true` or `false` based on condition. |
| `Function<T,R>` | `R apply(T t)`             | Converts `T` to `R`. |
| `Consumer<T>`   | `void accept(T t)`         | Performs action on `T`, no return value. |
| `Supplier<T>`   | `T get()`                   | Returns a value, no input. |
| `BiFunction<T,U,R>` | `R apply(T t, U u)` | Takes two inputs, returns one output. |

### 2.2 Custom Functional Interface
```java
@FunctionalInterface
interface Calculator {
    int operation(int a, int b);
}
```

---

## 3. Lambda Expressions
A **lambda expression** is an anonymous function that implements a functional interface.

### 3.1 Syntax of Lambda Expression
```java
(parameters) -> { function body }
```

### 3.2 Example: Lambda with Functional Interface
```java
Calculator add = (a, b) -> a + b;
System.out.println(add.operation(5, 3)); // Output: 8
```

---

## 4. Method References
Method references allow referring to methods without invoking them.

### 4.1 Types of Method References
| Type | Syntax | Example |
|------|--------|---------|
| Static Method Reference | `ClassName::methodName` | `Math::sqrt` |
| Instance Method Reference | `object::methodName` | `str::toUpperCase` |
| Constructor Reference | `ClassName::new` | `ArrayList::new` |

### 4.2 Example: Using Method References
```java
Function<String, Integer> lengthFunction = String::length;
System.out.println(lengthFunction.apply("Hello")); // Output: 5
```

---

## 5. Higher-Order Functions
A **higher-order function** is a function that takes another function as an argument or returns a function.

```java
static void executeOperation(int a, int b, Calculator calc) {
    System.out.println(calc.operation(a, b));
}

public static void main(String[] args) {
    executeOperation(10, 5, (x, y) -> x - y); // Output: 5
}
```

---

## 6. Stream API with Lambda Expressions
```java
List<String> names = Arrays.asList("Alice", "Bob", "Charlie");
names.stream().filter(name -> name.startsWith("A")).forEach(System.out::println); // Output: Alice
```

---

## 7. Conclusion
- Functional interfaces define behavior with a single abstract method.
- Lambda expressions provide concise implementation of functional interfaces.
- Method references simplify lambda expressions.
- Higher-order functions improve reusability and modularity.
- **Java Streams leverage functional programming for better efficiency.**

# `Optional` in Java (Expert-Level Explanation)

## 1. Introduction to `Optional`
Java **Optional** was introduced in **Java 8** (`java.util.Optional`) to handle null values in a more functional and robust way, reducing `NullPointerException` occurrences.

### Key Features:
- **Avoids `null` references**
- **Provides methods for default values**
- **Encourages functional programming**
- **Improves code readability and maintainability**

---

## 2. Creating `Optional` Instances
### 2.1 `Optional.of(value)`
Creates an `Optional` with a **non-null value** (throws `NullPointerException` if value is `null`).
```java
Optional<String> name = Optional.of("Java");
System.out.println(name.get()); // Output: Java
```

### 2.2 `Optional.ofNullable(value)`
Creates an `Optional` that **may contain null**.
```java
Optional<String> nullable = Optional.ofNullable(null);
System.out.println(nullable.isPresent()); // Output: false
```

### 2.3 `Optional.empty()`
Creates an **empty Optional**.
```java
Optional<String> emptyOpt = Optional.empty();
System.out.println(emptyOpt.isPresent()); // Output: false
```

---

## 3. Checking Values in `Optional`
### 3.1 `isPresent()` - Checking if a Value Exists
```java
Optional<String> opt = Optional.of("Hello");
if (opt.isPresent()) {
    System.out.println(opt.get()); // Output: Hello
}
```

### 3.2 `ifPresent(Consumer<T>)` - Executing Code if Value Exists
```java
Optional<String> greeting = Optional.of("Hello");
greeting.ifPresent(System.out::println); // Output: Hello
```

---

## 4. Retrieving Values from `Optional`
### 4.1 `get()` - Retrieving the Value (Avoid if Uncertain)
Throws `NoSuchElementException` if empty.
```java
Optional<String> opt = Optional.of("Java");
System.out.println(opt.get()); // Output: Java
```

### 4.2 `orElse(defaultValue)` - Returning Default if Empty
```java
String result = Optional.ofNullable(null).orElse("Default Value");
System.out.println(result); // Output: Default Value
```

### 4.3 `orElseGet(Supplier<T>)` - Using a Supplier for Default Value
```java
String value = Optional.ofNullable(null).orElseGet(() -> "Generated Value");
System.out.println(value); // Output: Generated Value
```

### 4.4 `orElseThrow(Supplier<Throwable>)` - Throwing an Exception if Empty
```java
String result = Optional.ofNullable(null).orElseThrow(() -> new IllegalArgumentException("Value not found"));
```

---

## 5. Transforming `Optional` Values
### 5.1 `map(Function<T, R>)` - Transforming the Value
```java
Optional<String> opt = Optional.of("java");
Optional<String> upperCaseOpt = opt.map(String::toUpperCase);
System.out.println(upperCaseOpt.get()); // Output: JAVA
```

### 5.2 `flatMap(Function<T, Optional<R>>)` - Transforming Nested Optionals
```java
Optional<Optional<String>> nestedOpt = Optional.of(Optional.of("Java"));
Optional<String> flattenedOpt = nestedOpt.flatMap(Function.identity());
System.out.println(flattenedOpt.get()); // Output: Java
```

---

## 6. Filtering `Optional` Values
```java
Optional<Integer> number = Optional.of(10);
Optional<Integer> filtered = number.filter(n -> n > 5);
System.out.println(filtered.isPresent()); // Output: true
```

---

## 7. `Optional` in Streams
```java
List<String> list = Arrays.asList("Java", "", "Spring");
Optional<String> firstNonEmpty = list.stream().filter(s -> !s.isEmpty()).findFirst();
System.out.println(firstNonEmpty.orElse("No value found")); // Output: Java
```

---

## 8. Best Practices
✅ Use `Optional` for **method return types**, not for fields or parameters.
✅ Prefer `orElseGet()` over `orElse()` when using resource-intensive default values.
✅ Use `ifPresent()` instead of checking `isPresent()` manually.
❌ **Do not use `Optional.get()` without checking `isPresent()`!**

---

## 9. Conclusion
- `Optional` helps avoid `null` references.
- Provides a functional and safe way to handle missing values.
- Should be used wisely to write **cleaner, more maintainable Java code**.

# Default Methods in Java (Expert-Level Explanation)

## 1. Introduction to Default Methods
Java **default methods** were introduced in **Java 8** to provide a way to add new methods to interfaces **without breaking existing implementations**.

### Key Features:
- **Allows backward compatibility** for interfaces.
- **Provides a default implementation** inside an interface.
- **Supports multiple inheritance of behavior**, but with conflict resolution rules.

---

## 2. Syntax of Default Methods
A **default method** is defined inside an interface using the `default` keyword.

### 2.1 Basic Example
```java
interface Vehicle {
    default void start() {
        System.out.println("Vehicle is starting");
    }
}

class Car implements Vehicle {}

public class Main {
    public static void main(String[] args) {
        Car car = new Car();
        car.start(); // Output: Vehicle is starting
    }
}
```
Here, `Car` **inherits** the `start()` method from `Vehicle` without implementing it explicitly.

---

## 3. Overriding Default Methods
Classes implementing an interface can **override** default methods.

```java
interface Vehicle {
    default void start() {
        System.out.println("Vehicle is starting");
    }
}

class Bike implements Vehicle {
    @Override
    public void start() {
        System.out.println("Bike is starting");
    }
}

public class Main {
    public static void main(String[] args) {
        Bike bike = new Bike();
        bike.start(); // Output: Bike is starting
    }
}
```

---

## 4. Handling Multiple Default Methods
If a class implements **multiple interfaces** with the same default method, it must override it to **resolve conflicts**.

### 4.1 Conflict Resolution Example
```java
interface A {
    default void show() {
        System.out.println("Interface A");
    }
}

interface B {
    default void show() {
        System.out.println("Interface B");
    }
}

class C implements A, B {
    @Override
    public void show() {
        System.out.println("Resolving conflict in Class C");
    }
}

public class Main {
    public static void main(String[] args) {
        C obj = new C();
        obj.show(); // Output: Resolving conflict in Class C
    }
}
```
Here, `C` **must override** `show()` because both `A` and `B` define it.

---

## 5. Calling Super Interface Methods
A class can **invoke** a specific interface’s default method using `InterfaceName.super.methodName()`.

```java
class D implements A, B {
    @Override
    public void show() {
        A.super.show(); // Calls Interface A's method
        B.super.show(); // Calls Interface B's method
    }
}
```

---

## 6. Default Methods vs Abstract Methods
| Feature | Default Method | Abstract Method |
|---------|---------------|-----------------|
| Implementation | Has default implementation | No implementation |
| Can be overridden? | Yes | Yes (must be implemented) |
| Usage | Extending interface functionality | Enforcing method implementation |

---

## 7. Default Methods in Java API
### 7.1 `Collection.removeIf()`
The `removeIf(Predicate<T>)` method in `Collection` was added as a default method in Java 8.
```java
List<String> names = new ArrayList<>(List.of("Alice", "Bob", "Charlie"));
names.removeIf(name -> name.startsWith("A"));
System.out.println(names); // Output: [Bob, Charlie]
```

### 7.2 `Comparator.reversed()`
```java
Comparator<Integer> comparator = Comparator.naturalOrder().reversed();
List<Integer> numbers = List.of(5, 2, 8, 1);
numbers.stream().sorted(comparator).forEach(System.out::println);
```

---

## 8. Best Practices
✅ Use default methods **only** for backward compatibility, not as a replacement for abstract methods.
✅ **Avoid multiple conflicting default methods** unless necessary.
✅ **Do not use default methods for stateful logic**; interfaces should remain stateless.

---

## 9. Conclusion
- Default methods allow **adding new functionality** to interfaces without breaking existing code.
- **Supports multiple inheritance** but requires conflict resolution.
- Used in Java API for **enhancing collection and stream operations**.




