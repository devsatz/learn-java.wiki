
# Tricky Java Questions with Solutions

## Inheritance & Polymorphism  

**1. What will be the output of method overriding with instance and static methods?**  

```java
class Parent {
    void instanceMethod() {
        System.out.println("Instance Method in Parent");
    }
    
    static void staticMethod() {
        System.out.println("Static Method in Parent");
    }
}

class Child extends Parent {
    @Override
    void instanceMethod() {
        System.out.println("Instance Method in Child");
    }

    static void staticMethod() {
        System.out.println("Static Method in Child");
    }
}

public class MethodHidingExample {
    public static void main(String[] args) {
        Parent obj = new Child();
        obj.instanceMethod();  // Method overriding (calls Child’s instanceMethod)
        obj.staticMethod();    // Static method hiding (calls Parent’s staticMethod)
    }
}
```

**Output:**  
```
Instance Method in Child
Static Method in Parent
```

**Explanation:**  
- **Instance methods follow runtime polymorphism**, so the method from `Child` class is called.  
- **Static methods are not overridden** but hidden. They are resolved at **compile time** based on the reference type.  

---

**2. What happens when a child class constructor calls a parent constructor explicitly?**  

```java
class Parent {
    Parent(int x) {
        System.out.println("Parent Constructor: " + x);
    }
}

class Child extends Parent {
    Child() {
        super(10); // Explicitly calling Parent class constructor
        System.out.println("Child Constructor");
    }
}

public class ConstructorExample {
    public static void main(String[] args) {
        new Child();
    }
}
```

**Output:**  
```
Parent Constructor: 10
Child Constructor
```

**Explanation:**  
- A **child class constructor must call** the **parent class constructor**.  
- If the parent class has **parameterized constructors**, we must explicitly call `super(arguments)`.  

---

**3. Can we override a private method in Java?**  

```java
class Parent {
    private void display() {
        System.out.println("Private method in Parent");
    }
}

class Child extends Parent {
    private void display() {  // Not overriding, it's a new method
        System.out.println("Private method in Child");
    }
}

public class PrivateMethodExample {
    public static void main(String[] args) {
        Parent obj = new Child();
        // obj.display(); // Compile-time error
    }
}
```

**Explanation:**  
- **Private methods are not inherited**, so overriding is **not possible**.  
- The `display()` method in `Child` is a completely **new method**, not an overridden method.  

---

**4. What happens if a method in a child class has a different return type? (Covariant Return Types)**  

```java
class Parent {
    Parent getInstance() {
        return this;
    }
}

class Child extends Parent {
    @Override
    Child getInstance() {  // Covariant return type
        return this;
    }
}

public class CovariantExample {
    public static void main(String[] args) {
        Parent obj = new Child();
        System.out.println(obj.getInstance().getClass().getSimpleName()); // Child
    }
}
```

**Output:**  
```
Child
```

**Explanation:**  
- **Covariant return types** allow the overriding method to return a **subtype** of the return type in the parent class.  

---

**5. What happens when a child class does not override an abstract method?**  

```java
abstract class Parent {
    abstract void show();
}

class Child extends Parent {
    // No override
}

public class AbstractExample {
    public static void main(String[] args) {
        // Parent obj = new Child();  // Compile-time error
    }
}
```

**Explanation:**  
- If `Child` does not override the **abstract method**, then it also becomes an **abstract class**.  
- **If we try to instantiate Child, it will cause a compile-time error.**  

---

**6. Can a constructor be overridden in Java?**  

```java
class Parent {
    Parent() {
        System.out.println("Parent Constructor");
    }
}

class Child extends Parent {
    Child() {
        System.out.println("Child Constructor");
    }
}

public class ConstructorOverridingExample {
    public static void main(String[] args) {
        new Child();
    }
}
```

**Output:**  
```
Parent Constructor
Child Constructor
```

**Explanation:**  
- **Constructors cannot be overridden** because they are not inherited.  
- **Constructors of parent classes are always called first** when creating an object of a child class.  

---

