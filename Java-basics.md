# Java Basics  

## 1. JVM, JRE, and JDK  

### **1.1 Java Virtual Machine (JVM)**
The **JVM (Java Virtual Machine)** is responsible for running Java bytecode. It provides features like:  
- **Memory Management** (Heap, Stack)  
- **Garbage Collection**  
- **Security**  
- **Platform Independence**  

> **JVM is platform-dependent**, but Java bytecode is platform-independent.

### **1.2 Java Runtime Environment (JRE)**
The **JRE (Java Runtime Environment)** includes everything needed to run Java applications:  
- JVM  
- Java libraries (rt.jar, tools.jar, etc.)  
- Supporting files  

> **JRE does not contain a compiler**, so it is used only to **run** Java programs.

### **1.3 Java Development Kit (JDK)**
The **JDK (Java Development Kit)** is required for developing Java applications. It includes:  
- **JRE** (JVM + Libraries)  
- **Java Compiler (javac)**  
- **Debugger, Documentation Generator (javadoc), and other tools**  

> **JDK is required for both compiling and running Java programs.**

**JVM, JRE, and JDK Diagram:**  
```
JDK = JRE + Development Tools  
JRE = JVM + Libraries  
```

---

## 2. Data Types in Java  

Java has **two types of data types**:  

### **2.1 Primitive Data Types**
Primitive types store simple values **directly in memory**.  

| Data Type | Size  | Default Value | Example  |
|-----------|------|--------------|----------|
| `byte`    | 1B   | 0            | `byte b = 100;` |
| `short`   | 2B   | 0            | `short s = 30000;` |
| `int`     | 4B   | 0            | `int i = 100000;` |
| `long`    | 8B   | 0L           | `long l = 1000000000L;` |
| `float`   | 4B   | 0.0f         | `float f = 10.5f;` |
| `double`  | 8B   | 0.0d         | `double d = 20.99;` |
| `char`    | 2B   | '\u0000'     | `char c = 'A';` |
| `boolean` | 1B   | false        | `boolean isJavaFun = true;` |

Example:
```java
public class DataTypesExample {
    public static void main(String[] args) {
        int number = 25;
        double price = 99.99;
        char grade = 'A';
        boolean isPassed = true;

        System.out.println("Number: " + number);
        System.out.println("Price: " + price);
        System.out.println("Grade: " + grade);
        System.out.println("Passed: " + isPassed);
    }
}
```

### **2.2 Non-Primitive Data Types**
Non-primitive types **store references** to objects in memory.

| Type      | Example  |
|-----------|----------|
| String    | `String name = "Java";` |
| Array     | `int[] arr = {1, 2, 3};` |
| Classes   | `Car myCar = new Car();` |
| Interfaces| `interface Animal { void sound(); }` |

---

## 3. Wrapper Classes  
Primitive data types in Java have **wrapper classes** in `java.lang` package.

| Primitive | Wrapper Class |
|-----------|--------------|
| `byte`    | `Byte` |
| `short`   | `Short` |
| `int`     | `Integer` |
| `long`    | `Long` |
| `float`   | `Float` |
| `double`  | `Double` |
| `char`    | `Character` |
| `boolean` | `Boolean` |

Example:
```java
public class WrapperExample {
    public static void main(String[] args) {
        Integer num = Integer.valueOf(10);
        Double price = Double.valueOf(99.99);
        
        System.out.println("Integer: " + num);
        System.out.println("Double: " + price);
    }
}
```

---

## 4. Autoboxing & Unboxing  

### **Autoboxing (Primitive → Wrapper)**
```java
public class AutoboxingExample {
    public static void main(String[] args) {
        int num = 10;
        Integer obj = num; // Autoboxing
        System.out.println(obj);
    }
}
```

### **Unboxing (Wrapper → Primitive)**
```java
public class UnboxingExample {
    public static void main(String[] args) {
        Integer obj = 20;
        int num = obj; // Unboxing
        System.out.println(num);
    }
}
```

---

## 5. Generics  

Generics provide **type safety** at compile time.

```java
import java.util.ArrayList;

public class GenericsExample {
    public static void main(String[] args) {
        ArrayList<Integer> list = new ArrayList<>();
        list.add(10);
        list.add(20);
        
        int num = list.get(0); // No type casting needed
        System.out.println(num);
    }
}
```

---

## 6. Flow Statements  

### **6.1 If-Else**
```java
if (x > 0) {
    System.out.println("Positive");
} else {
    System.out.println("Negative");
}
```

### **6.2 Switch**
```java
switch(day) {
    case 1: System.out.println("Monday"); break;
    default: System.out.println("Invalid");
}
```

---

## 7. Loops in Core Java  

### **7.1 For Loop**
```java
for (int i = 1; i <= 5; i++) {
    System.out.println(i);
}
```

### **7.2 While Loop**
```java
int i = 1;
while (i <= 5) {
    System.out.println(i);
    i++;
}
```

### **7.3 Do-While Loop**
```java
int i = 1;
do {
    System.out.println(i);
    i++;
} while (i <= 5);
```

---

## 8. Operators in Java  

### **Arithmetic Operators**
```java
int a = 10, b = 5;
System.out.println(a + b);  // Addition
```

### **Relational Operators**
```java
System.out.println(a > b);  // true
```

### **Logical Operators**
```java
System.out.println(a > 5 && b < 10);  // true
```

### **Bitwise Operators**
```java
System.out.println(a & b);  // Bitwise AND
```

### **Assignment Operators**
```java
a += 5;  // a = a + 5;
```

---

## 9. Main Method in Java  

```java
public class MainMethodExample {
    public static void main(String[] args) {
        System.out.println("Main Method Executed");
    }
}
```

### **Why is `main` static?**
- JVM calls `main` without creating an instance of the class.  
- If `main` was non-static, JVM would need to create an object, which leads to extra memory usage.  

---

## Conclusion  

This guide covers **JVM, JRE, JDK, data types, autoboxing, wrapper classes, generics, flow statements, loops, operators, and the main method** with **code examples**. Let me know if you need more details! 🚀