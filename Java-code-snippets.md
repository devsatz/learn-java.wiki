# Tricky Java Questions with Solutions

## Inheritance and polymorphism
**1. What will be the output of the below code?**

```java
class A {
    int i = 10;

    public A() {
        System.out.println("A Constructor: i = " + i);
        print();
        i = 20;
    }

    void print() {
        System.out.println("A print: i = " + i);
    }
}

class B extends A {
    int i = 30;

    public B() {
        System.out.println("B Constructor: i = " + i);
    }

    void print() {
        System.out.println("B print: i = " + i);
    }

    public static void main(String[] args) {
        A obj = new B();
    }
}
```

**Output:**
```
A Constructor: i = 10
B print: i = 0
B Constructor: i = 30
```

**Explanation:**
- The constructor of `A` calls `print()`, but since `B` overrides `print()`, it executes `B`'s version.
- At this point, `B`'s field `i` is not initialized yet, so it prints `0`.

---

## Multithreading
**1. What will be the output of this tricky multi-threading code?**

```java
class Test extends Thread {
    public void run() {
        for (int i = 0; i < 3; i++) {
            System.out.print(Thread.currentThread().getName() + " ");
        }
    }

    public static void main(String[] args) {
        Test t1 = new Test();
        Test t2 = new Test();

        t1.run(); 
        t2.run(); 

        t1.start();
        t2.start();
    }
}
```

**Possible Output:**
```
main main main main main main Thread-0 Thread-0 Thread-0 Thread-1 Thread-1 Thread-1
```

**Explanation:**
- `t1.run();` and `t2.run();` are normal method calls, so they execute in the `main` thread.
- `t1.start();` and `t2.start();` start new threads.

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