**7. What happens if a parent and child class have the same method but different exceptions?**  

```java
class Parent {
    void show() throws Exception {
        System.out.println("Parent method");
    }
}

class Child extends Parent {
    // @Override
    void show() throws RuntimeException {  // Allowed: Unchecked exception
        System.out.println("Child method");
    }
}

public class ExceptionExample {
    public static void main(String[] args) {
        Parent obj = new Child();
        obj.show();
    }
}
```

**Output:**  
```
Child method
```

**Explanation:**  
- A child class can **only throw the same or a subclass of the exception** thrown by the parent method.  
- **Checked exceptions must match, but unchecked exceptions are allowed to change.**  

---

**8. What happens when we call `super()` inside a method (not constructor)?**  

```java
class Parent {
    void display() {
        System.out.println("Parent method");
    }
}

class Child extends Parent {
    void display() {
        super.display();  // Calling Parent’s method
        System.out.println("Child method");
    }
}

public class SuperMethodExample {
    public static void main(String[] args) {
        Child obj = new Child();
        obj.display();
    }
}
```

**Output:**  
```
Parent method
Child method
```

**Explanation:**  
- `super.display();` **explicitly calls the parent class method** before executing the child class method.  

---

**9. What happens when a method has the same name in both an interface and a class?**  

```java
interface A {
    default void show() {
        System.out.println("Interface A");
    }
}

class B {
    void show() {
        System.out.println("Class B");
    }
}

class C extends B implements A {
    // No need to override `show()`, Class B wins
}

public class DiamondProblemExample {
    public static void main(String[] args) {
        C obj = new C();
        obj.show();  // Class B’s method wins
    }
}
```

**Output:**  
```
Class B
```

**Explanation:**  
- **Class wins over an interface** if there’s a conflict in method resolution.  
- **Class `C` inherits `show()` from `B`**, so the interface method is ignored.  

---

**10. What is the output when a parent class reference holds a child object but calls its own method?**  

```java
class Parent {
    void show() {
        System.out.println("Parent method");
    }
}

class Child extends Parent {
    void show() {
        System.out.println("Child method");
    }
    
    void special() {
        System.out.println("Child-specific method");
    }
}

public class ReferenceExample {
    public static void main(String[] args) {
        Parent obj = new Child();
        obj.show();    // Calls Child's method (Polymorphism)
        // obj.special();  // Compile-time error
    }
}
```

**Output:**  
```
Child method
```

**Explanation:**  
- **Dynamic method dispatch (runtime polymorphism) calls the overridden method of the child.**  
- **Parent reference cannot access child-specific methods.**  

---

## Multithreading

**1. What happens when we call `start()` twice on the same thread?**  

```java
class MyThread extends Thread {
    public void run() {
        System.out.println("Thread is running...");
    }
}

public class StartTwiceExample {
    public static void main(String[] args) {
        MyThread t = new MyThread();
        t.start();
        t.start();  // IllegalThreadStateException
    }
}
```

**Output:**  
```
Thread is running...
Exception in thread "main" java.lang.IllegalThreadStateException
```

**Explanation:**  
- Calling `start()` on a thread that has already started **throws `IllegalThreadStateException`** because a thread can only be started **once**.  

---

**2. What happens if we override `run()` but do not call `start()`?**  

```java
class MyThread extends Thread {
    public void run() {
        System.out.println("Thread is running...");
    }
}

public class RunWithoutStartExample {
    public static void main(String[] args) {
        MyThread t = new MyThread();
        t.run(); // Calls run() as a normal method, not a separate thread
    }
}
```

**Output:**  
```
Thread is running...
```

**Explanation:**  
- Calling `run()` directly **does not create a new thread**, it simply runs the method in the current thread.  

---

**3. What happens when we call `sleep()` inside `synchronized` method?**  

