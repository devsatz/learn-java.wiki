# Fundamentals of Java

## Exceptions in Java

### Introduction

Exceptions in Java are runtime errors that disrupt the normal flow of a program. Java provides a robust exception-handling mechanism to gracefully manage runtime errors and maintain the stability of applications.

### Types of Exceptions

Exceptions in Java are categorized into three main types:

1. **Checked Exceptions** (Compile-time exceptions)
2. **Unchecked Exceptions** (Runtime exceptions)
3. **Errors**

#### 1. Checked Exceptions

Checked exceptions are exceptions that the compiler forces the programmer to handle. They occur during compilation and must be either caught using a `try-catch` block or declared using the `throws` keyword.

**Examples:**
- `IOException`
- `SQLException`
- `FileNotFoundException`
- `InterruptedException`

```java
import java.io.*;

public class CheckedExceptionExample {
    public static void main(String[] args) {
        try {
            FileReader file = new FileReader("test.txt");
        } catch (FileNotFoundException e) {
            System.out.println("File not found: " + e.getMessage());
        }
    }
}
```

#### 2. Unchecked Exceptions

Unchecked exceptions are runtime exceptions that occur due to logical errors. The compiler does not require explicit handling of these exceptions.

**Examples:**
- `NullPointerException`
- `ArrayIndexOutOfBoundsException`
- `ArithmeticException`
- `IllegalArgumentException`

```java
public class UncheckedExceptionExample {
    public static void main(String[] args) {
        int a = 5;
        int b = 0;
        int result = a / b; // Throws ArithmeticException
        System.out.println(result);
    }
}
```

#### 3. Errors

Errors indicate severe problems that a program should not attempt to handle.

**Examples:**
- `OutOfMemoryError`
- `StackOverflowError`
- `VirtualMachineError`

```java
public class StackOverflowExample {
    public static void recursiveMethod() {
        recursiveMethod(); // Causes StackOverflowError
    }
    public static void main(String[] args) {
        recursiveMethod();
    }
}
```

### Exception Handling Mechanism

Java provides four main mechanisms to handle exceptions:

1. `try-catch`
2. `finally`
3. `throw`
4. `throws`

#### 1. try-catch Block

The `try` block contains code that might throw an exception. The `catch` block handles the exception.

```java
public class TryCatchExample {
    public static void main(String[] args) {
        try {
            int[] numbers = {1, 2, 3};
            System.out.println(numbers[5]);
        } catch (ArrayIndexOutOfBoundsException e) {
            System.out.println("Array index is out of bounds!");
        }
    }
}
```

#### 2. finally Block

The `finally` block executes after `try-catch` and is used for cleanup operations.

```java
public class FinallyExample {
    public static void main(String[] args) {
        try {
            int a = 5 / 0;
        } catch (ArithmeticException e) {
            System.out.println("Cannot divide by zero!");
        } finally {
            System.out.println("Execution completed.");
        }
    }
}
```

#### 3. throw Keyword

The `throw` keyword is used to explicitly throw an exception.

```java
public class ThrowExample {
    public static void validateAge(int age) {
        if (age < 18) {
            throw new IllegalArgumentException("Age must be 18 or above");
        }
        System.out.println("Valid age");
    }
    public static void main(String[] args) {
        validateAge(16);
    }
}
```

#### 4. throws Keyword

The `throws` keyword is used in method signatures to declare that a method might throw an exception.

```java
import java.io.*;

public class ThrowsExample {
    public static void readFile() throws IOException {
        FileReader file = new FileReader("test.txt");
    }
    public static void main(String[] args) {
        try {
            readFile();
        } catch (IOException e) {
            System.out.println("Error reading file: " + e.getMessage());
        }
    }
}
```

### Custom Exceptions

Java allows developers to create custom exceptions by extending the `Exception` class.

```java
class CustomException extends Exception {
    public CustomException(String message) {
        super(message);
    }
}

public class CustomExceptionExample {
    public static void main(String[] args) {
        try {
            throw new CustomException("This is a custom exception");
        } catch (CustomException e) {
            System.out.println(e.getMessage());
        }
    }
}
```

### Exception Handling Best Practices

1. Catch only specific exceptions instead of generic `Exception`.
2. Always clean up resources in the `finally` block or use try-with-resources.
3. Never suppress exceptions; log or handle them properly.
4. Prefer unchecked exceptions for programming logic errors.
5. Use custom exceptions for meaningful error representation.

### Conclusion

Exception handling is a critical feature of Java that helps in managing errors efficiently. Proper exception handling ensures that applications run smoothly and handle unexpected failures gracefully. By understanding and using exceptions correctly, developers can write more robust and maintainable code.

