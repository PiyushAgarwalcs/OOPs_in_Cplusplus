# 📘 Complete C++ Object-Oriented Programming Notes
### *Combining All Notes — Extreme Depth Reference*

---

## Table of Contents
1. [What is OOP?](#1-what-is-oop)
2. [Structural Padding & Greedy Alignment](#2-structural-padding--greedy-alignment)
3. [Access Specifiers / Modifiers](#3-access-specifiers--modifiers)
4. [Getters & Setters](#4-getters--setters)
5. [Object Creation in C++](#5-object-creation-in-c)
6. [Constructors](#6-constructors)
7. [this Keyword](#7-this-keyword)
8. [Destructors](#8-destructors)
9. [static Keyword in OOP](#9-static-keyword-in-oop)
10. [Encapsulation](#10-encapsulation)
11. [Abstraction](#11-abstraction)
12. [Inheritance](#12-inheritance)
13. [Polymorphism](#13-polymorphism)
14. [Virtual Functions & Abstract Classes](#14-virtual-functions--abstract-classes)
15. [Types of Inheritance](#15-types-of-inheritance)
16. [Inheritance Ambiguity & Scope Resolution](#16-inheritance-ambiguity--scope-resolution)
17. [Diamond Problem & Virtual Inheritance](#17-diamond-problem--virtual-inheritance)
18. [Pointers, Inheritance & Object Creation](#18-pointers-inheritance--object-creation)
19. [Liskov Substitution Principle (LSP)](#19-liskov-substitution-principle-lsp)
20. [Low Coupling](#20-low-coupling)
21. [Dangling Pointer](#21-dangling-pointer)
22. [Abstract Class vs Interface](#22-abstract-class-vs-interface)
23. [Early vs Late Binding](#23-early-vs-late-binding)
24. [const Keyword](#24-const-keyword)
25. [final Keyword](#25-final-keyword)
26. [enum Keyword](#26-enum-keyword)
27. [Aggregation, Composition & Generalization](#27-aggregation-composition--generalization)
28. [Struct vs Class](#28-struct-vs-class)
29. [Exception Handling](#29-exception-handling)
30. [Friend Function & Friend Class](#30-friend-function--friend-class)
31. [Singleton Design Pattern](#31-singleton-design-pattern)
32. [Templates in C++](#32-templates-in-c)
33. [File Handling in C++](#33-file-handling-in-c)
34. [Manipulators in C++](#34-manipulators-in-c)
35. [Namespaces](#35-namespaces)
36. [Preprocessor Directives](#36-preprocessor-directives)
37. [Inline Functions](#37-inline-functions)
38. [C++11 Features](#38-c11-features)
39. [Smart Pointers](#39-smart-pointers)
40. [Ellipsis (Variable Arguments)](#40-ellipsis-variable-arguments)

---

## 1. What is OOP?

**OOP (Object-Oriented Programming)** is a programming paradigm or methodology that revolves around the concept of **OBJECTS**. It organizes software design around data (objects) rather than functions and logic.

> **Simula** is considered the first object-oriented programming language. Smalltalk popularized the concept.

### OOP vs POP (Procedural-Oriented Programming)
| Feature | OOP | POP |
|---|---|---|
| Focus | Objects | Functions/Procedures |
| Approach | Bottom-up | Top-down |
| Data | Secure (encapsulated) | Shared globally |
| Reusability | High (via inheritance) | Low |
| Real-world modeling | Yes | No |
| Examples | C++, Java, Python | C, Pascal, Fortran |

### Benefits of OOP
1. **Modularity** — Break large problems into manageable objects
2. **Reusability** — Reuse code via inheritance and composition
3. **Extensibility** — Add new features by creating/extending objects
4. **Maintainability** — Self-contained objects are easier to debug/update
5. **Scalability** — Software can grow by adding new objects

### Programming Paradigms Overview
```
Programming Paradigms
├── Imperative (HOW to execute)
│   ├── Procedural (C, Pascal) — top-down, step-by-step
│   ├── Object-Oriented (C++, Java) — objects/classes
│   └── Parallel Programming — simultaneous subtasks
└── Declarative (WHAT to execute)
    ├── Logical (Prolog) — facts and rules
    ├── Functional (Haskell) — composing functions
    └── Database — fields, records, files
```

---

### Class
- A **blueprint/template** for creating objects
- Contains **member data** (fields) and **member functions** (methods)
- Acts as a user-defined data type
- Does NOT occupy memory by itself

```cpp
class Student {
public:
    int id;
    string name;
    void insert(int i, string n) {
        id = i;
        name = n;
    }
    void display() {
        cout << id << " " << name << endl;
    }
};
```

### Object
- An **instance** of a class
- Has **state** (data) and **behaviour** (functionality)
- Created at **runtime** — occupies memory
- All members of a class can be accessed through an object

```cpp
// Static (Stack) allocation
Student s1;
s1.id = 101;
s1.name = "Alice";
s1.display();

// Dynamic (Heap) allocation
Student *s2 = new Student;
s2->id = 102;
s2->name = "Bob";
s2->display();
(*s2).display(); // same as above
```

> **Note:** Size of an **empty class in C++ = 1 byte** (to ensure each object has a unique address).

---

## 2. Structural Padding & Greedy Alignment

### The Problem
```cpp
class CodeHelp {
    int subs;  // 4 bytes
    bool a;    // 1 byte
};
// Expected: 5 bytes
// Actual:   8 bytes  ← WHY?
cout << sizeof(CodeHelp); // Output: 8
```

### Why? — Memory Alignment Rules
The CPU reads memory in chunks (4 or 8 bytes). For efficiency, data must be placed at addresses that are multiples of their size.

- `int` (4 bytes) → must start at address divisible by 4
- `bool` (1 byte) → 1 byte used, but 3 **padding bytes** added after it

So: **4 (int) + 1 (bool) + 3 (padding) = 8 bytes**

### Greedy Alignment
The computer is "greedy" — it makes the total class size a **multiple of the largest member's size** (here, `int` = 4 bytes), even if it wastes space. This ensures fast access.

```
Memory Layout:
[ int subs  ] [ int subs  ] [ int subs  ] [ int subs  ] = 4 bytes
[  bool a   ] [  padding  ] [  padding  ] [  padding  ] = 4 bytes
                                           Total = 8 bytes
```

### Padding Rules Summary
- `char` (1 byte) — any address
- `short` (2 bytes) — address divisible by 2
- `int` (4 bytes) — address divisible by 4
- `double` (8 bytes) — address divisible by 8

```cpp
// Order matters!
class A { char c; int i; };   // sizeof = 8 (1 + 3 padding + 4)
class B { int i; char c; };   // sizeof = 8 (4 + 1 + 3 padding)
class C { int i; char c1; char c2; }; // sizeof = 8 (4 + 1 + 1 + 2 padding)
```

---

## 3. Access Specifiers / Modifiers

Control **who can access** the data in a class.

### In C++
| Specifier | Accessible From | Notes |
|---|---|---|
| `public` | Anywhere (inside, outside, derived) | Open access |
| `private` | Only within the class | **Default in C++** if not specified |
| `protected` | Within class + derived classes | Used in inheritance |

### In Java (4 Specifiers)
| Specifier | Accessible From |
|---|---|
| `public` | Everywhere |
| `private` | Only within class |
| `protected` | Class + package + derived |
| `default` (package-private) | Only within package |

```cpp
class Student {
private:
    int id;          // hidden from outside
protected:
    int grade;       // accessible in derived classes
public:
    string name;     // open to all

    void insert(int i, string n) {
        id = i;      // private accessible inside class
        name = n;
    }
};
```

> **Interview Tip:** In C++, if no access modifier is specified, it defaults to `private`. In `struct`, default is `public`.
>
> **MCQ Trick:** Derived class **CANNOT** access `private` members of base class — only `protected` and `public` are inherited accessibly.

### Interview One-Liner
> *"Private members are hidden from everyone including derived classes, while protected members are accessible in derived classes — useful in inheritance."*

---

## 4. Getters & Setters

Since data is `private`, we use **getter** (to read) and **setter** (to write) methods.

```cpp
class CodeHelp {
private:
    int subs;
    int views;
public:
    // Getter
    int getSubs() { return subs; }
    int getViews() { return views; }

    // Setter
    void setSubs(int value) {
        if(value >= 0) subs = value; // validation possible!
    }
    void setViews(int value) { views = value; }
};

int main() {
    CodeHelp ch;
    ch.setSubs(100);
    cout << "Subs = " << ch.getSubs() << endl;
    return 0;
}
```

### Why Use Getters & Setters?
1. **Control Access** — Protect data from direct modification
2. **Validation** — Check if new value is valid in the setter
3. **Encapsulation** — Core concept of OOP; hides internal details
4. **Flexibility** — Can add logging, caching, notification on access

> **Annotations** (Java/Python): `@property` in Python, `@GetMapping`, `@Override` in Java are similar concepts. C++ uses getter/setter methods directly.

---

## 5. Object Creation in C++

### Static Allocation (Stack)
```cpp
Hero a;         // object on stack
a.level = 5;
```
- Stored in **Stack** memory
- Access members using `.` dot operator
- Memory cleanup is **automatic** (when goes out of scope)
- Values are **garbage** (random) if not initialized
- **Faster** — no heap overhead

### Dynamic Allocation (Heap)
```cpp
Hero* b = new Hero();   // object on heap
b->level = 5;
delete b;               // must manually free!
```
- Stored in **Heap** memory
- Access members using `->` arrow operator
- **Must manage memory** — use `delete` when done
- Values initialized to **0** (default) with `new`
- `new` returns the **address** (pointer)

### Both Access Styles
```cpp
Hero* ptr = new Hero();
ptr->level = 10;      // arrow operator
(*ptr).level = 10;    // dereference then dot — same thing
```

> **Java difference:** Java has a **Garbage Collector** — automatically frees heap memory. C++ does not — you, the programmer, must manage memory.

---

## 6. Constructors

A **constructor** is a special member function that:
- Is **automatically invoked** when an object is created
- **Initializes data members** of the class
- Has the **same name as the class**
- Has **no return type** (not even `void`)
- Implicitly returns the newly created object (handled by compiler)

> **Analogy:** Creating an object without a constructor is like buying a car with no color — you should specify values at the time of "ordering" (creation).

### Types of Constructors

#### 1. Default Constructor (No Parameters)
Automatically provided by compiler if you define no constructor.
```cpp
class Student {
public:
    int id;
    string name;
    Student() {                     // default constructor
        id = 0;
        name = "Unknown";
        cout << "Default Constructor called" << endl;
    }
};
Student s1;  // calls default constructor
```

#### 2. Parameterized Constructor
Takes arguments to initialize object with specific values.
```cpp
class Student {
public:
    int id;
    string name;
    Student(int i, string n) {      // parameterized constructor
        id = i;
        name = n;
    }
};
Student s1(101, "Alice");
Student *s2 = new Student(102, "Bob");
```

#### 3. Copy Constructor
Creates a new object as a copy of an existing object.
```cpp
class Student {
public:
    int id;
    string name;
    Student(Student &obj) {         // copy constructor
        id = obj.id;
        name = obj.name;
        cout << "Copy Constructor called" << endl;
    }
};
Student s1(101, "Alice");
Student s2(s1);          // copy constructor
Student s3 = s1;         // also calls copy constructor
```

**When is copy constructor invoked?**
1. Object initialized with another object of same class
2. Object passed **by value** as an argument
3. Function **returns** object of same class by value

**Can we make copy constructor private? YES** — prevents copying of objects.

**Why passed by Reference?**
```cpp
// Wrong: Student(Student obj) — would call copy constructor to copy obj → INFINITE RECURSION!
// Correct:
Student(Student &obj)       // by reference — no new copy created
Student(const Student &obj) // const reference — prevents modification
```

### Things provided by default (if not defined):
1. Default Constructor
2. Copy Constructor
3. Destructor

### Initialization List (Preferred Way)
Directly initializes members — **faster** than assignment inside body.
```cpp
// Standard way (assignment after entering constructor body):
Student(string n, int a) { name = n; age = a; }

// Initialization list (direct initialization — faster):
Student(string n, int a) : name(n), age(a) {}
```

### Constructor Delegation (C++11)
One constructor calling another:
```cpp
class Student {
public:
    int id; string name;
    Student() : Student(0, "Unknown") {}           // delegates to parameterized
    Student(int i, string n) : id(i), name(n) {}
};
```

### Default Arguments in Constructor
```cpp
class Student {
public:
    string name;
    int age;
    Student(string n = "Unknown", int a = 18) {    // default args
        name = n; age = a;
    }
};
Student s1;                // uses defaults → "Unknown", 18
Student s2("Alice", 21);   // uses given values
```

### Shallow Copy vs Deep Copy

| | Shallow Copy | Deep Copy |
|---|---|---|
| What is copied | Address of pointer | Actual data at the pointer |
| Both objects | Share same memory | Have independent memory |
| Risk | Dangling pointer if one deletes | Safe — fully independent |
| Provided by | Default copy constructor | Must define manually |

```cpp
class MyClass {
public:
    int* ptr;

    // Deep Copy Constructor
    MyClass(const MyClass &obj) {
        ptr = new int(*obj.ptr);  // allocate new memory and copy value
    }
    ~MyClass() { delete ptr; }
};
```

### Full Constructor Example
```cpp
class CodeHelp {
public:
    int subs, views;

    CodeHelp() : subs(0), views(0) {
        cout << "Default Constructor Called" << endl;
    }
    CodeHelp(int s, int v) : subs(s), views(v) {
        cout << "Parameterized Constructor Called" << endl;
    }
    CodeHelp(CodeHelp &obj) : subs(obj.subs), views(obj.views) {
        cout << "Copy Constructor Called" << endl;
    }
    void display() {
        cout << "Subs: " << subs << ", Views: " << views << endl;
    }
};
int main() {
    CodeHelp obj1;               // Default
    CodeHelp obj2(100, 2500);    // Parameterized
    CodeHelp obj3 = obj2;        // Copy
    obj1.display(); obj2.display(); obj3.display();
    return 0;
}
```
Output:
```
Default Constructor Called        → Subs: 0, Views: 0
Parameterized Constructor Called  → Subs: 100, Views: 2500
Copy Constructor Called           → Subs: 100, Views: 2500
```

---

## 7. this Keyword

`this` is a **pointer** that points to the **current object** of the class.
- Implicitly available in all **non-static** member functions
- Not available in `static` member functions (no object context)

### Uses of `this`
#### 1. Resolve naming ambiguity
```cpp
class CodeHelp {
public:
    int subs;
    CodeHelp(int subs) {
        // subs = subs;         // WRONG: both refer to parameter!
        this->subs = subs;     // CORRECT: this->subs = class member
    }
};
```

#### 2. Return current object (method chaining)
```cpp
class Builder {
    int val;
public:
    Builder& setValue(int v) { val = v; return *this; }
    Builder& increment()     { val++;   return *this; }
    void print() { cout << val; }
};
int main() {
    Builder b;
    b.setValue(5).increment().increment().print(); // prints 7
}
```

#### 3. Pass current object as argument
```cpp
class A {
public:
    void show(A* obj) { cout << "Got object"; }
    void call() { show(this); }  // passing current object
};
```

---

## 8. Destructors

A **destructor** is a special member function that:
- Is **automatically called** when an object goes out of scope or is deleted
- Cleans up resources (memory, file handles, network connections)
- Has the **same name as the class**, prefixed with `~`
- Has **no return type** and **no parameters**
- **Cannot be overloaded** — only ONE destructor per class
- **Can be virtual**

```cpp
class MyClass {
public:
    int* data;
    MyClass(int size) {
        data = new int[size];
        cout << "Constructor: memory allocated" << endl;
    }
    ~MyClass() {
        delete[] data;
        cout << "Destructor: memory freed" << endl;
    }
};
```

### Static vs Dynamic Allocation

**Static (Stack):** Destructor called automatically when object goes out of scope.
```cpp
{
    MyClass obj(10);
    // ... use obj
} // Destructor called here automatically!
```

**Dynamic (Heap):** Must manually call `delete` to trigger destructor.
```cpp
MyClass* obj = new MyClass(10);
// ... use obj
delete obj;   // Destructor called here!
// If you forget delete → MEMORY LEAK!
```

### Delete Arrays
```cpp
int* arr = new int[5];
delete[] arr;   // use delete[] for arrays, not just delete!
```

### Destructor Rules
- Cannot accept arguments
- Cannot return value (not even void)
- Cannot be `const`, `volatile`, or `static` in declaration
- Can be declared `virtual`
- Not mandatory — compiler provides default if not defined

### When is Destructor Called?
1. Local (automatic) object goes out of scope
2. `delete` called on heap-allocated object
3. Temporary object's lifetime ends
4. Program ends (global/static objects destroyed)
5. Explicitly called using fully qualified name (rare)

### Destructor in Inheritance
Constructor: Base → Derived (top-down)
Destructor: Derived → Base (bottom-up)

```cpp
class Base {
public:
    Base()  { cout << "Base Constructor\n"; }
    ~Base() { cout << "Base Destructor\n"; }
};
class Derived : public Base {
public:
    Derived()  { cout << "Derived Constructor\n"; }
    ~Derived() { cout << "Derived Destructor\n"; }
};
int main() {
    Derived d;
}
// Output:
// Base Constructor
// Derived Constructor
// Derived Destructor   ← reversed on destruction
// Base Destructor
```

### Virtual Destructor (IMPORTANT!)
**Problem:** With base class pointer pointing to derived object, only base destructor is called if destructor is NOT virtual → Derived resources are LEAKED!

```cpp
class Base {
public:
    virtual ~Base() { cout << "Base Destructor\n"; }  // virtual!
};
class Derived : public Base {
public:
    int* data;
    Derived()  { data = new int[100]; }
    ~Derived() { delete[] data; cout << "Derived Destructor\n"; }
};
int main() {
    Base* ptr = new Derived();
    delete ptr;
    // Without virtual: only Base destructor called → data LEAKED
    // With virtual: Derived destructor called first, then Base → SAFE
}
```

> **Rule:** If a class is meant to be used as a base class (with virtual functions), always make the destructor `virtual`.

### Pure Virtual Destructor
```cpp
class Abstract {
public:
    virtual ~Abstract() = 0;  // pure virtual destructor → class is abstract
};
Abstract::~Abstract() {}      // must still provide definition outside!
```

---

## 9. static Keyword in OOP

### Static Data Member
- A **class-level** variable — belongs to the class, NOT to any individual object
- Only **ONE copy** exists regardless of how many objects are created
- All objects **share** it
- Initialized **before `main()` starts**
- Must be **defined outside the class** with scope resolution operator
- Visible only within class, but lifetime = entire program

```cpp
class Student {
public:
    static int count;     // declaration inside class
    Student() { count++; }
    ~Student() { count--; }
};
int Student::count = 0;   // definition + initialization OUTSIDE class

int main() {
    Student s1, s2, s3;
    cout << Student::count; // 3 — accessed via class name
    cout << s1.count;       // 3 — also valid via object (not recommended)
    return 0;
}
// After main: destructors called → count = 0
```

### Static Member Function
- Can be **called without creating any object**
- Can **only access static data members** and other static functions
- Has **no `this` pointer** (not associated with any object)
- Useful for utility functions and factory patterns

```cpp
class MathUtils {
public:
    static int add(int a, int b) { return a + b; }
    static double PI;
};
double MathUtils::PI = 3.14159;

int main() {
    cout << MathUtils::add(3, 4);  // 7 — no object needed
    cout << MathUtils::PI;         // 3.14159
}
```

### Key Points
- Static data members: class-level, shared, one copy, fast
- Static member functions: class-level functions, no `this`, only static access
- `static` local variable in a function: persists between calls (not same as class static)

---

## 10. Encapsulation

**Encapsulation** is the bundling of data (member variables) and the methods that operate on that data within a single unit (class), and restricting direct access to some of the object's components.

> "Wrapping data and functions into a single unit (class)."

It is used to **hide the values or state** of an object inside a class, preventing unauthorized direct access.

### Leads to: Data Hiding
By making variables `private` and providing `public` getters/setters, we hide data from the outside world.

```cpp
class BankAccount {
private:
    double balance;     // hidden — cannot be accessed directly outside
    string accountNo;
public:
    void deposit(double amount) {
        if(amount > 0) balance += amount;
    }
    void withdraw(double amount) {
        if(amount <= balance) balance -= amount;
        else cout << "Insufficient funds!";
    }
    double getBalance() { return balance; }  // controlled access
};
int main() {
    BankAccount acc;
    acc.deposit(1000);
    acc.withdraw(200);
    cout << acc.getBalance(); // 800
    // acc.balance = -9999; // ERROR — private!
}
```

### Benefits of Encapsulation
1. Data protection — prevents misuse
2. Controlled access — validation in setters
3. Flexibility — can change implementation without affecting users
4. Modularity — class is self-contained

---

## 11. Abstraction

**Abstraction** involves hiding complex implementation details and showing only the **essential features** to the user. "What it does" — not "how it does it."

> You drive a car without knowing how the engine works internally.

### Abstraction vs Data Hiding

| Abstraction | Data Hiding |
|---|---|
| Hides implementation complexity | Hides data from outside access |
| Achieved via abstract classes / interfaces | Achieved via `private` / `protected` |
| Hides HOW something works | Protects WHAT the data is |
| User sees only required functionality | Data secured from external access |
| Example: `sort()` — don't know algorithm | Example: `balance` is private in BankAccount |

```cpp
// Abstraction: user calls start() without knowing how engine fires
class Car {
public:
    void start() { cout << "Car started!"; }
    void stop()  { cout << "Car stopped!"; }
private:
    void fuelInjection() { /* complex internal logic */ }
    void sparkIgnition() { /* more complex stuff */ }
};
```

### Abstraction via Abstract Classes
```cpp
class Shape {  // abstract class
public:
    virtual double area() = 0;      // pure virtual — forces derived to implement
    virtual double perimeter() = 0;
    void describe() { cout << "I am a shape"; }  // concrete method
};
class Circle : public Shape {
    double r;
public:
    Circle(double r) : r(r) {}
    double area()      override { return 3.14159 * r * r; }
    double perimeter() override { return 2 * 3.14159 * r; }
};
class Rectangle : public Shape {
    double l, w;
public:
    Rectangle(double l, double w) : l(l), w(w) {}
    double area()      override { return l * w; }
    double perimeter() override { return 2 * (l + w); }
};
```

---

## 12. Inheritance

**Inheritance** is a process where a new (derived) class acquires properties and characteristics of an existing (base) class. It models an **"Is-A"** relationship.

> "A Dog IS-A Animal." A derived class IS-A base class.

### Basic Terminology
| Term | Also Known As |
|---|---|
| Base Class | Parent Class, Super Class |
| Derived Class | Child Class, Sub Class |

### Why Use Inheritance?
1. **Reusability** — don't repeat common code
2. **Polymorphism** — same interface, different behaviors
3. **Extensibility** — extend existing class without modifying it

```cpp
// Without inheritance: fuelAmount(), applyBrakes() repeated in Bus, Car, Truck
// With inheritance:
class Vehicle {
public:
    void fuelAmount()  { cout << "Fuel full"; }
    void applyBrakes() { cout << "Brakes applied"; }
};
class Car : public Vehicle {
public:
    void openSunroof() { cout << "Sunroof opened"; }
};
class Truck : public Vehicle {
public:
    void loadCargo() { cout << "Cargo loaded"; }
};
int main() {
    Car c;
    c.fuelAmount();   // inherited
    c.applyBrakes();  // inherited
    c.openSunroof();  // own
}
```

### Available vs Accessible
- **Available**: Everything from base class is present in derived class (including private)
- **Accessible**: Private members are present but NOT directly accessible
- **Analogy:** "Father's bank balance is available to the Son but not directly accessible — Son must ask Father."

### Mode of Inheritance (Access Control)

| Base Member | `public` Inheritance | `protected` Inheritance | `private` Inheritance |
|---|---|---|---|
| `public` | `public` in derived | `protected` in derived | `private` in derived |
| `protected` | `protected` in derived | `protected` in derived | `private` in derived |
| `private` | Not accessible | Not accessible | Not accessible |

```cpp
class Base { public: int x; protected: int y; private: int z; };
class D1 : public Base     { /* x=public, y=protected, z=n/a */ };
class D2 : protected Base  { /* x=protected, y=protected, z=n/a */ };
class D3 : private Base    { /* x=private, y=private, z=n/a */ };
```

### Constructors in Inheritance
- Base class constructor runs **FIRST**, then derived class constructor
- By default, **non-parameterized** base constructor is called
- To call parameterized base constructor, use **initialization list**:

```cpp
class Animal {
    string species;
public:
    Animal(string s) : species(s) { cout << "Animal created: " << species; }
};
class Dog : public Animal {
    string name;
public:
    Dog(string n, string s) : Animal(s), name(n) {  // calls Animal(s) first
        cout << " Dog created: " << name;
    }
};
int main() {
    Dog d("Buddy", "Canis lupus");
    // Output: Animal created: Canis lupus  Dog created: Buddy
}
```

---

## 13. Polymorphism

**Polymorphism** = "many forms" — the ability of a single interface to represent different underlying forms (data types or classes).

> "A person is a father, a husband, and an employee — same person, different roles."

### Two Types

#### Compile-time Polymorphism (Static / Early Binding)
Resolved at **compile time**. Achieved via:
1. **Function Overloading**
2. **Operator Overloading**

#### Runtime Polymorphism (Dynamic / Late Binding)
Resolved at **runtime**. Achieved via:
1. **Function Overriding** (with virtual functions)

---

### Function Overloading
Same function name, **different parameters** (type/number).
```cpp
class Math {
public:
    int add(int a, int b)           { return a + b; }
    double add(double a, double b)  { return a + b; }
    int add(int a, int b, int c)    { return a + b + c; }
};
int main() {
    Math m;
    cout << m.add(2, 3);          // 5
    cout << m.add(2.5, 3.5);      // 6.0
    cout << m.add(1, 2, 3);       // 6
}
```

---

### Operator Overloading
Give custom meaning to operators for user-defined classes.
```cpp
class Hero {
public:
    int age, weight, height;
    Hero operator+(Hero b) {
        Hero ans;
        ans.age    = this->age    + b.age;
        ans.weight = this->weight + b.weight;
        ans.height = this->height + b.height;
        return ans;
    }
};
int main() {
    Hero h1, h2;
    h1.age = 20; h1.weight = 70; h1.height = 175;
    h2.age = 22; h2.weight = 80; h2.height = 180;
    Hero h3 = h1 + h2;  // calls operator+
}
```

### Overloading `<<` and `>>`
Must be **outside the class** as a **friend function** (because left operand is `ostream`, not your class).
```cpp
class Hero {
public:
    int age, weight, height;
    friend ostream& operator<<(ostream &out, Hero &h);
};
ostream& operator<<(ostream &out, Hero &h) {
    out << h.age << " " << h.weight << " " << h.height;
    return out;
}
int main() {
    Hero h; h.age=20; h.weight=70; h.height=175;
    cout << h;  // prints: 20 70 175
}
```

---

### Function Overriding (Runtime Polymorphism)
Redefining a base class function in derived class with **same signature**.

```cpp
class Animal {
public:
    virtual void sound() {      // virtual = runtime polymorphism
        cout << "Generic animal sound";
    }
};
class Dog : public Animal {
public:
    void sound() override {     // override base class
        cout << "Woof!";
    }
};
class Cat : public Animal {
public:
    void sound() override {
        cout << "Meow!";
    }
};
int main() {
    Animal* a1 = new Dog();
    Animal* a2 = new Cat();
    a1->sound();   // "Woof!"  — calls Dog's version
    a2->sound();   // "Meow!" — calls Cat's version
    // Without virtual→ both would call Animal::sound()!
}
```

### Key Rules for Function Overriding
1. Must be in **derived** class
2. **Same signature and prototype** as base function
3. Base function must be `virtual` for runtime polymorphism
4. Use `override` keyword (C++11) to make intent explicit



---

## 14. Virtual Functions & Abstract Classes

**Virtual function**: declared with `virtual`, resolved at runtime via vtable/vptr.

```cpp
class Base { public: virtual void show() { cout << "Base"; } };
class Derived : public Base { public: void show() override { cout << "Derived"; } };
Base* ptr = new Derived();
ptr->show();  // "Derived" with virtual; "Base" without
```

**vtable/vptr**: Each class with virtuals gets a vtable. Each object gets a hidden vptr pointing to its class vtable. Runtime uses vptr to dispatch correct function.

**Limitations**: Slower, more memory, no polymorphism in constructor/destructor, needs inheritance, hard to debug.

**Rules**: Cannot be static; CAN be friend; same signature in base and derived; CAN have virtual destructor; CANNOT have virtual constructor.

### Pure Virtual Function
`virtual void display() = 0;` - No body. Forces derived to implement. Makes class Abstract.

### Abstract Class
Has at least one pure virtual function. Cannot be instantiated. Pointer/reference IS allowed.

```cpp
class Shape { public: virtual double area() = 0; virtual double perimeter() = 0; };
class Circle : public Shape {
    double r;
public: Circle(double r) : r(r) {}
    double area()      override { return 3.14159 * r * r; }
    double perimeter() override { return 2 * 3.14159 * r; }
};
Shape* ptr = new Circle(5);  // OK
// Shape s;                  // ERROR: cannot instantiate
```

**Abstract class: 0 direct instances.** Derived class pointer Ok.

**3 Critical Scenarios:**
1. Pure virtual: `Hero* obj = new Player(); obj->dummy();` → "Player" ✅
2. No virtual: same → "Hero" (base always called — wrong!)
3. Virtual with body: same → "Player" ✅

**Interface**: All pure virtual, no data members, no method bodies — complete abstraction contract.

---

## 15. Types of Inheritance

```cpp
// 1. Single: A → B
class Animal {}; class Dog : public Animal {};

// 2. Multilevel: A → B → C (chain)
class GP {}; class Parent : public GP {}; class Child : public Parent {};

// 3. Multiple: A+B → C
class Mother {}; class Father {};
class Child : public Mother, public Father {};

// 4. Hierarchical: A → B,C,D
class Animal {}; class Dog:public Animal{}; class Cat:public Animal{};

// 5. Hybrid: combination (often causes Diamond)
class A{}; class B:public A{}; class C:public A{};
class D:public B, public C{};
```

---

## 16. Inheritance Ambiguity & Scope Resolution `::`

```cpp
class A { public: void show() {} };
class B { public: void show() {} };
class C : public A, public B {};
C obj;
// obj.show();    // ERROR: ambiguous
obj.A::show();   // OK
obj.B::show();   // OK
```

**5 uses of `::`**: (1) Resolve ambiguity, (2) Define function outside class, (3) Access global var, (4) Access static members, (5) Access nested class.

---

## 17. Diamond Problem & Virtual Inheritance

```
    A
   / \
  B   C       D inherits A TWICE → ambiguity!
   \ /
    D
```

```cpp
// Solution: virtual inheritance → single shared A
class B : virtual public A {};
class C : virtual public A {};
class D : public B, public C {};
// Now D has only ONE copy of A
```

---

## 18. Pointers, Inheritance & Object Creation (MCQ Critical)

| Expression | Valid? |
|---|---|
| `A* p = new B()` | ✅ Upcasting — always safe |
| `A* p = new C()` | ✅ C IS-A B IS-A A |
| `B* p = new A()` | ❌ Downcasting — not allowed |
| `C* p = new A()` | ❌ Not allowed |

---

## 19. Liskov Substitution Principle (LSP)

> Derived class must be usable anywhere base class is expected, without breaking correctness.

Violation example: `Ostrich extends Bird` → `ostrich.fly()` throws exception — LSP violated!

---

## 20. Low Coupling

Classes are independent. Changing one doesn't force changes in another. Design goal for maintainability.

---

## 21. Dangling Pointer

Points to freed memory.
```cpp
int* p = new int(10); delete p;
cout << *p;  // UNDEFINED!
p = nullptr; // Fix: always null after delete
```

---

## 23. Early vs Late Binding

| | Early (Static) | Late (Dynamic) |
|---|---|---|
| When | Compile time | Runtime |
| Used for | Normal functions, overloading | Virtual functions |
| Speed | Faster | Slower (vtable) |

---

## 24. const Keyword

```cpp
const int a = 5;               // constant variable
const int* p  = &x;           // data const, pointer movable
int* const p  = &x;           // pointer const, data changeable
const int* const p = &x;      // both const
int getScore() const {}        // const function: can't modify data
```

---

## 25. final Keyword

```cpp
virtual void show() final {}  // prevent override
class Base final {};           // prevent inheritance
```

---

## 26. enum

```cpp
enum Color { RED, GREEN, BLUE };  // 0,1,2
enum Week  { Mon=1, Tue, Wed };   // 1,2,3
enum class Direction { N, S, E, W };  // scoped (C++11)
```

---

## 27. Aggregation, Composition & Generalization

| | Aggregation | Composition | Generalization |
|---|---|---|---|
| Type | Has-A (weak) | Has-A (strong/ownership) | Is-A |
| Child independent? | Yes | No (dies with parent) | N/A |
| Example | Teacher in School | Engine in Car | Dog is Animal |

---

## 28. Struct vs Class

| | Struct | Class |
|---|---|---|
| Default access | `public` | `private` |
| Default inheritance | `public` | `private` |
| Best for | POD data holders | OOP with encapsulation |

---

## 29. Exception Handling

```cpp
try {
    if(x == 0) throw runtime_error("Division by zero");
    int r = 10 / x;
}
catch(runtime_error& e) { cout << e.what(); }
catch(...)               { cout << "Unknown!"; }  // catch-all MUST be last!
```

**Rules**: Child exceptions before parent. `catch(...)` last. Throw from constructor for failed init. `return`=result; `throw`=error.

**Error vs Exception**: Error=severe/unrecoverable; Exception=runtime recoverable.

---

## 30. Friend Function & Friend Class

```cpp
class A {
    int x = 5;
    friend void show(A a);    // friend function declaration
    friend class B;            // friend class
};
void show(A a) { cout << a.x; }  // access private members
class B { public: void access(A a) { cout << a.x; } };
```

**Critical Rules**: NOT mutual, NOT inherited, NOT transitive. Must be explicitly declared.

---

## 31. Singleton Design Pattern

One instance, global access.

```cpp
class Singleton {
    static Singleton* inst;
    Singleton() {}
    Singleton(const Singleton&) = delete;
public:
    static Singleton* get() { if(!inst) inst = new Singleton(); return inst; }
};
Singleton* Singleton::inst = nullptr;
// C++11 thread-safe: static Singleton& get() { static Singleton s; return s; }
```

**Use cases**: Logger, database connection, config manager, game settings.

---

## 32. Templates (Generic Programming)

```cpp
template<typename T>
T add(T a, T b) { return a + b; }
cout << add(3, 4);     // int: 7
cout << add(3.5, 1.5); // double: 5.0

template<typename T>
class Stack {
    T arr[100]; int top=-1;
public:
    void push(T v) { arr[++top]=v; }
    T pop()        { return arr[top--]; }
};
Stack<int> s; s.push(1); s.push(2); cout << s.pop(); // 2
```

---

## 33. File Handling

```cpp
#include <fstream>
// Write
ofstream out("f.txt"); out << "Hello"; out.close();
// Append
ofstream app("f.txt", ios::app); app << " World";
// Read
ifstream in("f.txt"); string line;
while(getline(in, line)) cout << line;
// Binary
ofstream bin("f.bin", ios::binary);
int x = 42; bin.write((char*)&x, sizeof(x));
```

| Mode | Meaning |
|---|---|
| `ios::out` | Write/truncate |
| `ios::app` | Append |
| `ios::binary` | Binary mode |

Text Files: human-readable/ASCII/slower/larger. Binary: machine/faster/smaller.

---

## 34. Manipulators

```cpp
#include <iomanip>
cout << hex << 255;                         // ff
cout << fixed << setprecision(2) << 3.14;   // 3.14
cout << setw(8) << setfill('0') << 42;      // 00000042
cout << scientific << 12345.0;              // 1.23e+04
```

---

## 35. Namespaces

```cpp
namespace A { void fun() { cout<<"A"; } }
namespace B { void fun() { cout<<"B"; } }
A::fun();  using namespace A; fun(); B::fun();
// std:: contains cout, cin, string, vector, etc
```

---

## 36. Preprocessor Directives

```cpp
#define PI 3.14159
#define SQUARE(x) ((x)*(x))
#include <iostream>
#ifndef HEADER_H
#define HEADER_H
// ... header content
#endif
```

`#define` vs `const`: define is preprocessor/no type safety; const is typed/debuggable.

---

## 37. Inline Functions

```cpp
inline int add(int a, int b) { return a + b; }
// Call replaced by body. REQUEST only — compiler may ignore.
// Ignored for: loops, static vars, recursion, switch/goto
```

---

## 38. C++11 Features

```cpp
// auto: type deduction
auto x = 42; for(auto n : vec) cout << n;

// Lambda: anonymous functions
auto f = [](int a, int b) { return a+b; };
int x=10;
auto g = [x]() { cout << x; };    // capture by value
auto h = [&x]() { x++; };         // capture by reference
auto all = [=]() {};               // all by value
auto allr = [&]() {};              // all by reference

// nullptr (type-safe null)
int* p = nullptr;

// range-for
for(auto& elem : container) elem *= 2;
```

---

## 39. Smart Pointers

```cpp
#include <memory>
// unique_ptr: single owner
auto p = make_unique<int>(42);
auto p2 = move(p);   // transfer ownership; p is now null

// shared_ptr: multiple owners + ref count
auto sp1 = make_shared<int>(42);
auto sp2 = sp1;   // ref count = 2
cout << sp1.use_count();  // 2

// weak_ptr: non-owning, breaks circular refs
weak_ptr<int> wp = sp1;
if(auto tmp = wp.lock()) cout << *tmp;  // 42
```

| | unique_ptr | shared_ptr | weak_ptr |
|---|---|---|---|
| Owners | 1 | Many | 0 |
| Ref count | No | Yes | No |
| Copyable | No (move only) | Yes | Yes |
| Use case | One owner | Multiple owners | Break cycles |

---

## 40. Variable Arguments (Ellipsis)

```cpp
#include <cstdarg>
int sum(int count, ...) {
    va_list args; va_start(args, count);
    int total = 0;
    for(int i=0; i<count; i++) total += va_arg(args, int);
    va_end(args);
    return total;
}
cout << sum(3, 10, 20, 30);  // 60
```

Functions: `va_list` (list type), `va_start` (init), `va_arg` (get next), `va_end` (cleanup).

---

## 41. Static Local Variable

```cpp
void counter() { static int n = 0; cout << ++n << " "; }
counter(); counter(); counter(); // 1 2 3
// n persists across calls, initialized only once
```

---

## 42. Inner Class

```cpp
class Outer {
    int x = 10;
public:
    class Inner {
    public:
        void show(Outer& o) { cout << o.x; }  // access outer private!
    };
};
Outer o; Outer::Inner i; i.show(o);  // 10
// Inner can access Outer's static members directly
```

---

## 43. Destructor in Inheritance (Virtual Destructor)

```cpp
class Base   { public: virtual ~Base()    { cout<<"Base dtor"; } };
class Derived: public Base { 
    int* data;
public:
    Derived() { data = new int[100]; }
    ~Derived() { delete[] data; cout<<"Derived dtor"; }
};
Base* ptr = new Derived();
delete ptr;
// Without virtual: ONLY Base dtor called → data LEAKED!
// With virtual:    Derived dtor first → Base dtor (CORRECT!)
```

**Pure Virtual Destructor** (unique rule — still needs body!):
```cpp
class Abstract { public: virtual ~Abstract() = 0; };
Abstract::~Abstract() {}  // must define even though pure virtual!
```

---

## 44. Complete Reference & Interview Summary

### OOP 4 Pillars
| Pillar | Definition | Mechanism |
|---|---|---|
| Encapsulation | Bundle data + methods; hide state | access specifiers, getters/setters |
| Abstraction | Hide complexity; show interface | abstract classes, pure virtual |
| Inheritance | IS-A; code reuse; base→derived | `class D : public B` |
| Polymorphism | One interface; many behaviors | overloading + overriding + virtual |

### MCQ Rules Cheatsheet
| Rule | Answer |
|---|---|
| Default access in class | `private` |
| Default access in struct | `public` |
| Empty class size | 1 byte |
| Copy constructor param | Must be reference (avoid infinite recursion) |
| Constructor order | Base → Derived |
| Destructor order | Derived → Base (reversed!) |
| Base ptr + derived obj: which destructor? | Only base WITHOUT virtual; both WITH virtual |
| `A* p = new B()` | ✅ Upcasting |
| `B* p = new A()` | ❌ Downcasting |
| Abstract class instances | 0 direct; pointer OK |
| Friend: mutual? | ❌ Not mutual |
| Friend: inherited? | ❌ Not inherited |
| Friend: transitive? | ❌ Not transitive |
| Static function has `this`? | ❌ No `this` pointer |
| Can static fn access non-static? | ❌ Only static members |
| Pure virtual destructor needs body? | ✅ Yes (unique exception!) |
| When is copy constructor called? | Init from same-type obj, pass by value, return by value |

### Types of Functions in a Class
| Type | Role |
|---|---|
| Constructor | Initialize object at creation |
| Accessor (Getter) | Return private member value |
| Mutator (Setter) | Set private member value |
| Facilitator | Perform action using member data |
| Enquiry/Inspector | Return bool about object state |
| Destructor | Clean up resources at destruction |

---
*End — Complete C++ OOP Notes | All 3 Notes Combined*


---

## 45. new vs malloc (MCQ Critical)

| Feature | `new` | `malloc` |
|---|---|---|
| Type | **Operator** | **Function** |
| Header | None (built-in) | `<cstdlib>` |
| Calls constructor? | **YES** | **NO** |
| Calls destructor? (counterpart) | `delete` YES | `free()` NO |
| Returns | Correct typed pointer | `void*` (must typecast) |
| On failure | Throws `std::bad_alloc` | Returns `NULL` |
| Available in | C++ only | C and C++ |

```cpp
// new: calls constructor automatically
MyClass* obj1 = new MyClass();       // constructor CALLED

// malloc: NO constructor call — raw memory only
MyClass* obj2 = (MyClass*) malloc(sizeof(MyClass));  // constructor NOT called

delete obj1;   // destructor called
free(obj2);    // destructor NOT called
```

**All 3 differences (MCQ: d) i, ii and iii)**
1. `new` is an **operator**; `malloc` is a **function**
2. `new` calls constructor; `malloc` does NOT
3. `new` returns correctly typed pointer; `malloc` returns `void*` and needs typecast

> "Both available in C?" — NO. `new` is C++ only. `malloc` is C and C++.

---

## 46. Ad-hoc Polymorphism

**Ad-hoc polymorphism** = function behaves differently based on argument types. Another name for **function overloading** and **operator overloading**.

| Type | Also Called | Mechanism |
|---|---|---|
| **Ad-hoc polymorphism** | Compile-time / Static | Function overloading, Operator overloading |
| **Subtype polymorphism** | Runtime / Dynamic | Virtual functions + Inheritance |
| **Parametric polymorphism** | Generic programming | Templates |

```cpp
// Ad-hoc polymorphism example:
void print(int x)    { cout << "Integer: " << x; }
void print(float x)  { cout << "Float: "   << x; }
void print(string x) { cout << "String: "  << x; }
```

> **MCQ Tip:** "Which explains the overloading of functions?" → **Ad-hoc polymorphism**

---

## 47. Dynamic Loading

**Dynamic loading** = the concept of adding new components (libraries/modules) to a **running program at runtime**.

- Also related to **dynamic binding** (late binding via virtual functions)
- Programs load `.dll` / `.so` shared libraries during execution without recompiling
- Contrast: static loading = everything resolved at compile/link time

> **MCQ Answer:** "Concept of adding new components to a program as it runs" = **Dynamic loading**

---

## 48. References vs Pointers (MCQ Critical)

| Feature | Pointer | Reference |
|---|---|---|
| Can be `null` | YES (`int* p = nullptr`) | **NO — cannot be null** |
| Can be reassigned | YES (can point elsewhere) | **NO — cannot be re-bound** |
| Dereferencing | Needs `*` operator | **Automatic — no extra operator needed** |
| Arithmetic | YES (`p++`, `p+5`) | NO |
| Memory | Has own address | Alias — same address as original |

```cpp
int x = 10, y = 20;

// Reference
int& r = x;     // r is alias for x
r = y;          // does NOT rebind r — assigns value of y TO x!
// int& r2;     // ERROR: reference MUST be initialized
// int& r3 = nullptr;  // ERROR: reference CANNOT be null

// Pointer
int* p = &x;
p = &y;         // OK: pointer can be reassigned
p = nullptr;    // OK: pointer can be null
```

> **MCQ Answer:** "Why references are different from pointers?" → **d) All of the mentioned**
> (cannot be null + cannot be reassigned + no extra dereference operator)

---

## 49. Anonymous (Unnamed) Class

A class with **no name** will have **neither a constructor nor a destructor** — because both must share the class name.

```cpp
// Named class — has constructor and destructor
class Named {
public:
    Named()  { cout << "Constructor"; }
    ~Named() { cout << "Destructor"; }
};

// Anonymous class — no constructor, no destructor
class {
public:
    int x;
    void show() { cout << x; }
} obj;   // object declared inline
```

> **MCQ Answer:** "If a class does not have a name" → **d) It will neither have a constructor nor destructor**

---

## 50. Array of Pointers — Correct Syntax

```cpp
// Array of 10 ints (single pointer)
int* arr = new int[10];          // correct for array of ints

// Array of 10 int POINTERS (double pointer)
int** arr = new int*[10];        // correct for array of POINTERS to int

// Wrong — type mismatch!
// int* arr = new int*[10];      // ERROR: assigning int** to int*
```

| Declaration | Meaning |
|---|---|
| `int arr[10]` | Static array of 10 ints |
| `int* arr = new int[10]` | Dynamic array of 10 ints |
| **`int** arr = new int*[10]`** | **Dynamic array of 10 int pointers** |

> **MCQ Answer:** Correct syntax for array of pointers of integers size 10 → **b) `int **arr = new int*[10];`**

---

## 51. Double Delete & NULL/nullptr Delete

### Deleting NULL/nullptr — SAFE (no-op)
```cpp
int* ptr = NULL;
delete ptr;    // SAFE: C++ guarantees deleting null is a no-op
```

### Double Delete — UNDEFINED BEHAVIOUR
```cpp
int* ptr = new int;
delete ptr;    // OK
delete ptr;    // UNDEFINED BEHAVIOUR: may crash, heap corruption
```

**Fix — always set nullptr after delete:**
```cpp
delete ptr;
ptr = nullptr;
delete ptr;    // now safe: deleting nullptr does nothing
```

---

## 52. Composition — Object Inside Object

**Composition** provides the facility of using an **object of one class inside another class**.

```cpp
class Engine {
public:
    void start() { cout << "Engine started"; }
};
class Car {
    Engine engine;    // Car HAS-A Engine (composition)
public:
    void drive() {
        engine.start();
        cout << " Car moving!";
    }
};
```

> **MCQ Answer:** "Facility of using object of a class inside other classes" = **b) Composition**

---

## 53. Static vs Dynamic Type Checking

| | Static | Dynamic |
|---|---|---|
| When | Compile time | Runtime |
| Examples | Normal function calls, overloading | Virtual function dispatch |

**C++ supports BOTH** → static (overloading, templates) AND dynamic (virtual dispatch).

> **MCQ Answer:** "C++ allows" → **d) Both static and dynamic type checking**

---

## 54. Complete MCQ Answer Key (All Sets)

### Set 1
| Q | Answer |
|---|---|
| 1 | b) Encapsulation |
| 2 | a) Struct=public, Class=private |
| 3 | a) Allowing overriding of functions |
| 4 | c) Inheritance |
| 5 | c) int func(float); float func(int,int,char) |
| 6 | c) A,B→C |
| 7 | b) Shows only required things |
| 8 | d) Both procedural and OOP |
| 9 | b) Subdividing into small independent parts |
| 10 | d) Polymorphism (missing) |

### Set 2
| Q | Answer |
|---|---|
| 1 | c) Singleton class |
| 2 | a) Friend constructor (doesn't exist) |
| 3 | b) Derived pointer CANNOT point to base object |
| 4 | b) Friend function (NOT a class member) |
| 5 | b) Member functions |
| 6 | c) Object (cannot be a friend) |
| 7 | d) All of the mentioned |
| 8 | b) Composition |
| 9 | b) 2 types |
| 10 | d) Inheritance AND Virtual functions |
| 11 | c) Using Templates |
| 12 | c) class |
| 13 | c) Dynamic loading |
| 14 | c) Ad-hoc polymorphism |
| 15 | b) Bottom-up |

### Set 3
| Q | Answer |
|---|---|
| 1 | b) << |
| 2 | c) Constructors (cannot be virtual) |
| 3 | a) Virtual functions |
| 4 | d) Both static and dynamic type checking |
| 5 | d) Reduced both testing and maintenance |
| 6 | d) All of the mentioned |
| 7 | d) Neither I nor II |
| 8 | c) Distributive (not a valid type) |
| 9 | d) Neither constructor nor destructor |
| 10 | a) I only |
| 11 | a) Private |
| 12 | d) All of the mentioned |
| 13 | b) Structures can have member functions |
| 14 | d) By declaring a pure virtual function |
| 15 | b) Object is instance of its class |

### Set 4 (new/malloc/delete)
| Q | Answer |
|---|---|
| 1 | c) new calls constructor; malloc does not |
| 2 | a) Avoid multiple copies of base class in derived |
| 3 | c) delete=single; delete[]=array |
| 4 | b) Constructor x5, Destructor x1 (UB — delete not delete[]) |
| 5 | a) Constructor x5, Destructor x5 (correct delete[]) |
| 6 | a) Constructing Base, Constructing Derived, Destructing Base (no virtual) |
| 7 | b) Constructing Base, Constructing Derived, Destructing Derived, Destructing Base (virtual ~Base) |
| 8 | b) int **arr = new int*[10] |
| 9 | d) i, ii and iii (all correct) |
| 10 | c) Compile-time error (private constructor + private member) |
| 11 | d) Compiled and executed successfully (delete NULL = safe) |
| 12 | a) Undefined behaviour (double delete) |