```java
class MyThread extends Thread {
    public synchronized void run() {
        System.out.println(Thread.currentThread().getName() + " is executing...");
        try {
            Thread.sleep(2000);  // Thread goes to sleep but does not release the lock
        } catch (InterruptedException e) {
            e.printStackTrace();
        }
        System.out.println(Thread.currentThread().getName() + " finished execution.");
    }
}

public class SleepInSynchronizedExample {
    public static void main(String[] args) {
        MyThread t = new MyThread();
        
        Thread t1 = new Thread(t, "Thread-1");
        Thread t2 = new Thread(t, "Thread-2");

        t1.start();
        t2.start();
    }
}
```

**Output:**  
```
Thread-1 is executing...
(Thread-1 sleeps for 2 seconds)
Thread-1 finished execution.
Thread-2 is executing...
(Thread-2 sleeps for 2 seconds)
Thread-2 finished execution.
```

**Explanation:**  
- `sleep()` **does not release the lock**, so `Thread-2` has to wait until `Thread-1` completes.  
- The execution is **sequential, not parallel**, because of synchronization.  

---

**4. Can we override `start()` method?**  

```java
class MyThread extends Thread {
    public void start() {
        System.out.println("Start method overridden.");
    }

    public void run() {
        System.out.println("Thread is running...");
    }
}

public class OverrideStartExample {
    public static void main(String[] args) {
        MyThread t = new MyThread();
        t.start();  // Overridden start() is called, not the original Thread start()
    }
}
```

**Output:**  
```
Start method overridden.
```

**Explanation:**  
- If we override `start()`, the JVM **will not invoke `run()` on a new thread**, it will just execute the overridden `start()` as a normal method.  

---

**5. Can a thread execute two different tasks at the same time?**  

```java
class Task1 extends Thread {
    public void run() {
        System.out.println("Task 1 running...");
    }
}

class Task2 extends Thread {
    public void run() {
        System.out.println("Task 2 running...");
    }
}

public class MultipleTasksExample {
    public static void main(String[] args) {
        Task1 t1 = new Task1();
        Task2 t2 = new Task2();

        t1.start();
        t2.start();
    }
}
```

**Output:**  
```
Task 1 running...
Task 2 running...
```

**Explanation:**  
- A single thread **cannot run multiple tasks at the same time**, but multiple threads can run different tasks concurrently.  

---

**6. What happens when a thread calls `wait()` on an object?**  

```java
class MyThread extends Thread {
    public void run() {
        synchronized (this) {
            try {
                System.out.println(Thread.currentThread().getName() + " waiting...");
                wait();
                System.out.println(Thread.currentThread().getName() + " resumed...");
            } catch (InterruptedException e) {
                e.printStackTrace();
            }
        }
    }
}

public class WaitExample {
    public static void main(String[] args) throws InterruptedException {
        MyThread t = new MyThread();
        t.start();

        Thread.sleep(2000); // Let the thread start and call wait()
        synchronized (t) {
            t.notify();  // Resumes the waiting thread
        }
    }
}
```

**Output:**  
```
Thread-0 waiting...
(Thread-0 waits)
Thread-0 resumed...
```

**Explanation:**  
- `wait()` makes the thread **wait indefinitely** until another thread calls `notify()`.  

---

**7. What happens when we call `notify()` without `wait()`?**  

```java
class NotifyWithoutWait {
    public static void main(String[] args) {
        synchronized (NotifyWithoutWait.class) {
            NotifyWithoutWait.class.notify(); // Throws IllegalMonitorStateException
        }
    }
}
```

**Output:**  
```
Exception in thread "main" java.lang.IllegalMonitorStateException
```

**Explanation:**  
- `notify()` must be called inside a synchronized block where `wait()` was already used.  
- Calling `notify()` without `wait()` **throws `IllegalMonitorStateException`**.  

---

**8. Can two threads access a synchronized method at the same time?**  

```java
class SharedResource {
    synchronized void display() {
        System.out.println(Thread.currentThread().getName() + " is executing...");
        try { Thread.sleep(1000); } catch (InterruptedException e) {}
        System.out.println(Thread.currentThread().getName() + " finished execution.");
    }
}

public class SynchronizedMethodExample {
    public static void main(String[] args) {
        SharedResource obj = new SharedResource();

        Thread t1 = new Thread(() -> obj.display(), "Thread-1");
        Thread t2 = new Thread(() -> obj.display(), "Thread-2");

        t1.start();
        t2.start();
    }
}
```

