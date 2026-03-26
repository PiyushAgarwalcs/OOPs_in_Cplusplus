# 📘 C++ Object-Oriented Programming — Complete Notes

---

## 1. What is OOP?

**OOP (Object-Oriented Programming)** is a methodology or paradigm to design a program using **classes and objects**.
It simplifies software development and maintenance by providing key concepts.

> C++ = **Objects + Classes**

---

## 2. OOP vs POP (Procedural-Oriented Programming)

| Feature | OOP | POP |
|---|---|---|
| Focus | Objects | Functions / Procedures |
| Approach | **Bottom-up** | **Top-down** |
| Data | Secure (encapsulated inside class) | Shared globally — risk of misuse |
| Reusability | High (via inheritance) | Low |
| Real-world modeling | ✅ Yes | ❌ No |
| Examples | C++, Java, Python | C, Pascal, Fortran |
| Division | Program divided into objects | Program divided into functions |
| Access | Data hidden via access specifiers | No data hiding |

---

## 3. Advantages of OOP

1. **Modularity** — Break large problems into manageable, self-contained objects
2. **Reusability** — Reuse existing code via inheritance and composition
3. **Extensibility** — Easily add new features by extending existing classes
4. **Maintainability** — Self-contained objects are easier to debug and update
5. **Data Security** — Data is hidden inside classes using access specifiers
6. **Scalability** — System can grow by adding new objects

---

## 4. Why is OOP Popular?

- Models **real-world entities** naturally (Dog, Car, BankAccount etc.)
- Makes large codebases **manageable and organized**
- Promotes **code reuse** — write once, use everywhere
- **Encapsulation** prevents accidental data corruption
- **Polymorphism** allows flexible, extensible design
- Industry standard for most software systems

---

## 5. Main Features of OOP

1. **Class & Object** — blueprint and instance
2. **Encapsulation** — bundling data + methods
3. **Abstraction** — hiding complexity
4. **Inheritance** — reusing code via IS-A relationship
5. **Polymorphism** — one interface, many forms

---

## 6. Class & Object

### Class
- A **blueprint / template** from which objects are created
- Contains fields (data) and methods (functions)
- **Does not occupy memory** by itself

```cpp
class Student {
public:
    int id;
    string name;
};
```

### Object
- An **instance** of a class
- Has **state** (data) and **behaviour** (functionality)
- Created at **runtime** — occupies memory

```cpp
// Stack allocation
Student s1;
s1.id = 101;
s1.name = "Alice";

// Heap allocation
Student *s2 = new Student;
s2->id = 102;
s2->name = "Bob";
```

### Full Example

```cpp
#include <iostream>
using namespace std;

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

int main() {
    Student s1;
    Student s2;
    Student *s3 = new Student;

    s1.insert(101, "Alice");
    s2.insert(102, "Bob");
    s3->insert(103, "Charlie");

    s1.display();
    s2.display();
    s3->display();
    (*s3).display();   // same as s3->display()

    return 0;
}
```

> **Size of an empty class = 1 byte** (to give each object a unique address)

---

## 7. Access Specifiers

Control **who can access** members of a class.

```cpp
class Student {
private:
    int id;          // hidden from outside world

public:
    string name;     // accessible from anywhere

    void insert(int i, string n) {
        id = i;      // private member accessible INSIDE class
        name = n;
    }
};
```

| Specifier | Accessible From | Default |
|---|---|---|
| `public` | Everywhere | — |
| `private` | Only inside class | **Yes (in class)** |
| `protected` | Inside class + derived classes | — |

> **Key Rules:**
> - `private` cannot be inherited (available but not accessible)
> - `protected` can't be used in `main()` but CAN be used in inherited classes
> - **Struct default = public | Class default = private**

---

## 8. Getters & Setters

Since data is `private`, use getter (read) and setter (write) methods for controlled access.

```cpp
class Student {
private:
    int age;

public:
    void setAge(int a) {
        if (a > 0) age = a;    // validation possible in setter
    }

    int getAge() {
        return age;
    }
};

int main() {
    Student s;
    s.setAge(20);
    cout << "Age: " << s.getAge() << endl;
    return 0;
}
```

---

## 9. Object Creation — Stack vs Heap

