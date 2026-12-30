# **Day 1 – Java Foundations for DSA**

Day 1

December 30, 2026

# **Java Programming Fundamentals**

**Today's learning objectives**

- Understand Java program structure and execution.
- Revise variables and data types.
- Understand operators.
- Master conditional statements.
- Understand loops and nested loops.
- Implement basic Java programs independently.

## **1. Introduction to Java**

### **1.1 What is Java?**

Java is a high-level, object-oriented, class-based programming language developed by James Gosling and his team at Sun Microsystems.

Java was initially released in 1995.

It is widely used for:

- Enterprise applications.
- Backend development.
- Android application development.
- Banking and financial systems.
- Distributed systems.
- Data structures and algorithm implementation.

**Important characteristics of Java**

| Feature              | Explanation                                                            |
| -------------------- | ---------------------------------------------------------------------- |
| Simple               | Relatively easy syntax and automatic memory management                 |
| Object-oriented      | Supports classes, objects, inheritance, polymorphism and encapsulation |
| Platform-independent | Bytecode runs on any compatible JVM                                    |
| Secure               | Provides runtime checks and security mechanisms                        |
| Robust               | Strong type checking and exception handling                            |
| Multithreaded        | Supports concurrent execution                                          |
| Portable             | Consistent language behaviour across platforms                         |
| High-performance     | JIT compilation improves execution performance                         |

### **1.2 Why is Java platform-independent?**

Java follows the principle:

**Write Once, Run Anywhere (WORA).**

Unlike traditional compilation that directly produces platform-specific machine code, Java compilation produces bytecode.

**Execution process:**

1. Programmer writes Java source code (`.java`).
2. Java compiler (`javac`) compiles the source code.
3. Bytecode (`.class`) is generated.
4. JVM executes the bytecode.
5. JVM translates it into instructions suitable for the underlying operating system and hardware.

Example:

```java
javac HelloWorld.java
java HelloWorld
```

### **1.3 JDK, JRE and JVM**

These three terms are very important for technical interviews.

| Component | Full form                | Purpose                                        |
| --------- | ------------------------ | ---------------------------------------------- |
| JVM       | Java Virtual Machine     | Executes Java bytecode                         |
| JRE       | Java Runtime Environment | Provides JVM and runtime libraries             |
| JDK       | Java Development Kit     | Provides development tools, including compiler |

Remember:

- JVM = Execution engine.
- JRE = Runtime environment.
- JDK = Development environment.

Modern Java distributions may package these components differently, but these conceptual distinctions remain useful.

## **2. Structure of a Java Program**

Let's understand our first Java program.

```java
public class HelloWorld {

    public static void main(String[] args) {

        System.out.println("Hello, World!");

    }
}
```

**Output:**

```plaintext
Hello, World!
```

### **Explanation of each component**

| Component              | Meaning                          |
| ---------------------- | -------------------------------- |
| `public`               | Accessible from anywhere         |
| `class`                | Declares a class                 |
| `HelloWorld`           | Class name                       |
| `static`               | Method belongs to the class      |
| `void`                 | Method does not return a value   |
| `main()`               | Standard application entry point |
| `String[] args`        | Command-line arguments           |
| `System.out.println()` | Prints output with a new line    |

### **Understanding the main method**

```java
public static void main(String[] args)
```

- `public`: JVM can access the method.
- `static`: JVM can invoke it without creating an object.
- `void`: No return value.
- `main`: Recognized entry-point method.
- `String[] args`: Accepts command-line arguments.

### **Print statements in Java**

Java provides three commonly used output methods:

```java
System.out.print("Hello");
System.out.println("World");
System.out.printf("Age: %d", 24);
```

Output:

```plaintext
HelloWorld
Age: 24
```

The difference:

- `print()` – Prints without moving to a new line.
- `println()` – Prints and moves to a new line.
- `printf()` – Prints formatted output.

### **2.1 Comments in Java**