**Output:**  
```
Thread-1 is executing...
(Thread-1 sleeps for 1 second)
Thread-1 finished execution.
Thread-2 is executing...
(Thread-2 sleeps for 1 second)
Thread-2 finished execution.
```

**Explanation:**  
- Only **one thread can access a synchronized method** at a time because it locks the object.  

---

**9. What is the effect of using `volatile` on a variable?**  

```java
class VolatileExample extends Thread {
    private volatile boolean running = true;

    public void run() {
        while (running) {
            System.out.println("Thread is running...");
            try { Thread.sleep(500); } catch (InterruptedException e) {}
        }
        System.out.println("Thread stopped.");
    }

    public void stopThread() {
        running = false;
    }
}

public class VolatileTest {
    public static void main(String[] args) throws InterruptedException {
        VolatileExample t = new VolatileExample();
        t.start();

        Thread.sleep(2000);
        t.stopThread();  // Stops the thread
    }
}
```

**Output:**  
```
Thread is running...
(Thread prints multiple times)
Thread stopped.
```

**Explanation:**  
- The `volatile` keyword ensures **changes to `running` are immediately visible** to all threads.  

---

**10. What happens if we don't handle `InterruptedException` in a sleeping thread?**  

```java
class MyThread extends Thread {
    public void run() {
        try {
            Thread.sleep(5000);
        } catch (InterruptedException e) {
            System.out.println("Thread was interrupted!");
        }
    }
}

public class InterruptedExample {
    public static void main(String[] args) {
        MyThread t = new MyThread();
        t.start();
        t.interrupt();
    }
}
```

**Output:**  
```
Thread was interrupted!
```

**Explanation:**  
- When a sleeping thread is **interrupted**, `InterruptedException` is thrown, stopping the sleep.  

---

## String, String builder and String buffer
**1. What will be the output of this StringBuilder code?**

```java
public class Test {
    public static void main(String[] args) {
        StringBuilder sb1 = new StringBuilder("Hello");
        StringBuilder sb2 = new StringBuilder("Hello");

        System.out.println(sb1.equals(sb2));
    }
}
```

**Output:**
```
false
```

**Explanation:**
- `StringBuilder` does not override `equals()`, so it uses the default `Object.equals()`, which checks **reference equality**, not content.

**2. What will be the output of this code?**

```java
public class Test {
    public static void main(String[] args) {
        String s1 = "Java";
        String s2 = new String("Java");
        String s3 = "Java";

        System.out.println(s1 == s2);
        System.out.println(s1 == s3);
        System.out.println(s1.equals(s2));
    }
}
```

**Output:**
```
false
true
true
```

**Explanation:**
- `s1 == s2` is `false` because `s2` is a new object in heap memory.
- `s1 == s3` is `true` because both refer to the same string literal in the string pool.
- `.equals()` compares the values, which are the same.

**3. What will be the output of this substring code?**

```java
public class Test {
    public static void main(String[] args) {
        String s = "abcdef";
        s = s.substring(2, 4);
        System.out.println(s);
    }
}
```

**Output:**
```
cd
```

**Explanation:**
- `substring(2,4)` extracts characters from index 2 to 3 (`'c'` and `'d'`).

**4. String Interning and Equality**

```java
public class StringIntern {
    public static void main(String[] args) {
        String s1 = "hello";
        String s2 = new String("hello");
        String s3 = s2.intern();
        System.out.println(s1 == s2);
        System.out.println(s1 == s3);
    }
}
```
**Output:**
```
false
true
```
**Explanation:**
* s1 is a string literal, so it's placed in the string pool.
* s2 is created using new String(), so it's a new object on the heap, not the string pool. s1 == s2 is false.
* s3 is assigned the result of s2.intern(). intern() checks if a string equal to s2 exists in the string pool. If it does, it returns the reference from the pool; otherwise, it adds s2 to the pool and returns the reference. Therefore, s3 points to the same object as s1, making s1 == s3 true.