```cpp
class Hero {
public:
    int level;
};

int main() {
    // Stack allocation — auto cleanup, use dot operator
    Hero a;
    a.level = 5;

    // Heap allocation — manual delete, use arrow operator
    Hero *b = new Hero();
    b->level = 10;

    (*b).level = 15;   // same as b->level — dereference then dot

    delete b;          // must free heap memory!
    return 0;
}
```

| | Stack | Heap |
|---|---|---|
| Operator | `.` (dot) | `->` (arrow) |
| Memory cleanup | Automatic | Manual (`delete`) |
| Default values | Garbage | 0 (initialized with `new`) |
| Speed | Faster | Slightly slower |

---

## 10. Constructors

A **constructor** is a special method that:
- Is **automatically invoked** when object is created
- Has **same name as class**
- Has **no return type**
- Initializes data members

By default you get: **1. Default Constructor 2. Copy Constructor 3. Destructor**

### Default Constructor

```cpp
class Student {
public:
    int id;
    string name;

    Student() {
        cout << "Constructor called" << endl;
    }
};

int main() {
    Student s1;    // default constructor called automatically
    return 0;
}
```

### Parameterized Constructor

```cpp
class Student {
public:
    int id;
    string name;

    Student(int i, string n) {
        id = i;
        name = n;
    }
};

int main() {
    Student s1(101, "Alice");
    Student s2(102, "Bob");
    Student *s3 = new Student(103, "Charlie");
    return 0;
}
```

### Copy Constructor

Creates a new object as a copy of an existing object.

```cpp
class Student {
public:
    int id;
    string name;

    Student(int i, string n) {
        id = i;
        name = n;
    }

    void display() {
        cout << id << " " << name << endl;
    }
};

int main() {
    Student s1(101, "Alice");
    s1.display();

    Student s2(s1);    // default copy constructor
    s2.display();

    return 0;
}
```

**When is copy constructor called?**
1. Object initialized with another existing object of same class: `Student s2(s1)`
2. Object passed **by value** as argument to a function
3. Function **returns** object of same class by value

---

## 11. Shallow Copy vs Deep Copy

| | Shallow Copy | Deep Copy |
|---|---|---|
| What is copied | Address of pointer | Actual data at that address |
| Independence | Both objects share memory | Fully independent |
| Risk | Dangling pointer issue | Safe |
| Provided by | Default copy constructor | Must write manually |

```cpp
// Shallow Copy — both point to SAME array (DANGEROUS)
class Marks {
public:
    int *ptr;

    Marks(int val) {
        ptr = new int;
        *ptr = val;
    }

    // Default copy constructor does: ptr = obj.ptr  (copies address only!)
};

// Deep Copy — each gets its OWN memory (SAFE)
class Marks {
public:
    int *ptr;

    Marks(int val) {
        ptr = new int;
        *ptr = val;
    }

    Marks(Marks &obj) {    // custom copy constructor
        ptr = new int;     // new memory allocated
        *ptr = *obj.ptr;   // copy the actual VALUE
    }
};
```

---

## 12. this Keyword

`this` is a pointer that points to the **current object**. Available in all non-static member functions.

**Use cases:**
- Resolve naming ambiguity between parameter and member variable
- Return current object (method chaining)

```cpp
class Student {
public:
    int id;
    string name;

    Student(int id, string name) {
        this->id = id;       // this->id = member, id = parameter
        this->name = name;
    }

    void display() {
        cout << this->id << " " << this->name << endl;
    }
};

int main() {
    Student s(101, "Alice");
    s.display();
    return 0;
}
```

---

## 13. Destructor

A **destructor** works opposite to constructor — it destroys objects when they go out of scope.

- Same name as class but **prefixed with `~`**
- Called **automatically** (stack) or via `delete` (heap)
- **No parameters, no return type**
- **Cannot be overloaded** — only ONE destructor per class

```cpp
class Student {
public:
    Student() {
        cout << "Constructor called" << endl;
    }

    ~Student() {
        cout << "Destructor called" << endl;
    }
};

int main() {
    Student s1;               // stack — destructor auto-called at end of scope
    Student *s2 = new Student;
    delete s2;                // heap — must manually call delete
    return 0;
}
```

