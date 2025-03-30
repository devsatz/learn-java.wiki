Here’s a **comprehensive guide** on **String Methods in Java** with explanations and **code examples** in markdown format.  

---

# **Java String Methods**  

## **1. Introduction to Strings in Java**  
In Java, a **String** is an **immutable sequence of characters** stored as a **char array**. Strings are represented by the `String` class in `java.lang` package.  

### **Creating Strings**
```java
public class StringExample {
    public static void main(String[] args) {
        // Using String literal (Stored in String Pool)
        String s1 = "Hello";

        // Using new keyword (Stored in Heap Memory)
        String s2 = new String("Hello");

        System.out.println(s1);
        System.out.println(s2);
    }
}
```
---
## **2. Important String Methods**  

### **2.1 Length of a String**  
The `length()` method returns the number of characters in a string.  
```java
public class StringLengthExample {
    public static void main(String[] args) {
        String s = "Java Programming";
        System.out.println("Length: " + s.length());  // Output: 16
    }
}
```

---

### **2.2 Check if String is Empty or Blank**  
- `isEmpty()` → Returns `true` if the string is empty (`""`).  
- `isBlank()` → Returns `true` if the string contains only whitespace characters.  

```java
public class StringEmptyExample {
    public static void main(String[] args) {
        String s1 = "";
        String s2 = "   ";

        System.out.println(s1.isEmpty());  // true
        System.out.println(s2.isBlank());  // true
    }
}
```

---

### **2.3 Convert String to Uppercase & Lowercase**  
- `toUpperCase()` → Converts all characters to uppercase.  
- `toLowerCase()` → Converts all characters to lowercase.  

```java
public class StringCaseExample {
    public static void main(String[] args) {
        String str = "Java";

        System.out.println(str.toUpperCase());  // JAVA
        System.out.println(str.toLowerCase());  // java
    }
}
```

---

### **2.4 Extract a Character from String**  
The `charAt(int index)` method returns the character at a specific index.  
```java
public class StringCharAtExample {
    public static void main(String[] args) {
        String s = "Java";
        System.out.println(s.charAt(1));  // Output: 'a'
    }
}
```

---

### **2.5 Check if a String Contains Another String**  
The `contains()` method returns `true` if the string contains the specified sequence.  
```java
public class StringContainsExample {
    public static void main(String[] args) {
        String s = "Java is powerful";
        System.out.println(s.contains("power"));  // true
    }
}
```

---

### **2.6 Check if Two Strings are Equal**  
- `equals()` → Case-sensitive comparison.  
- `equalsIgnoreCase()` → Case-insensitive comparison.  

```java
public class StringEqualsExample {
    public static void main(String[] args) {
        String s1 = "Java";
        String s2 = "java";

        System.out.println(s1.equals(s2));           // false
        System.out.println(s1.equalsIgnoreCase(s2)); // true
    }
}
```

---

### **2.7 Compare Strings Using `compareTo()`**  
- Returns **0** if equal  
- Returns **negative** if the first string is smaller  
- Returns **positive** if the first string is greater  

```java
public class StringCompareExample {
    public static void main(String[] args) {
        String s1 = "Apple";
        String s2 = "Banana";

        System.out.println(s1.compareTo(s2));  // Negative (-1)
    }
}
```

---

### **2.8 Find Index of a Character or Substring**  
- `indexOf()` → Returns the first occurrence index.  
- `lastIndexOf()` → Returns the last occurrence index.  

```java
public class StringIndexExample {
    public static void main(String[] args) {
        String s = "Programming";

        System.out.println(s.indexOf('g'));   // 3
        System.out.println(s.lastIndexOf('g'));// 10
    }
}
```

---

### **2.9 Extract Substring from a String**  
The `substring()` method extracts a part of the string.  

```java
public class StringSubstringExample {
    public static void main(String[] args) {
        String s = "Hello World";

        System.out.println(s.substring(6));     // "World"
        System.out.println(s.substring(0, 5));  // "Hello"
    }
}
```

---

### **2.10 Replace Characters in a String**  
- `replace(old, new)` → Replaces all occurrences of a character or substring.  
- `replaceAll(regex, replacement)` → Supports regular expressions.  

```java
public class StringReplaceExample {
    public static void main(String[] args) {
        String s = "Java is easy";

        System.out.println(s.replace("easy", "powerful"));  // Java is powerful
        System.out.println(s.replaceAll("\\s", "-"));       // Java-is-easy
    }
}
```

---

### **2.11 Trim Leading & Trailing Spaces**  
- `trim()` → Removes spaces from both ends.  
- `strip()` → More Unicode-aware alternative.  

```java
public class StringTrimExample {
    public static void main(String[] args) {
        String s = "  Java  ";

        System.out.println(s.trim());  // "Java"
        System.out.println(s.strip()); // "Java"
    }
}
```

---

### **2.12 Convert String to Array**  
- Convert string to **char array** → `toCharArray()`  
- Convert string to **string array** (split) → `split()`  

```java
public class StringSplitExample {
    public static void main(String[] args) {
        String s = "Java,Python,C++";

        // Convert to array
        String[] languages = s.split(",");

        for (String lang : languages) {
            System.out.println(lang);
        }
    }
}
```

---

### **2.13 Join Strings**  
The `join()` method joins multiple strings using a delimiter.  

```java
public class StringJoinExample {
    public static void main(String[] args) {
        String joined = String.join("-", "Java", "Python", "C++");
        System.out.println(joined);  // Java-Python-C++
    }
}
```

---

### **2.14 Convert Other Types to String**  
Use `String.valueOf()` to convert primitives to strings.  

```java
public class StringValueOfExample {
    public static void main(String[] args) {
        int num = 100;
        double price = 99.99;

        String str1 = String.valueOf(num);
        String str2 = String.valueOf(price);

        System.out.println(str1);  // "100"
        System.out.println(str2);  // "99.99"
    }
}
```

---

### **2.15 String Immutability in Java**  
Strings are **immutable** (cannot be changed once created). Modifying a string creates a new object in memory.

```java
public class StringImmutableExample {
    public static void main(String[] args) {
        String s = "Java";
        s.concat(" Programming"); // New object created

        System.out.println(s);  // Output: Java (unchanged)
    }
}
```

> **Solution? Use `StringBuilder` for better performance in modifications.**  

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