Comments are statements ignored by the compiler.

```java
// Single-line comment

/*
   Multi-line comment
*/

/**
 * Documentation comment
 */
```

Comments help developers explain code and maintain documentation.

## **3. Variables and Data Types**

### **3.1 What is a variable?**

A variable is a named memory location used to store data during program execution.

Example:

```java
int age = 24;
double salary = 35000.50;
char grade = 'A';
boolean isActive = true;
```

Here:

- `int`, `double`, `char`, `boolean` are data types.
- `age`, `salary`, `grade`, `isActive` are variable names.
- The values are stored in their respective variables.

### **3.2 Types of data types in Java**

Java data types are broadly classified into two categories.

**Java Data Types**

**Data Types**

**Primitive**

8 built-in types

- byte
- short
- int
- long
- float
- double
- char
- boolean

**Non-primitive**

Reference types

- String
- Arrays
- Classes
- Interfaces
- Enums

### **3.3 Primitive data types**

| Data type | Size                         | Example             |
| --------- | ---------------------------- | ------------------- |
| byte      | 8 bits                       | `byte x = 10;`      |
| short     | 16 bits                      | `short x = 1000;`   |
| int       | 32 bits                      | `int x = 100;`      |
| long      | 64 bits                      | `long x = 100000L;` |
| float     | 32 bits                      | `float x = 10.5f;`  |
| double    | 64 bits                      | `double x = 10.55;` |
| char      | 16 bits                      | `char x = 'A';`     |
| boolean   | JVM-dependent representation | `boolean x = true;` |

Note: Java specifies the widths of numeric primitive types, but does not specify a fixed storage size for boolean.

### **3.4 Variable declaration and initialization**

**Declaration:**

```java
int number;
```

**Initialization:**

```java
number = 100;
```

**Declaration and initialization together:**

```java
int number = 100;
```

### **3.5 Type casting**

Type casting means converting a value from one data type to another.

There are two major types.

**A. Widening casting (implicit)**

Converting a smaller compatible numeric type into a larger numeric type.

```java
int a = 100;
double b = a;

System.out.println(b);
```

Output:

```plaintext
100.0
```

**B. Narrowing casting (explicit)**

Converting a larger numeric type into a smaller numeric type.

```java
double a = 99.99;
int b = (int) a;

System.out.println(b);
```

Output:

```plaintext
99
```

Notice that the decimal portion is discarded.



Important

&#x20;Narrowing may result in data loss or overflow.



### **3.6 Constants in Java**

Use `final` when a variable should not be reassigned.

```java
final double PI = 3.14159;
```

Trying to assign another value to `PI` will produce a compilation error.

## **4. Operators in Java**

Operators are symbols used to perform operations on variables and values.

### **4.1 Arithmetic operators**

| Operator | Operation      | Example  |
| -------- | -------------- | -------- |
| `+`      | Addition       | `10 + 5` |
| `-`      | Subtraction    | `10 - 5` |
| `*`      | Multiplication | `10 * 5` |
| `/`      | Division       | `10 / 5` |
| `%`      | Modulus        | `10 % 3` |

Example:

```java
int a = 10;
int b = 3;

System.out.println(a + b);
System.out.println(a - b);
System.out.println(a * b);
System.out.println(a / b);
System.out.println(a % b);
```

Output:

```plaintext
13
7
30
3
1
```

**Important DSA concept:** Integer division discards the fractional portion.

```java
System.out.println(5 / 2);     // 2
System.out.println(5.0 / 2);   // 2.5
```

### **4.2 Relational operators**

These operators compare two values and return a boolean result.

| Operator | Meaning               |
| -------- | --------------------- |
| `==`     | Equal to              |
| `!=`     | Not equal to          |
| `>`      | Greater than          |
| `<`      | Less than             |
| `>=`     | Greater than or equal |
| `<=`     | Less than or equal    |

Example:

```java
int a = 10;
int b = 20;

System.out.println(a > b);
System.out.println(a < b);
System.out.println(a == b);
```

Output:

```plaintext
false
true
false
```

### **4.3 Logical operators**

\| Operator | Meaning |\
\|---|---|\
\| `&&` | Logical AND |\
\| `||` | Logical OR |\
\| `!` | Logical NOT |

Example:

```java
int age = 24;

System.out.println(age >= 18 && age <= 60);
```

Output:

```plaintext
true
```

**Short-circuit evaluation:**

- `&&` stops evaluating when the first condition is false.
- `||` stops evaluating when the first condition is true.

This is useful for preventing errors such as accessing an array when its index is invalid.

### **4.4 Assignment operators**

```java
int a = 10;

a += 5;  // a = a + 5
a -= 2;  // a = a - 2
a *= 2;  // a = a * 2
a /= 2;  // a = a / 2
a %= 3;  // a = a % 3
```

### **4.5 Increment and decrement operators**

```java
int a = 5;

System.out.println(++a); // 6
System.out.println(a++); // 6
System.out.println(a);   // 7
```

Difference:

- Pre-increment: Increments first, then uses the value.
- Post-increment: Uses the value first, then increments.

This distinction is particularly important when working with loops and array indices.

## **5. Conditional Statements**

Conditional statements allow a program to make decisions based on specified conditions.

### **5.1 if statement**

```java
int age = 20;

if (age >= 18) {
    System.out.println("Eligible to vote");
}
```

### **5.2 if-else statement**

```java
int number = 7;

if (number % 2 == 0) {
    System.out.println("Even");
} else {
    System.out.println("Odd");
}
```

### **5.3 if-else-if ladder**

Used when multiple conditions need to be checked.

```java
int marks = 75;

if (marks >= 90) {
    System.out.println("Grade A");
} else if (marks >= 75) {
    System.out.println("Grade B");
} else if (marks >= 60) {
    System.out.println("Grade C");
} else {
    System.out.println("Grade D");
}
```

Output:

```plaintext
Grade B
```

### **5.4 Nested if**

An if statement inside another if statement.

```java
int age = 22;
boolean hasLicense = true;

if (age >= 18) {
    if (hasLicense) {
        System.out.println("Can drive");
    }
}
```

### **5.5 Switch statement**

Useful when a variable is compared against multiple fixed values.

```java
int day = 3;

switch (day) {
    case 1:
        System.out.println("Monday");
        break;

    case 2:
        System.out.println("Tuesday");
        break;

    case 3:
        System.out.println("Wednesday");
        break;

    default:
        System.out.println("Invalid day");
}
```

Output:

```plaintext
Wednesday
```

The `break` statement prevents execution from falling through into subsequent cases.

Modern Java also supports switch expressions, which we'll explore when needed.

## **6. Loops in Java**

Loops are used to execute a block of code repeatedly.

Java provides three main loop structures:

1. for loop
2. while loop
3. do-while loop

### **6.1 for loop**

Used when the number of iterations is generally known.

```java
for (int i = 1; i <= 5; i++) {
    System.out.println(i);
}
```

Output:

```plaintext
1
2
3
4
5
```

Structure:

```java
for (initialization; condition; update) {
    // Statements
}
```

Execution order:

1. Initialization executes once.
2. Condition is checked.
3. If true, loop body executes.
4. Update executes.
5. Condition is checked again.

### **6.2 while loop**

Used when the number of iterations is not necessarily known in advance.

```java
int i = 1;

while (i <= 5) {
    System.out.println(i);
    i++;
}
```

### **6.3 do-while loop**

A do-while loop executes its body at least once because the condition is checked after execution.

```java
int i = 1;

do {
    System.out.println(i);
    i++;
} while (i <= 5);
```

### **Comparison of loops**