**Output:**
```
Constructor called    (s1)
Constructor called    (s2)
Destructor called     (s2 — via delete)
Destructor called     (s1 — auto at end of main)
```

> **Memory Leak:** If you forget `delete` on heap object, destructor is never called and memory is lost!

---

## 14. Encapsulation

**Encapsulation** = bundling data and the methods that operate on it into a single unit (class). Used to hide internal state.

Leads to **Data Hiding** — preventing unauthorized access.

```cpp
class BankAccount {
private:
    double balance;           // hidden from outside

public:
    void deposit(double amount) {
        if (amount > 0) balance += amount;
    }

    void withdraw(double amount) {
        if (amount <= balance) balance -= amount;
        else cout << "Insufficient funds!" << endl;
    }

    double getBalance() {
        return balance;       // controlled read access
    }
};

int main() {
    BankAccount acc;
    acc.deposit(1000);
    acc.withdraw(200);
    cout << acc.getBalance() << endl;   // 800
    // acc.balance = -9999;             // ERROR: private!
    return 0;
}
```

---

## 15. Abstraction

**Abstraction** = hiding complex implementation, showing only essential features.

> You drive a car using the steering and pedals — you don't need to know the engine internals.

### Difference: Abstraction vs Data Hiding

| Abstraction | Data Hiding |
|---|---|
| Hides complex **implementation** | Hides **data** from outside access |
| Achieved via abstract class / interface | Achieved via `private` / `protected` |
| Hides **HOW** something works | Protects **WHAT** the data is |
| Hides complexity from user | Keeps data safe from unauthorized access |
| Developer can change internal implementation without affecting interface | Uses getter/setter for controlled access |

### Abstraction using Pure Virtual Function

```cpp
#include <iostream>
using namespace std;

class Shape {                     // abstract class
public:
    virtual void draw() = 0;      // pure virtual — must be overridden
    virtual double area() = 0;

    void describe() {
        cout << "I am a shape" << endl;   // concrete method allowed
    }
};

class Circle : public Shape {
    double radius;
public:
    Circle(double r) {
        radius = r;
    }

    void draw() override {
        cout << "Drawing Circle" << endl;
    }

    double area() override {
        return 3.14159 * radius * radius;
    }
};

class Rectangle : public Shape {
    double length, width;
public:
    Rectangle(double l, double w) {
        length = l;
        width = w;
    }

    void draw() override {
        cout << "Drawing Rectangle" << endl;
    }

    double area() override {
        return length * width;
    }
};

int main() {
    Shape *s1 = new Circle(5);
    Shape *s2 = new Rectangle(4, 6);

    s1->draw();
    cout << "Circle area: " << s1->area() << endl;

    s2->draw();
    cout << "Rectangle area: " << s2->area() << endl;

    return 0;
}
```

---

## 16. Inheritance

**Inheritance** = process where a child class acquires properties of a parent class. Models an **IS-A** relationship.

| Term | Also Called |
|---|---|
| Base Class | Parent Class, Super Class |
| Derived Class | Child Class, Sub Class |

```cpp
class Animal {
public:
    void eat() {
        cout << "Eating..." << endl;
    }

    void breathe() {
        cout << "Breathing..." << endl;
    }
};

class Dog : public Animal {
public:
    void bark() {
        cout << "Woof!" << endl;
    }
};

int main() {
    Dog d;
    d.eat();       // inherited from Animal
    d.breathe();   // inherited from Animal
    d.bark();      // Dog's own method
    return 0;
}
```

### Available vs Accessible

- **Available** — everything from base class is present in derived (including private)
- **Accessible** — private members are NOT directly usable in derived class
- Analogy: *"Father's bank balance is available to Son but not directly accessible."*

### Key Rules
- `private` members: inherited but **not accessible** in derived class
- `protected` members: inherited and **accessible** in derived class, but NOT in `main()`
- `public` members: fully accessible everywhere

```cpp
class Base {
private:
    int x;         // available in Derived but NOT accessible

protected:
    int y;         // accessible in Derived but NOT in main()

public:
    int z;         // accessible everywhere
};

class Derived : public Base {
public:
    void show() {
        // cout << x;   // ERROR: private not accessible
        cout << y;      // OK: protected accessible in derived
        cout << z;      // OK: public accessible
    }
};
```