**5. String Concatenation and Performance**
```java
public class StringConcat {
    public static void main(String[] args) {
        String result = "";
        for (int i = 0; i < 10000; i++) {
            result += "a";
        }
        System.out.println(result.length());
    }
}
```
**Output:**
```
10000
```
**Explanation:**
* While the output is correct, this code is extremely inefficient. Each `+=` operation creates a new `String` object. Using `StringBuilder` or `StringBuffer` would be significantly faster for repeated string concatenation.

**6. Substring and Original String**
```java
public class SubstringTest {
    public static void main(String[] args) {
        String str = "abcdef";
        String sub = str.substring(2, 4);
        str = str + "ghi";
        System.out.println(sub);
    }
}
```
**Output:**
```
cd
```
**Explanation:**
* `substring()` creates a new `String` object. Modifying `str` later doesn't affect the `sub` string. String objects are immutable.

**7. String Split and Regular Expressions**
```java
public class StringSplit {
    public static void main(String[] args) {
        String str = "a.b.c.d";
        String[] parts = str.split(".");
        System.out.println(parts.length);
    }
}
```
**Output:**
```
0
```
**Explanation:**
* `split()` takes a regular expression. The dot (`.`) in regex matches any character. To split on a literal dot, you need to escape it: `str.split("\\.")`. Without escaping, the entire string is interpreted as a single match, resulting in an empty array.

**8. String Replace and Regex**
```java
public class StringReplace {
    public static void main(String[] args) {
        String str = "abc$def$ghi";
        String result = str.replaceAll("$", "X");
        System.out.println(result);
    }
}
```
**Output:**
```
XabcXdefXghiX
```
**Explanation:**
* In regex, `$` matches the end of the string. `replaceAll()` inserts "X" at every position where the end of the string is found, which includes the beginning, between characters, and the actual end.

**9. String Format and Null Arguments**
```java
public class StringFormat {
    public static void main(String[] args) {
        String str = String.format("Value: %s", null);
        System.out.println(str);
    }
}
```
**Output:**
```
Value: null
```
**Explanation:**
* `String.format()` handles `null` arguments gracefully by converting them to the string "null".

**10. String ReplaceFirst and Regex**
```java
public class ReplaceFirstTest {
    public static void main(String[] args) {
        String str = "abababa";
        String result = str.replaceFirst("aba", "X");
        System.out.println(result);
    }
}
```
**Output:**
```
Xbaba
```
**Explanation:**
* replaceFirst() replaces only the first occurrence of the regex pattern.

**11. String IndexOf and Unicode**
```java
public class UnicodeIndex {
    public static void main(String[] args) {
        String str = "a\uD83D\uDE00b";
        System.out.println(str.indexOf("b"));
    }
}
```
**Output:**
```
3
```
**Explanation:**
* `\uD83D\uDE00` is a surrogate pair representing a single Unicode character (a smiley face). `indexOf()` correctly counts it as one character.

**12. String Length and Unicode**
```java
public class UnicodeLength {
    public static void main(String[] args) {
        String str = "a\uD83D\uDE00b";
        System.out.println(str.length());
    }
}
```
**Output:**
```
3
```
**Explanation:**
* Even though the unicode smiley face is represented by two char values, it is treated as a single character, thus the length is 3.

**13. String Equals and Case Sensitivity**
```java
public class EqualsCase {
    public static void main(String[] args) {
        String s1 = "Java";
        String s2 = "java";
        System.out.println(s1.equals(s2));
        System.out.println(s1.equalsIgnoreCase(s2));
    }
}
```
**Output:**
```
false
true
```
**Explanation:**
* `equals()` performs a case-sensitive comparison, while `equalsIgnoreCase()` ignores case.