| Feature            | for              | while           | do-while               |
| ------------------ | ---------------- | --------------- | ---------------------- |
| Condition checked  | Before           | Before          | After                  |
| Minimum executions | 0                | 0               | 1                      |
| Best use           | Known iterations | Condition-based | At least one execution |

### **6.4 Nested loops**

A loop inside another loop is called a nested loop.

Example:

```java
for (int i = 1; i <= 3; i++) {

    for (int j = 1; j <= 3; j++) {

        System.out.print("* ");

    }

    System.out.println();
}
```

Output:

```plaintext
* * *
* * *
* * *
```

**DSA connection:** Nested loops are commonly used in array processing, matrix traversal and basic sorting algorithms.

### **6.5 Break and continue**

**break:** Terminates the loop immediately.

```java
for (int i = 1; i <= 10; i++) {

    if (i == 5) {
        break;
    }

    System.out.println(i);
}
```

**continue:** Skips the current iteration.

```java
for (int i = 1; i <= 5; i++) {

    if (i == 3) {
        continue;
    }

    System.out.println(i);
}
```

Output:

```plaintext
1
2
4
5
```

## **7. Methods in Java**

Methods are reusable blocks of code designed to perform a specific task.

Methods help us:

- Avoid code repetition.
- Improve readability.
- Divide large problems into smaller tasks.
- Make programs easier to test and maintain.

These benefits become especially important when implementing DSA algorithms.

### **7.1 Syntax of a method**

```java
accessModifier returnType methodName(parameters) {

    // Method body

    return value;
}
```

Example:

```java
public class Calculator {

    static int add(int a, int b) {

        return a + b;

    }

    public static void main(String[] args) {

        int result = add(10, 20);

        System.out.println(result);
    }
}
```

Output:

```plaintext
30
```

### **7.2 Types of methods based on arguments and return values**

There are four common combinations.

**Type 1: No arguments and no return value**

```java
static void greet() {
    System.out.println("Welcome to Java");
}
```

**Type 2: Arguments but no return value**

```java
static void greet(String name) {
    System.out.println("Hello " + name);
}
```

**Type 3: No arguments but returns a value**

```java
static int getNumber() {
    return 100;
}
```

**Type 4: Arguments and returns a value**

```java
static int square(int number) {
    return number * number;
}
```

### **7.3 Method overloading**

Method overloading means defining multiple methods with the same name but different parameter lists.

```java
public class Calculator {

    static int add(int a, int b) {
        return a + b;
    }

    static double add(double a, double b) {
        return a + b;
    }

    static int add(int a, int b, int c) {
        return a + b + c;
    }

    public static void main(String[] args) {

        System.out.println(add(10, 20));
        System.out.println(add(10.5, 20.5));
        System.out.println(add(10, 20, 30));
    }
}
```

Output:

```plaintext
30
31.0
60
```

**Important:** Changing only the return type does not create valid method overloading. The parameter list must differ.

### **7.4 Method parameter passing in Java**

This is a very important interview and teaching concept.

Java is always pass-by-value.

When we pass a primitive variable, a copy of its value is passed.

```java
public class Main {

    static void change(int x) {
        x = 100;
    }

    public static void main(String[] args) {

        int number = 10;

        change(number);

        System.out.println(number);
    }
}
```

Output:

```plaintext
10
```

Why?

Because the method receives a copy of the original value. Changing that copy does not change the original variable.

For objects, Java passes a copy of the reference value. Therefore, a method can modify the object's contents, but reassigning its local reference does not replace the caller's reference.

We'll revisit this concept in detail during OOP revision.

## **8. Taking User Input in Java**

For DSA problems, input handling is extremely important.

Java provides multiple ways to accept input. The most common beginner-friendly approach is the `Scanner` class.

### **8.1 Using Scanner**

```java
import java.util.Scanner;

public class Main {

    public static void main(String[] args) {

        Scanner sc = new Scanner(System.in);

        System.out.print("Enter your age: ");

        int age = sc.nextInt();

        System.out.println("Your age is: " + age);

        sc.close();
    }
}
```