### Types of Inheritance

#### 1. Single Inheritance
```cpp
class Animal {
public:
    void eat() { cout << "Eating" << endl; }
};

class Dog : public Animal {
public:
    void bark() { cout << "Woof!" << endl; }
};
```

#### 2. Multilevel Inheritance
```cpp
class Animal {
public:
    void eat() { cout << "Eating" << endl; }
};

class Dog : public Animal {
public:
    void bark() { cout << "Woof!" << endl; }
};

class Puppy : public Dog {
public:
    void weep() { cout << "Crying..." << endl; }
};

int main() {
    Puppy p;
    p.eat();    // from Animal
    p.bark();   // from Dog
    p.weep();   // own
    return 0;
}
```

#### 3. Multiple Inheritance
```cpp
class Mother {
public:
    void cook() { cout << "Mother cooking" << endl; }
};

class Father {
public:
    void earn() { cout << "Father earning" << endl; }
};

class Child : public Mother, public Father {
public:
    void play() { cout << "Child playing" << endl; }
};

int main() {
    Child c;
    c.cook();   // from Mother
    c.earn();   // from Father
    c.play();   // own
    return 0;
}
```

#### 4. Hierarchical Inheritance
```cpp
class Animal {
public:
    void eat() { cout << "Eating" << endl; }
};

class Dog : public Animal {
public:
    void bark() { cout << "Woof!" << endl; }
};

class Cat : public Animal {
public:
    void meow() { cout << "Meow!" << endl; }
};
```

#### 5. Hybrid Inheritance
Combination of 2+ types. Often leads to Diamond Problem.

---

## 17. Polymorphism

**Polymorphism** = "many forms" — same interface, different behavior.

> "A person at the same time is a father, a husband, an employee — same person, different roles."

### Types

| Type | Also Called | How |
|---|---|---|
| Compile-time | Static / Early Binding | Function overloading, Operator overloading |
| Runtime | Dynamic / Late Binding | Virtual functions + Inheritance |

### Function Overloading (Compile-time)

```cpp
class Calculator {
public:
    int add(int a, int b) {
        return a + b;
    }

    double add(double a, double b) {
        return a + b;
    }

    int add(int a, int b, int c) {
        return a + b + c;
    }
};

int main() {
    Calculator calc;
    cout << calc.add(2, 3) << endl;         // 5
    cout << calc.add(2.5, 3.5) << endl;     // 6.0
    cout << calc.add(1, 2, 3) << endl;      // 6
    return 0;
}
```

### Operator Overloading (Compile-time)

```cpp
class Distance {
public:
    int meters;

    Distance operator+(Distance d) {
        Distance result;
        result.meters = this->meters + d.meters;
        return result;
    }
};

int main() {
    Distance d1, d2, d3;
    d1.meters = 10;
    d2.meters = 20;
    d3 = d1 + d2;    // calls operator+
    cout << d3.meters << endl;   // 30
    return 0;
}
```

### Function Overriding (Runtime Polymorphism)

Redefining base class function in derived class with **same signature**.

```cpp
class Animal {
public:
    virtual void sound() {      // virtual = runtime polymorphism
        cout << "Generic animal sound" << endl;
    }
};

class Dog : public Animal {
public:
    void sound() override {     // override base class
        cout << "Woof!" << endl;
    }
};

class Cat : public Animal {
public:
    void sound() override {
        cout << "Meow!" << endl;
    }
};

int main() {
    Animal *a1 = new Dog();
    Animal *a2 = new Cat();

    a1->sound();   // "Woof!"  — calls Dog's version
    a2->sound();   // "Meow!" — calls Cat's version
    // Without virtual → both would call Animal::sound()!

    return 0;
}
```

### Accessing Base Class Function from Derived

```cpp
class Base {
public:
    void print() {
        cout << "Base print()" << endl;
    }
};

class Derived : public Base {
public:
    void print() {
        cout << "Derived print()" << endl;
    }
};

int main() {
    Derived d1, d2;
    d1.print();            // "Derived print()"
    d2.Base::print();      // "Base print()" — scope resolution
    return 0;
}
```

---

## 18. Virtual Functions

A **virtual function** is a member function in the base class you expect to redefine in derived classes.