**14. String Trim and Unicode Spaces**
```java
public class TrimUnicode {
    public static void main(String[] args) {
        String str = "\u2005abc\u2005";
        System.out.println(str.trim().length());
    }
}
```
**Output:**
```
5
```
**Explanation:**
* `trim()` removes only leading and trailing whitespace characters with code points less than or equal to `U+0020`. `\u2005` is a four-per-em space, which is not trimmed.

**15. String ValueOf and Null**
```java
public class ValueOfNull {
    public static void main(String[] args) {
        String str = String.valueOf(null);
        System.out.println(str);
    }
}
```
**Output:**
```
null
```
**Explanation:**
* `String.valueOf(null)` returns the string "null".

**16. String RegionMatches**
```java
public class RegionMatchesTest {
    public static void main(String[] args) {
        String str1 = "ABCDEFG";
        String str2 = "abcdefg";
        boolean result = str1.regionMatches(true, 0, str2, 0, 3);
        System.out.println(result);
    }
}
```
**Output:**
```
true
```
**Explanation:**
* `regionMatches(true, 0, str2, 0, 3)` compares the specified regions of the strings, ignoring case (due to the `true` argument).

**17. String CodePointAt and Surrogate Pairs**
```java
public class CodePointAtTest {
    public static void main(String[] args) {
        String str = "a\uD83D\uDE00b";
        System.out.println(str.codePointAt(1));
    }
}
```
**Output:**
```
128512
```
**Explanation:**
* `codePointAt()` returns the Unicode code point at the given index, handling surrogate pairs correctly.

**18. String Concat and Null**
```java
public class ConcatNull {
    public static void main(String[] args) {
        String str = "abc".concat(null);
        System.out.println(str);
    }
}
```
**Output:**
```
java.lang.NullPointerException
```
**Explanation:**
* The concat method throws a null pointer exception if the String that is being concatinated is null.

**19. String Matches and Regex Anchors**
```java
public class MatchesAnchor {
    public static void main(String[] args) {
        String str = "abc\nxyz";
        System.out.println(str.matches("abc$"));
    }
}
```
**Output:**
```
false
```
**Explanation:**
* The `$` anchor in regex matches the end of the entire string, not just the end of a line. `abc` is not at the end of the entire string.

**20. String Join and Empty Strings**
```java
public class StringJoin {
    public static void main(String[] args) {
        String result = String.join(",", "a", "", "b");
        System.out.println(result);
    }
}
```
**Output:**
```
a,,b
```
**Explanation:**
* `String.join()` includes empty strings in the result.

**21. String ReplaceAll and Backreferences**
```java
public class ReplaceAllBackref {
    public static void main(String[] args) {
        String str = "abc123def456";
        String result = str.replaceAll("(\\d+)", "[$1]");
        System.out.println(result);
    }
}
```
**Output:**
```
abc[123]def[456]
```
**Explanation:**
* `$1` in the replacement string refers to the first captured group (the digits).

**22. String ContentEquals and StringBuffer**
```java
public class ContentEqualsBuffer {
    public static void main(String[] args) {
        String str = "abc";
        StringBuffer sb = new StringBuffer("abc");
        System.out.println(str.contentEquals(sb));
    }
}
```
**Output:**
```
true
```
**Explanation:**
* `contentEquals()` compares the character sequence of the string with the character sequence of the `StringBuffer`.

**23. String Format and Floating-Point Precision**
```java
public class FormatPrecision {
    public static void main(String[] args) {
        System.out.println(String.format("%.2f", 1.12345));
    }
}
```
**Output:**
```
1.12
```
**Explanation:**
* `%.2f` formats a floating-point number with two decimal places, rounding the result.
---

## Exception handling
**1. What will be the output of this tricky try-catch-finally code?**

```java
public class Test {
    public static void main(String[] args) {
        System.out.println(testMethod());
    }

    static int testMethod() {
        try {
            return 1;
        } catch (Exception e) {
            return 2;
        } finally {
            return 3;
        }
    }
}
```

**Output:**
```
3
```

**Explanation:**
- **`finally` block always executes** and overrides the return value.
---
## Collections
**1. What will be the output of this tricky HashMap code?**

