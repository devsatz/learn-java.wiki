# Java Strings, StringBuilder, and StringBuffer

## 1. Introduction

In Java, handling text data is crucial for many applications. Java provides three main classes for working with text:

- **String** (Immutable)
- **StringBuilder** (Mutable, Not Synchronized)
- **StringBuffer** (Mutable, Synchronized)

This guide covers everything from basic usage to advanced concepts.

---

## 2. String (Immutable)

The `String` class represents immutable character sequences, meaning once created, their values cannot be changed.

### 2.1 Creating Strings

```java
public class StringExample {
    public static void main(String[] args) {
        String str1 = "Hello"; // String literal
        String str2 = new String("World"); // Using new keyword
        System.out.println(str1 + " " + str2); // Concatenation
    }
}
```

### 2.2 String Methods

```java
public class StringMethods {
    public static void main(String[] args) {
        String str = "Java Programming";
        System.out.println(str.length()); // Get length
        System.out.println(str.toUpperCase()); // Convert to uppercase
        System.out.println(str.toLowerCase()); // Convert to lowercase
        System.out.println(str.charAt(5)); // Get character at index
        System.out.println(str.substring(5, 11)); // Substring
        System.out.println(str.contains("Java")); // Check substring
    }
}
```

### 2.3 Immutability Example

```java
public class StringImmutability {
    public static void main(String[] args) {
        String s1 = "Hello";
        String s2 = s1.concat(" World");
        System.out.println(s1); // Hello
        System.out.println(s2); // Hello World
    }
}
```

---

## 3. StringBuilder (Mutable & Non-Synchronized)

`StringBuilder` provides a mutable sequence of characters and is not synchronized, making it faster than `StringBuffer` in single-threaded environments.

### 3.1 Creating a StringBuilder

```java
public class StringBuilderExample {
    public static void main(String[] args) {
        StringBuilder sb = new StringBuilder("Hello");
        sb.append(" World"); // Append
        System.out.println(sb);
    }
}
```

### 3.2 Common Methods

```java
public class StringBuilderMethods {
    public static void main(String[] args) {
        StringBuilder sb = new StringBuilder("Java");
        sb.append(" Programming");
        sb.insert(4, " is Awesome");
        sb.replace(5, 7, "was");
        sb.delete(5, 8);
        sb.reverse();
        System.out.println(sb);
    }
}
```

---

## 4. StringBuffer (Mutable & Synchronized)

`StringBuffer` is like `StringBuilder`, but thread-safe due to synchronization.

### 4.1 Creating a StringBuffer

```java
public class StringBufferExample {
    public static void main(String[] args) {
        StringBuffer sb = new StringBuffer("Hello");
        sb.append(" World"); // Append
        System.out.println(sb);
    }
}
```

### 4.2 Common Methods

```java
public class StringBufferMethods {
    public static void main(String[] args) {
        StringBuffer sb = new StringBuffer("Java");
        sb.append(" Programming");
        sb.insert(4, " is Awesome");
        sb.replace(5, 7, "was");
        sb.delete(5, 8);
        sb.reverse();
        System.out.println(sb);
    }
}
```

---

## 5. Performance Comparison

| Feature     | String | StringBuilder | StringBuffer |
| ----------- | ------ | ------------- | ------------ |
| Mutable     | No     | Yes           | Yes          |
| Thread-safe | Yes    | No            | Yes          |
| Performance | Slow   | Fast          | Slow         |

### 5.1 Performance Test

```java
public class PerformanceTest {
    public static void main(String[] args) {
        long startTime, endTime;

        // String Performance
        startTime = System.currentTimeMillis();
        String str = "";
        for (int i = 0; i < 10000; i++) {
            str += i;
        }
        endTime = System.currentTimeMillis();
        System.out.println("String Time: " + (endTime - startTime) + " ms");

        // StringBuilder Performance
        startTime = System.currentTimeMillis();
        StringBuilder sb = new StringBuilder();
        for (int i = 0; i < 10000; i++) {
            sb.append(i);
        }
        endTime = System.currentTimeMillis();
        System.out.println("StringBuilder Time: " + (endTime - startTime) + " ms");
    }
}
```

---

## 6. When to Use What?

- Use **String** when immutability is required (e.g., storing constants, multi-threaded safety without synchronization).
- Use **StringBuilder** when performance is needed and thread safety is not required.
- Use **StringBuffer** when working in a multi-threaded environment where synchronization is needed.

---

## 7. Conclusion

Understanding `String`, `StringBuilder`, and `StringBuffer` is crucial for efficient Java programming. Choosing the right one based on performance and thread safety considerations can optimize your application.