- Declared using `virtual` keyword
- Tells compiler to perform **dynamic linkage / late binding**
- Resolved at runtime based on actual object type (not pointer type)

```cpp
class Animal {
public:
    virtual void sound() {
        cout << "Animal sound" << endl;
    }
};

class Dog : public Animal {
public:
    void sound() override {
        cout << "Woof!" << endl;
    }
};

int main() {
    Animal *ptr = new Dog();
    ptr->sound();    // "Woof!" — late binding (correct!)
    // Without virtual → "Animal sound" (early binding — wrong!)
    return 0;
}
```

### 3 Critical Scenarios

**Scenario 1 — Pure virtual (correct runtime dispatch)**
```cpp
class Hero {
public:
    virtual void fight() = 0;     // pure virtual
};

class Player : public Hero {
public:
    void fight() override {
        cout << "Player is fighting!" << endl;
    }
};

int main() {
    Hero *obj = new Player();
    obj->fight();    // Output: "Player is fighting!"
    return 0;
}
```

**Scenario 2 — No virtual (base always called — WRONG!)**
```cpp
class Hero {
public:
    void fight() {                // NOT virtual
        cout << "Hero is fighting!" << endl;
    }
};

class Player : public Hero {
public:
    void fight() {
        cout << "Player is fighting!" << endl;
    }
};

int main() {
    Hero *obj = new Player();
    obj->fight();    // Output: "Hero is fighting!" — base called even though obj is Player
    return 0;
}
```

**Scenario 3 — Virtual with body (correct)**
```cpp
class Hero {
public:
    virtual void fight() {        // virtual (has body)
        cout << "Hero is fighting!" << endl;
    }
};

class Player : public Hero {
public:
    void fight() override {
        cout << "Player is fighting!" << endl;
    }
};

int main() {
    Hero *obj = new Player();
    obj->fight();    // Output: "Player is fighting!" — correct!
    return 0;
}
```

---

## 19. Pure Virtual Function & Abstract Class

### Pure Virtual Function

A function with **no definition** — forces derived classes to implement it.

```cpp
virtual void display() = 0;    // pure virtual — no body!
```

### Abstract Class

A class with **at least one pure virtual function**.

- ❌ **Cannot create object** of abstract class directly
- ✅ **Can create pointer/reference** of abstract class
- ✅ **Can have concrete (non-virtual) functions**
- Derived class MUST override all pure virtual functions, else it also becomes abstract

```cpp
class Animal {                   // abstract class
public:
    virtual void sound() = 0;    // pure virtual — no body!

    void breathe() {
        cout << "Breathing..." << endl;    // concrete method — OK
    }
};

class Dog : public Animal {
public:
    void sound() override {
        cout << "Woof!" << endl;
    }
};

class Cat : public Animal {
public:
    void sound() override {
        cout << "Meow!" << endl;
    }
};

int main() {
    // Animal a;                  // ERROR: cannot instantiate abstract class!
    Animal *ptr1 = new Dog();    // OK: pointer of abstract class
    Animal *ptr2 = new Cat();

    ptr1->sound();   // Woof!
    ptr2->sound();   // Meow!
    ptr1->breathe(); // Breathing...

    return 0;
}
```

> **Why can't we make object of abstract class?**
> Because it has a pure virtual function with no body — the object would be incomplete. How would the compiler call a function that has no implementation?

> **Answer:** Abstract class → **0 direct instances**. Only pointer/reference allowed.

### Interface vs Abstract Class

| | Abstract Class | Interface (C++ convention) |
|---|---|---|
| Pure virtual functions | At least one | ALL functions |
| Concrete methods | Allowed | Not allowed |
| Data members | Allowed | Not allowed |
| Use | Partial abstraction + shared code | Full abstraction (contract only) |

---

## 20. Friend Function

A **friend function** is a normal function (NOT a member of the class) that is allowed to access `private` and `protected` members.

```cpp
class Box {
private:
    int length;

public:
    Box(int l) {
        length = l;
    }

    friend void printLength(Box b);    // declare inside class
};

void printLength(Box b) {              // define outside — NOT a member
    cout << "Length: " << b.length << endl;   // can access private!
}

int main() {
    Box box(10);
    printLength(box);    // Output: Length: 10
    return 0;
}
```