```java
import java.util.*;

public class Test {
    public static void main(String[] args) {
        Map<String, Integer> map = new HashMap<>();
        map.put(null, 10);
        map.put(null, 20);

        System.out.println(map.get(null));
    }
}
```

**Output:**
```
20
```

**Explanation:**
- `HashMap` allows **one null key**, so the second `put(null, 20)` overwrites the first.

**2. What will be the output of this tricky LinkedHashMap code?**

```java
import java.util.*;

public class Test {
    public static void main(String[] args) {
        Map<Integer, String> map = new LinkedHashMap<>();
        map.put(3, "Three");
        map.put(1, "One");
        map.put(2, "Two");
        
        for (Map.Entry<Integer, String> entry : map.entrySet()) {
            System.out.print(entry.getValue() + " ");
        }
    }
}
```

**Output:**
```
Three One Two
```

**Explanation:**
- `LinkedHashMap` maintains insertion order, so elements are retrieved in the order they were inserted.

**3. What will be the output of this tricky TreeSet code?**

```java
import java.util.*;

public class Test {
    public static void main(String[] args) {
        Set<String> set = new TreeSet<>();
        set.add("banana");
        set.add("apple");
        set.add("orange");
        set.add("banana");

        System.out.println(set);
    }
}
```

**Output:**
```
[apple, banana, orange]
```

**Explanation:**
- `TreeSet` stores elements in **sorted order** and does not allow duplicates.

**4. What will be the output of this tricky PriorityQueue code?**

```java
import java.util.*;

public class Test {
    public static void main(String[] args) {
        Queue<Integer> pq = new PriorityQueue<>();
        pq.add(10);
        pq.add(5);
        pq.add(20);

        while (!pq.isEmpty()) {
            System.out.print(pq.poll() + " ");
        }
    }
}
```

**Output:**
```
5 10 20
```

**Explanation:**
- `PriorityQueue` maintains a **min-heap** by default, so the smallest element is removed first.

**5. What will be the output of this tricky HashMap iteration code?**

```java
import java.util.*;

public class Test {
    public static void main(String[] args) {
        Map<String, Integer> map = new HashMap<>();
        map.put("A", 1);
        map.put("B", 2);
        map.put("C", 3);

        for (String key : map.keySet()) {
            map.put("D", 4); // Modifying during iteration
        }
    }
}
```

**Output:**
```
Exception in thread "main" java.util.ConcurrentModificationException
```

**Explanation:**
- Modifying a `HashMap` while iterating using `keySet()` leads to `ConcurrentModificationException`.

**6. What will be the output of this tricky List sorting code?**

```java
import java.util.*;

public class Test {
    public static void main(String[] args) {
        List<String> list = Arrays.asList("apple", "Banana", "cherry");
        Collections.sort(list);
        System.out.println(list);
    }
}
```

**Output:**
```
[Banana, apple, cherry]
```

**Explanation:**
- Sorting is case-sensitive, and uppercase letters come before lowercase letters in ASCII.

**7. What will be the output of this tricky Vector code?**

```java
import java.util.*;

public class Test {
    public static void main(String[] args) {
        Vector<Integer> vector = new Vector<>();
        vector.add(1);
        vector.add(2);
        vector.add(3);
        
        for (Integer i : vector) {
            vector.add(4); // Modifying during iteration
        }
    }
}
```

**Output:**
```
Exception in thread "main" java.util.ConcurrentModificationException
```

**Explanation:**
- Even though `Vector` is synchronized, modifying it during iteration leads to `ConcurrentModificationException`.

---
## Other topics

**1. What will be the output of the below code?**

```java
public class Test {
    public static void main(String[] args) {
        Integer a = 128, b = 128;
        Integer c = 127, d = 127;

        System.out.println(a == b);
        System.out.println(c == d);
    }
}
```

**Output:**
```
false
true
```

**Explanation:**
- Java caches integers between `-128` and `127`. So `c` and `d` refer to the same object.
- `a` and `b` are outside this range, so separate objects are created.

---