Output:

```plaintext
Enter your age: 24
Your age is: 24
```

### **8.2 Common Scanner methods**

| Method          | Purpose                |
| --------------- | ---------------------- |
| `nextInt()`     | Reads an integer       |
| `nextLong()`    | Reads a long integer   |
| `nextDouble()`  | Reads a decimal number |
| `nextFloat()`   | Reads a float          |
| `next()`        | Reads one token        |
| `nextLine()`    | Reads an entire line   |
| `nextBoolean()` | Reads a boolean        |

### **8.3 Important Scanner issue**

Consider:

```java
Scanner sc = new Scanner(System.in);

int age = sc.nextInt();

String name = sc.nextLine();

System.out.println(name);
```

Sometimes the string appears empty.

**Why does this happen?**

`nextInt()` reads the integer but leaves the newline character in the input buffer. The next `nextLine()` consumes that remaining newline.

Solution:

```java
Scanner sc = new Scanner(System.in);

int age = sc.nextInt();

sc.nextLine(); // Consume leftover newline

String name = sc.nextLine();

System.out.println(name);
```

This is a common beginner mistake worth including in our teaching notes.

### **8.4 Taking multiple inputs**

```java
import java.util.Scanner;

public class Main {

    public static void main(String[] args) {

        Scanner sc = new Scanner(System.in);

        int a = sc.nextInt();
        int b = sc.nextInt();
        int c = sc.nextInt();

        int sum = a + b + c;

        System.out.println("Sum = " + sum);

        sc.close();
    }
}
```

Input:

```plaintext
10 20 30
```

Output:

```plaintext
Sum = 60
```

### **8.5 Taking array input**

This is particularly important for the next few days.

```java
import java.util.Scanner;

public class Main {

    public static void main(String[] args) {

        Scanner sc = new Scanner(System.in);

        System.out.print("Enter array size: ");

        int n = sc.nextInt();

        int[] arr = new int[n];

        System.out.println("Enter elements:");

        for (int i = 0; i < n; i++) {
            arr[i] = sc.nextInt();
        }

        System.out.println("Array elements:");

        for (int i = 0; i < n; i++) {
            System.out.print(arr[i] + " ");
        }

        sc.close();
    }
}
```

Input:

```plaintext
5
10 20 30 40 50
```

Output:

```plaintext
10 20 30 40 50
```

We'll study arrays in depth on Day 2.

## **9. Important Java concepts to remember for DSA**

Here are some additional concepts that will be useful throughout our journey.

### **9.1 Integer overflow**

An `int` has a maximum value of 2,147,483,647.

If a calculation exceeds this limit, overflow can occur.

```java
int a = 2000000000;
int b = 2000000000;

int sum = a + b;

System.out.println(sum);
```

The result will not be the mathematically correct sum because it exceeds the range of `int`.

Use `long` when a larger integer range is required.

```java
long sum = 2000000000L + 2000000000L;
```

### **9.2 String comparison**

Never confuse `==` and `.equals()` when comparing String contents.

```java
String a = new String("Java");
String b = new String("Java");

System.out.println(a == b);
System.out.println(a.equals(b));
```

Output:

```plaintext
false
true
```

- `==` compares reference identity for objects.
- `.equals()` compares content when implemented accordingly, as it is for String.

### **9.3 Local and instance variables**

```java
public class Student {

    int age = 24; // Instance variable

    void display() {

        int marks = 90; // Local variable

        System.out.println(age);
        System.out.println(marks);
    }
}
```

- Instance variables belong to objects and receive default values.
- Local variables belong to methods or blocks and must be initialized before use.

### **9.4 Static and instance members**

- Static members belong to the class.
- Instance members belong to individual objects.

```java
class Student {

    static String college = "ABC College";

    String name;
}
```

For our initial DSA implementations, we'll frequently use `static` methods to keep simple algorithm examples easy to execute.