### Key Rules of Friend Functions

| Rule | Detail |
|---|---|
| NOT a member | Cannot be called with dot operator on object |
| Access | Can access private + protected members |
| Declaration | Inside class (public or private — no difference) |
| Definition | Outside class, no `ClassName::` prefix |
| Not inherited | If B is friend of A, B is NOT friend of A's derived class |
| Not mutual | If A is friend of B, B is NOT automatically friend of A |
| Not transitive | A friend of B, B friend of C → A NOT friend of C |

```cpp
class Math {
private:
    int value;

public:
    Math(int v) {
        value = v;
    }

    friend int square(Math m);    // friend function
};

int square(Math m) {
    return m.value * m.value;     // access private member
}

int main() {
    Math m(5);
    cout << square(m) << endl;    // Output: 25
    return 0;
}
```

---

## 21. Exception Handling

**Exception** = A runtime error that disrupts normal execution (bad input, missing file, network failure, etc.).

**Goal:** Don't crash! Give the user a meaningful message.

### try — throw — catch

```cpp
try {
    // code that might cause an exception
    throw value;      // signal the exception
}
catch (type variable) {
    // handle the exception
}
```

```cpp
#include <iostream>
using namespace std;

int divide(int a, int b) {
    if (b == 0) {
        throw "Division by zero error!";   // throw a message
    }
    return a / b;
}

int main() {
    try {
        cout << divide(10, 2) << endl;    // OK
        cout << divide(10, 0) << endl;    // throws!
    }
    catch (const char *msg) {
        cout << "Exception caught: " << msg << endl;
    }

    return 0;
}
```

### Multiple catch Blocks

```cpp
int main() {
    try {
        int x;
        cin >> x;
        if (x == 0) throw 0;             // throw int
        if (x < 0) throw "Negative!";    // throw string
        cout << 100 / x << endl;
    }
    catch (int e) {
        cout << "Int exception: " << e << endl;
    }
    catch (const char *msg) {
        cout << "String exception: " << msg << endl;
    }
    catch (...) {
        cout << "Unknown exception!" << endl;   // catch-all — MUST be last!
    }

    return 0;
}
```

### Types of Errors

| Type | Detected By | Example |
|---|---|---|
| Syntax Error | Compiler | Missing `;`, wrong spelling |
| Logical Error | Debugger | Wrong formula, off-by-one |
| Runtime Error | Exception Handling | Division by zero, bad input |

---

## 22. Diamond Problem & Multiple Inheritance

### The Diamond Problem

Occurs when class D inherits from B and C, and both B and C inherit from A.
D gets **two copies** of A → ambiguity!

```
    A
   / \
  B   C
   \ /
    D     ← D inherits A TWICE!
```

```cpp
class A {
public:
    void show() { cout << "A's show()" << endl; }
};

class B : public A { };
class C : public A { };

class D : public B, public C { };

int main() {
    D obj;
    // obj.show();       // ERROR: ambiguous! Which A::show?
    obj.B::show();       // OK: explicit call
    obj.C::show();       // OK: explicit call
    return 0;
}
```

### Solution: Virtual Inheritance

```cpp
class A {
public:
    void show() { cout << "A's show()" << endl; }
};

class B : virtual public A { };   // virtual!
class C : virtual public A { };   // virtual!
class D : public B, public C { };

int main() {
    D obj;
    obj.show();    // OK: only ONE copy of A now — no ambiguity!
    return 0;
}
```

### Why Java Doesn't Have Diamond Problem

Java **does not support multiple class inheritance**. A class can only extend ONE class.

Instead, Java provides **Interfaces** which can be multiply implemented:

```java
// Java
interface Flyable { void fly(); }
interface Swimmable { void swim(); }
class Duck implements Flyable, Swimmable {   // implements both
    public void fly() { System.out.println("Flying"); }
    public void swim() { System.out.println("Swimming"); }
}
```

> **Which inheritance is NOT supported in Java?** → **Multiple inheritance of classes** (Diamond problem reason). Supported via interfaces instead.

---

## 23. Static Keyword in OOP

### Static Data Member
Shared by ALL objects — only ONE copy exists.

```cpp
class Student {
public:
    int id;
    string name;
    static int count;    // shared by all objects

    Student(int i, string n) {
        id = i;
        name = n;
        count++;         // count increments for every new student
    }
};

int Student::count = 0;    // define and initialize outside class

int main() {
    Student s1(1, "Alice");
    Student s2(2, "Bob");
    Student s3(3, "Charlie");

    cout << "Total students: " << Student::count << endl;   // 3
    return 0;
}
```

### Static Member Function
Can be called **without any object**.

```cpp
class MathUtils {
public:
    static int square(int x) {
        return x * x;
    }

    static int cube(int x) {
        return x * x * x;
    }
};

int main() {
    cout << MathUtils::square(5) << endl;   // 25 — no object needed!
    cout << MathUtils::cube(3) << endl;     // 27
    return 0;
}
```

---

## 24. Virtual Destructor (Critical!)

**Problem:** Without virtual destructor, only base class destructor is called when deleting via a base pointer → **memory leak!**

```cpp
class Animal {
public:
    Animal() { cout << "Animal Constructor" << endl; }
    ~Animal() { cout << "Animal Destructor" << endl; }    // NOT virtual!
};

class Dog : public Animal {
    int *data;
public:
    Dog() {
        data = new int[100];
        cout << "Dog Constructor" << endl;
    }
    ~Dog() {
        delete[] data;
        cout << "Dog Destructor" << endl;
    }
};

int main() {
    Animal *ptr = new Dog();
    delete ptr;
    // Output: Animal Constructor → Dog Constructor → Animal Destructor
    // Dog Destructor NEVER called → data[] is LEAKED!
}
```

**Fix: Make base destructor virtual**

```cpp
class Animal {
public:
    Animal() { cout << "Animal Constructor" << endl; }
    virtual ~Animal() { cout << "Animal Destructor" << endl; }   // virtual!
};

class Dog : public Animal {
    int *data;
public:
    Dog() {
        data = new int[100];
        cout << "Dog Constructor" << endl;
    }
    ~Dog() {
        delete[] data;
        cout << "Dog Destructor" << endl;
    }
};

int main() {
    Animal *ptr = new Dog();
    delete ptr;
    // Output: Animal Constructor → Dog Constructor → Dog Destructor → Animal Destructor (CORRECT!)
}
```

---

## 25. Pointers in Inheritance (Upcasting vs Downcasting)

```cpp
class A { };
class B : public A { };
class C : public B { };
```

| Expression | Valid? | Reason |
|---|---|---|
| `A *ptr = new A()` | ✅ | Base → base |
| `A *ptr = new B()` | ✅ | Upcasting — always safe |
| `A *ptr = new C()` | ✅ | C IS-A B IS-A A |
| `B *ptr = new C()` | ✅ | Upcasting |
| `B *ptr = new A()` | ❌ | Downcasting — not allowed |
| `C *ptr = new A()` | ❌ | Not allowed |

---

## 26. new vs malloc

| Feature | `new` | `malloc` |
|---|---|---|
| Type | **Operator** | **Function** |
| Calls constructor? | **YES** | **NO** |
| Returns | Correctly typed pointer | `void*` (needs typecast) |
| On failure | Throws `std::bad_alloc` | Returns `NULL` |
| Available in | C++ only | C and C++ |

```cpp
class Student {
public:
    int id;
    Student() {
        id = 0;
        cout << "Constructor called!" << endl;
    }
};

int main() {
    Student *s1 = new Student();              // constructor IS called
    Student *s2 = (Student*) malloc(sizeof(Student));   // constructor NOT called!

    delete s1;     // destructor called
    free(s2);      // destructor NOT called!
    return 0;
}
```

---

## 27. delete vs delete[]

```cpp
class Box {
public:
    Box() { cout << "Constructor" << endl; }
    ~Box() { cout << "Destructor" << endl; }
};

int main() {
    // Single object
    Box *b = new Box();
    delete b;          // correct — calls 1 destructor

    // Array of objects
    Box *arr = new Box[5];
    delete[] arr;      // correct — calls 5 destructors

    // Wrong: using delete (not delete[]) on array → UNDEFINED BEHAVIOUR
    // Box *arr2 = new Box[5];
    // delete arr2;    // WRONG: only 1 destructor called, rest leaked!
    return 0;
}
```

---

## 28. Singleton Design Pattern

Ensures **only ONE object** of a class is ever created.

```cpp
class DatabaseConnection {
private:
    static DatabaseConnection *instance;

    DatabaseConnection() {                              // private constructor
        cout << "DB Connection created!" << endl;
    }

    DatabaseConnection(const DatabaseConnection &) = delete;  // no copy

public:
    static DatabaseConnection *getInstance() {
        if (instance == nullptr) {
            instance = new DatabaseConnection();       // create only once
        }
        return instance;
    }

    void query(string sql) {
        cout << "Executing: " << sql << endl;
    }
};

DatabaseConnection *DatabaseConnection::instance = nullptr;

int main() {
    DatabaseConnection *db1 = DatabaseConnection::getInstance();
    db1->query("SELECT * FROM users");

    DatabaseConnection *db2 = DatabaseConnection::getInstance();
    db2->query("INSERT INTO users VALUES('Alice')");

    cout << (db1 == db2 ? "Same instance!" : "Different!") << endl;   // Same instance!
    return 0;
}
```

---

## 29. Friend Class

All functions of one class can access `private`/`protected` members of another.

```cpp
class ClassA {
private:
    int secret = 42;

    friend class ClassB;    // ClassB can access A's private members
};

class ClassB {
public:
    void revealSecret(ClassA a) {
        cout << "Secret: " << a.secret << endl;   // OK!
    }
};

int main() {
    ClassA a;
    ClassB b;
    b.revealSecret(a);    // Output: Secret: 42
    return 0;
}
```

**Friendship Rules:**
- Not mutual: A friend of B ≠ B friend of A
- Not inherited: B friend of A, C inherits B → C NOT friend of A
- Not transitive: A friend of B, B friend of C → A NOT friend of C

---

## 30. MCQ Answer Key

### Set 1
| Q | Answer |
|---|---|
| 1 | b) Encapsulation |
| 2 | a) Struct=public default, Class=private default |
| 3 | a) Concept of allowing overriding of functions |
| 4 | c) Inheritance |
| 5 | c) `int func(float); float func(int,int,char)` |
| 6 | c) A,B→C |
| 7 | b) Shows only required things to outer world |
| 8 | d) Both procedural and object oriented |
| 9 | b) Subdividing program into small independent parts |
| 10 | d) Polymorphism (missing) |

### Set 2
| Q | Answer |
|---|---|
| 1 | c) Singleton class |
| 2 | a) Friend constructor (doesn't exist!) |
| 3 | b) Derived class pointer CANNOT point to base object |
| 4 | b) Friend function (NOT a member) |
| 5 | b) Member functions |
| 6 | c) Object |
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
| 1 | b) `<<` |
| 2 | c) Constructors (cannot be virtual) |
| 3 | a) Virtual functions |
| 4 | d) Both static and dynamic type checking |
| 5 | d) Reduced both testing and maintenance |
| 6 | d) All of the mentioned |
| 7 | d) Neither I nor II |
| 8 | c) Distributive (not a type) |
| 9 | d) Neither constructor nor destructor |
| 10 | a) I only |
| 11 | a) Private |
| 12 | d) All of the mentioned |
| 13 | b) Structures can have member functions |
| 14 | d) By declaring a pure virtual function |
| 15 | b) Object is instance of its class |

### Set 4
| Q | Answer |
|---|---|
| 1 | c) new calls constructor; malloc does not |
| 2 | a) Avoid multiple copies of base in derived |
| 3 | c) delete=single; delete[]=array |
| 4 | b) Constructor x5, Destructor x1 (UB — wrong delete) |
| 5 | a) Constructor x5, Destructor x5 (correct delete[]) |
| 6 | a) Constructing Base → Constructing Derived → Destructing Base |
| 7 | b) Constructing Base → Constructing Derived → Destructing Derived → Destructing Base |
| 8 | b) `int **arr = new int*[10]` |
| 9 | d) i, ii and iii — all correct |
| 10 | c) Compile-time error (private constructor) |
| 11 | d) Compiled and executed successfully (delete NULL = safe) |
| 12 | a) Undefined behaviour (double delete) |

---

*C++ OOP Complete Notes — All concepts covered with proper code examples*
