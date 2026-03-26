# C++ OOP — Complete Notes


---

## 1. What is OOP?

**OOP (Object-Oriented Programming)** is a methodology or paradigm to design a program using **classes and objects**.
It simplifies software development and maintenance. C++ = Objects + Classes.

> **Simula** is the first OOP language. C++ supports both OOP and procedural programming.

OOP uses a **bottom-up approach** (opposite of procedural which is top-down).

---

## 2. OOP vs POP (Procedural-Oriented Programming)

| Feature | OOP | POP |
|---|---|---|
| Focus | Objects | Functions / Procedures |
| Approach | **Bottom-up** | **Top-down** |
| Data | Secure — encapsulated inside class | Shared globally — risk of misuse |
| Reusability | High (inheritance, composition) | Low |
| Real-world modeling | Yes | No |
| Division | Program divided into objects | Program divided into functions |
| Data hiding | Yes (access specifiers) | No |
| Examples | C++, Java, Python | C, Pascal, Fortran |

---

## 3. Advantages of OOP & Why it is Popular

1. **Modularity** — break large problems into manageable, self-contained objects
2. **Reusability** — reuse code via inheritance and composition; reduces redundancy
3. **Extensibility** — add new features easily by extending existing classes
4. **Maintainability** — self-contained objects are easier to debug and update
5. **Data Security** — data hidden inside classes using access specifiers
6. **Scalability** — grow system by adding new objects
7. **Models real world** — entities like Dog, Car, BankAccount map naturally to classes

---

## 4. Main Features of OOP

1. **Class & Object** — blueprint + instance
2. **Encapsulation** — bundle data + methods, hide internal state
3. **Abstraction** — hide complexity, expose interface
4. **Inheritance** — reuse via IS-A relationship
5. **Polymorphism** — one interface, many forms

---

## 5. Class & Object

### Class
A **blueprint / template** from which objects are created. Contains fields and methods. Does NOT occupy memory itself.

```cpp
class Student {
public:
    int id;
    string name;
};
```

### Object
An **instance** of a class. Has **state** (data) and **behaviour** (functionality). Created at runtime — occupies memory.

```cpp
// Stack allocation — use dot operator, auto cleanup
Student s1;
s1.id = 101;
s1.name = "Alice";

// Heap allocation — use arrow operator, manual delete
Student *s2 = new Student;
s2->id = 102;
s2->name = "Bob";
(*s2).id = 102;   // same as s2->id — dereference then dot
```

> **Size of empty class = 1 byte** — to ensure each object gets a unique memory address.

### Full Class Example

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

---

## 6. Access Specifiers

Control **who can access** members. Three types in C++ (Java has 4).

| Specifier | Accessible From | Default |
|---|---|---|
| `public` | Anywhere — inside, outside, derived | — |
| `private` | Only inside the class | **Yes (in class)** |
| `protected` | Inside class + derived classes | — |

```cpp
class Student {
private:
    int id;           // only accessible inside class
protected:
    int grade;        // accessible in derived classes, NOT in main()
public:
    string name;      // accessible anywhere

    void insert(int i, string n) {
        id = i;       // private is accessible inside own class
        name = n;
    }
};
```

### Critical Rules
- `private` — inherited but **NOT accessible** in derived class
- `protected` — accessible in derived class but **NOT in `main()`**
- Default for `class` = **private** | Default for `struct` = **public**
- In Java, there is a 4th: **default (package-private)** — accessible within same package

---

## 7. Getters & Setters

Since private data cannot be accessed directly, provide controlled access via getter (read) and setter (write).

```cpp
class Student {
private:
    int age;

public:
    void setAge(int a) {
        if (a > 0 && a < 150)   // validation in setter
            age = a;
    }

    int getAge() {
        return age;
    }
};

int main() {
    Student s;
    s.setAge(20);
    cout << s.getAge() << endl;   // 20
    return 0;
}
```

**Why use them?** Control access, add validation, maintain encapsulation, allow read-only or write-only fields.

---

## 8. Object Creation — Stack vs Heap

```cpp
class Hero {
public:
    int level;
    string name;
};

int main() {
    // Stack — auto cleanup, dot operator, values are garbage if not set
    Hero a;
    a.level = 5;

    // Heap — manual delete, arrow operator, values default to 0 with new
    Hero *b = new Hero();
    b->level = 10;
    b->name = "Warrior";

    cout << b->level << endl;
    cout << (*b).name << endl;   // dereference + dot = same as arrow

    delete b;   // must free heap memory — else MEMORY LEAK!
    return 0;
}
```

| | Stack | Heap |
|---|---|---|
| Operator | `.` dot | `->` arrow |
| Memory cleanup | **Automatic** (out of scope) | **Manual** (`delete`) |
| Default values | Garbage | 0 (when using `new`) |
| Speed | Faster | Slightly slower |

---

## 9. new vs malloc

| Feature | `new` | `malloc` |
|---|---|---|
| Type | **Operator** (C++ only) | **Function** (C and C++) |
| Calls constructor? | **YES** | **NO** |
| Returns | Correctly typed pointer | `void*` — must typecast |
| On failure | Throws `std::bad_alloc` | Returns `NULL` |
| Counterpart | `delete` (calls destructor) | `free()` (NO destructor) |

```cpp
class Box {
public:
    int size;
    Box() {
        size = 0;
        cout << "Constructor called!" << endl;
    }
};

int main() {
    Box *b1 = new Box();                        // constructor IS called
    Box *b2 = (Box*) malloc(sizeof(Box));       // constructor NOT called!

    delete b1;   // destructor called
    free(b2);    // destructor NOT called
    return 0;
}
```

---

## 10. delete vs delete[]

```cpp
class Box {
public:
    Box()  { cout << "Constructor" << endl; }
    ~Box() { cout << "Destructor" << endl; }
};

int main() {
    // Single object
    Box *b = new Box();
    delete b;          // correct: calls 1 destructor

    // Array of objects
    Box *arr = new Box[5];    // 5 constructors called
    delete[] arr;             // correct: 5 destructors called

    // WRONG: delete (not delete[]) on array = UNDEFINED BEHAVIOUR
    // delete arr2;           // only 1 destructor, rest are leaked!
    return 0;
}
```

> **Rule:** Always match `new` with `delete`, and `new[]` with `delete[]`.

### Deleting NULL/nullptr — Safe
```cpp
int *ptr = NULL;
delete ptr;    // completely safe — deleting null is a no-op in C++
```

### Double Delete — Undefined Behaviour
```cpp
int *ptr = new int(5);
delete ptr;    // OK
delete ptr;    // UNDEFINED BEHAVIOUR: may crash or corrupt heap!
ptr = nullptr; // Fix: always set to nullptr after delete
```

---

## 11. Constructors

A **constructor** is a special method that:
- Is **automatically invoked** when object is created
- Has **same name as class**
- Has **no return type**
- Initializes data members

By default you get free: **1. Default Constructor  2. Copy Constructor  3. Destructor**

### Default Constructor (No Parameters)

```cpp
class Student {
public:
    int id;
    string name;

    Student() {
        id = 0;
        name = "Unknown";
        cout << "Default Constructor called" << endl;
    }
};

int main() {
    Student s1;    // default constructor auto-called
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

    Student(Student &obj) {         // copy constructor — MUST be by reference
        id = obj.id;                // if by value: copy calls copy = infinite recursion!
        name = obj.name;
    }

    void display() {
        cout << id << " " << name << endl;
    }
};

int main() {
    Student s1(101, "Alice");
    s1.display();

    Student s2(s1);    // copy constructor called
    s2.display();

    return 0;
}
```

**Copy constructor is called when:**
1. `Student s2(s1)` — object initialized from another object of same class
2. Object passed **by value** as argument to a function
3. Function **returns** object of same class by value

**Can copy constructor be private?** YES — prevents copying of objects.

### Default Arguments in Constructor

```cpp
class Student {
public:
    string name;
    int age;

    Student(string n = "Unknown", int a = 18) {   // default values
        name = n;
        age = a;
    }
};

int main() {
    Student s1;                // "Unknown", 18
    Student s2("Alice", 21);   // "Alice", 21
    return 0;
}
```

---

## 12. Shallow Copy vs Deep Copy

| | Shallow Copy | Deep Copy |
|---|---|---|
| Copies | Address of pointer | Actual data at that address |
| Both objects | Share same memory | Fully independent copies |
| Risk | Dangling pointer — if one deletes, other crashes | Safe |
| Provides | Default copy constructor | Must write manually |

```cpp
class Marks {
public:
    int *ptr;

    Marks(int val) {
        ptr = new int;
        *ptr = val;
    }

    // SHALLOW copy (default) — copies the pointer address
    // Marks(Marks &obj) { ptr = obj.ptr; }  <- DANGEROUS: both share same int!

    // DEEP copy — allocates new memory, copies the value
    Marks(Marks &obj) {
        ptr = new int;      // new independent memory
        *ptr = *obj.ptr;    // copy the actual value, not the address
    }

    ~Marks() {
        delete ptr;
    }
};

int main() {
    Marks m1(95);
    Marks m2(m1);        // deep copy constructor
    *m2.ptr = 80;        // changes m2 only — m1 is unaffected
    cout << *m1.ptr;     // 95 — original safe
    cout << *m2.ptr;     // 80
    return 0;
}
```

---

## 13. this Keyword

`this` is a **pointer to the current object**. Available in all non-static member functions.

```cpp
class Student {
public:
    int id;
    string name;

    Student(int id, string name) {
        this->id = id;       // this->id = member variable, id = parameter
        this->name = name;   // resolves naming ambiguity
    }

    Student& setId(int id) {
        this->id = id;
        return *this;        // return current object (for method chaining)
    }

    void display() {
        cout << id << " " << name << endl;
    }
};

int main() {
    Student s(101, "Alice");
    s.setId(202).display();   // method chaining via this
    return 0;
}
```

**3 uses of `this`:**
1. Resolve ambiguity between member variable and parameter (same name)
2. Return current object — enables method chaining (`return *this`)
3. Pass current object as argument to another method

> `this` is **NOT available in static functions** — they have no associated object.

---

## 14. Destructors

A **destructor** destroys objects and frees resources. Opposite of constructor.

- Same name as class, **prefixed with `~`**
- **No parameters, no return type**
- Called **automatically** (stack) or via `delete` (heap)
- **Cannot be overloaded** — only ONE destructor per class (unlike constructor)
- **CAN be `virtual`** | CANNOT be `const`, `volatile`, or `static`

```cpp
class Student {
public:
    int *data;

    Student(int size) {
        data = new int[size];
        cout << "Constructor: memory allocated" << endl;
    }

    ~Student() {
        delete[] data;
        cout << "Destructor: memory freed" << endl;
    }
};

int main() {
    {
        Student s1(10);       // constructor called
    }                         // destructor auto-called here (out of scope)

    Student *s2 = new Student(20);   // constructor called
    delete s2;                       // destructor called here
    // If you forget delete -> MEMORY LEAK!

    return 0;
}
```

### Destructor Ordering in Inheritance

- **Constructor**: Base → Derived (top-down)
- **Destructor**: Derived → Base (bottom-up — reverse order)

```cpp
class Animal {
public:
    Animal()  { cout << "Animal Constructor" << endl; }
    ~Animal() { cout << "Animal Destructor" << endl; }
};

class Dog : public Animal {
public:
    Dog()  { cout << "Dog Constructor" << endl; }
    ~Dog() { cout << "Dog Destructor" << endl; }
};

int main() {
    Dog d;
}
// Output:
// Animal Constructor  <- base first
// Dog Constructor     <- then derived
// Dog Destructor      <- derived first on cleanup
// Animal Destructor   <- base last
```

### Virtual Destructor (Critical!)

Without `virtual`, only base destructor is called when deleting via base pointer — **derived resources leak!**

```cpp
class Animal {
public:
    virtual ~Animal() {   // virtual destructor — ESSENTIAL for base classes
        cout << "Animal Destructor" << endl;
    }
};

class Dog : public Animal {
    int *data;
public:
    Dog() { data = new int[100]; }
    ~Dog() {
        delete[] data;
        cout << "Dog Destructor" << endl;
    }
};

int main() {
    Animal *ptr = new Dog();
    delete ptr;
    // Without virtual: ONLY Animal destructor called -> data leaked!
    // With virtual:    Dog destructor first -> Animal destructor (correct!)
    return 0;
}
```

> **Rule:** If a class has virtual functions or is meant as a base class,
> always make its destructor `virtual`.

---
## 15. Encapsulation

**Encapsulation** = bundling data and the methods that operate on it into one unit (class).
Used to hide internal state — leads to **Data Hiding**.

```cpp
class BankAccount {
private:
    double balance;           // hidden — cannot be touched directly

public:
    void deposit(double amount) {
        if (amount > 0) balance += amount;
    }

    void withdraw(double amount) {
        if (amount <= balance) balance -= amount;
        else cout << "Insufficient funds!" << endl;
    }

    double getBalance() { return balance; }   // read-only controlled access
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

**Why encapsulate?**
- Protects data from unauthorized access or misuse
- Allows validation inside setter
- Developer can change internal implementation without affecting users

---

## 16. Abstraction

**Abstraction** = hide complex implementation, show only essential features.

> You drive a car using pedals and steering — you do not need to understand the engine internals.

### Abstraction vs Data Hiding

| Abstraction | Data Hiding |
|---|---|
| Hides complex **implementation** | Hides **data** from outside access |
| Achieved via abstract class / interface | Achieved via `private` / `protected` |
| Hides HOW something works | Protects WHAT the data is |
| Hides complexity from user | Keeps data safe from misuse |
| Developer changes internals without updating interface | Uses getters/setters for controlled access |

### Abstraction Using Abstract Class and Pure Virtual Function

```cpp
#include <iostream>
using namespace std;

class Shape {                       // abstract class — hides HOW area is calculated
public:
    virtual void draw() = 0;        // pure virtual — must override in derived
    virtual double area() = 0;

    void describe() {               // concrete method allowed in abstract class
        cout << "I am a shape" << endl;
    }
};

class Circle : public Shape {
    double radius;
public:
    Circle(double r) { radius = r; }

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
    Rectangle(double l, double w) { length = l; width = w; }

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

## 17. Inheritance

**Inheritance** = child class acquires properties of parent class. IS-A relationship. Promotes code reuse.

| Term | Also Known As |
|---|---|
| Base class | Parent class, Super class |
| Derived class | Child class, Sub class |

### Available vs Accessible

- **Available** — everything from base class exists in derived (including private members)
- **Accessible** — private members exist but CANNOT be used directly in derived
- Analogy: *"Father's bank balance is available to son, but son cannot access it directly."*

```cpp
class Base {
private:
    int x;          // available in Derived but NOT accessible
protected:
    int y;          // accessible in Derived, NOT in main()
public:
    int z;          // accessible everywhere
};

class Derived : public Base {
public:
    void show() {
        // cout << x;   // ERROR: private from Base
        cout << y;      // OK: protected
        cout << z;      // OK: public
    }
};

int main() {
    Derived d;
    // cout << d.y;   // ERROR: protected not accessible in main()
    cout << d.z;      // OK: public
}
```

### Constructor Order in Inheritance

Base class constructor runs **FIRST**, then derived class constructor.
Destructor order is **reversed**: Derived first, then Base.

```cpp
class Animal {
public:
    Animal() { cout << "Animal Constructor" << endl; }
    ~Animal() { cout << "Animal Destructor" << endl; }
};

class Dog : public Animal {
public:
    Dog() { cout << "Dog Constructor" << endl; }
    ~Dog() { cout << "Dog Destructor" << endl; }
};

// Output when Dog d; is created and destroyed:
// Animal Constructor -> Dog Constructor -> Dog Destructor -> Animal Destructor
```

### Mode of Inheritance (Access Control)

| Base Member | public Inheritance | protected Inheritance | private Inheritance |
|---|---|---|---|
| `public` | `public` in derived | `protected` in derived | `private` in derived |
| `protected` | `protected` in derived | `protected` in derived | `private` in derived |
| `private` | Not accessible | Not accessible | Not accessible |

### 1. Single Inheritance
```cpp
class Animal {
public:
    void eat() { cout << "Eating" << endl; }
};

class Dog : public Animal {
public:
    void bark() { cout << "Woof!" << endl; }
};

int main() {
    Dog d;
    d.eat();    // inherited from Animal
    d.bark();   // own method
    return 0;
}
```

### 2. Multilevel Inheritance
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
    p.eat();    // from Animal (2 levels up)
    p.bark();   // from Dog
    p.weep();   // own
    return 0;
}
```

### 3. Multiple Inheritance
```cpp
class Mother {
public:
    void cook() { cout << "Cooking" << endl; }
};

class Father {
public:
    void earn() { cout << "Earning" << endl; }
};

class Child : public Mother, public Father {
public:
    void play() { cout << "Playing" << endl; }
};

int main() {
    Child c;
    c.cook();   // from Mother
    c.earn();   // from Father
    c.play();   // own
    return 0;
}
```

### 4. Hierarchical Inheritance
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

class Bird : public Animal {
public:
    void chirp() { cout << "Tweet!" << endl; }
};
```

### 5. Hybrid Inheritance
Combination of two or more types. Often results in the Diamond Problem.

---

## 18. Polymorphism

**Polymorphism** = "many forms" — same interface, different behavior based on context.

> "A person is a father, a husband, an employee — same person, different roles."

| Type | Also Called | Mechanism | Resolved At |
|---|---|---|---|
| Compile-time | Static / Early binding / **Ad-hoc** | Function overloading, Operator overloading | Compile time |
| Runtime | Dynamic / Late binding | Virtual functions + Inheritance | Runtime |
<img width="937" height="483" alt="image" src="https://github.com/user-attachments/assets/d365fa78-bd36-4828-931a-930f65ff1444" />

> **Ad-hoc polymorphism** = another name for function overloading (same function, different behavior based on argument types).
> **Parametric polymorphism** = templates (generic programming).

### Function Overloading (Compile-time / Ad-hoc)

```cpp
class Calculator {
public:
    int add(int a, int b) {
        return a + b;
    }

    double add(double a, double b) {   // same name, different param types
        return a + b;
    }

    int add(int a, int b, int c) {     // same name, different param count
        return a + b + c;
    }
};

int main() {
    Calculator calc;
    cout << calc.add(2, 3) << endl;         // 5   — int version
    cout << calc.add(2.5, 3.5) << endl;     // 6.0 — double version
    cout << calc.add(1, 2, 3) << endl;      // 6   — three-param version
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
    d1.meters = 100;
    d2.meters = 250;
    d3 = d1 + d2;   // calls operator+
    cout << d3.meters << endl;   // 350
    return 0;
}
```

### Function Overriding (Runtime Polymorphism)

Redefining a base class function in derived class with the **exact same signature**.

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

    a1->sound();   // "Woof!"  — calls Dog version
    a2->sound();   // "Meow!" — calls Cat version
    // Without virtual -> both would call Animal::sound()!

    return 0;
}
```

### Accessing Base Class from Derived (Scope Resolution)

```cpp
class Base {
public:
    void print() { cout << "Base print()" << endl; }
};

class Derived : public Base {
public:
    void print() { cout << "Derived print()" << endl; }
};

int main() {
    Derived d1, d2;
    d1.print();           // "Derived print()"
    d2.Base::print();     // "Base print()" — scope resolution forces base call
    return 0;
}
```
<img width="300" height="500" alt="image" src="https://github.com/user-attachments/assets/f62cd924-4c28-4b35-b234-c3dfea5938f2" />

---

## 19. Virtual Functions

A **virtual function** in the base class is redefined in derived classes.
Declared with `virtual` keyword — enables **dynamic/late binding** via vtable.

### How vtable & vptr Work
- Compiler creates a **vtable** for each class with virtual functions
- Each object gets a hidden **vptr** pointing to its class vtable
- At runtime: vptr is used to look up correct function — this is late binding

### 3 Critical Scenarios

**Scenario 1 — Pure virtual (always correct)**
```cpp
class Hero {
public:
    virtual void fight() = 0;   // pure virtual — no body
};

class Player : public Hero {
public:
    void fight() override {
        cout << "Player is fighting!" << endl;
    }
};

int main() {
    Hero *obj = new Player();
    obj->fight();   // "Player is fighting!" (correct!)
    return 0;
}
```

**Scenario 2 — No virtual (base always called — WRONG)**
```cpp
class Hero {
public:
    void fight() {              // NOT virtual
        cout << "Hero fighting!" << endl;
    }
};

class Player : public Hero {
public:
    void fight() {
        cout << "Player fighting!" << endl;
    }
};

int main() {
    Hero *obj = new Player();
    obj->fight();   // "Hero fighting!" -- base called even though obj is Player!
    return 0;
}
```

**Scenario 3 — Virtual with body (correct late binding)**
```cpp
class Hero {
public:
    virtual void fight() {      // virtual with body
        cout << "Hero fighting!" << endl;
    }
};

class Player : public Hero {
public:
    void fight() override {
        cout << "Player fighting!" << endl;
    }
};

int main() {
    Hero *obj = new Player();
    obj->fight();   // "Player fighting!" (correct!)
    return 0;
}
```

### Rules for Virtual Functions
- Cannot be `static`
- Can be `friend` of another class
- Must have same signature in base and derived
- CAN have **virtual destructor** | CANNOT have virtual constructor
- Slower than normal functions (vtable lookup overhead)

### Early vs Late Binding

| | Early (Static) Binding | Late (Dynamic) Binding |
|---|---|---|
| Resolved at | Compile time | Runtime |
| Used for | Normal functions, overloading | Virtual functions |
| Speed | Faster | Slightly slower (vtable) |
| Also called | Compile-time polymorphism | Runtime polymorphism |

---

## 20. Abstract Class & Pure Virtual Function

### Pure Virtual Function
Function with **no definition** — forces derived class to implement it.
```cpp
virtual void display() = 0;   // pure virtual — no body!
```

### Abstract Class
A class with **at least one pure virtual function**.

- **CANNOT create object** of abstract class directly
- **CAN create pointer/reference** of abstract class
- **CAN** have concrete (non-virtual) functions and constructors
- Derived class **MUST override** all pure virtual functions — else it also becomes abstract

```cpp
class Animal {                    // abstract class
public:
    virtual void sound() = 0;    // pure virtual

    void breathe() {             // concrete method — allowed in abstract class
        cout << "Breathing..." << endl;
    }
};

class Dog : public Animal {
public:
    void sound() override {      // must override, else Dog is also abstract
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
    // Animal a;                 // ERROR: cannot instantiate abstract class
    Animal *ptr1 = new Dog();   // OK: pointer of abstract class IS allowed
    Animal *ptr2 = new Cat();

    ptr1->sound();    // Woof!
    ptr2->sound();    // Meow!
    ptr1->breathe();  // Breathing...

    return 0;
}
```

> **Why can't we create object of abstract class?**
> It has a pure virtual function with no body. The object would be incomplete —
> the compiler can't call a function that doesn't exist. 0 direct instances allowed.

### Interface vs Abstract Class

| | Abstract Class | Interface (C++ convention) |
|---|---|---|
| Pure virtual functions | At least one | ALL functions |
| Concrete methods | Allowed | Not allowed |
| Data members | Allowed | Not allowed |
| Use case | Partial abstraction + shared code | Full abstraction (contract) |

```cpp
// Abstract Class (partial abstraction)
class Vehicle {
public:
    virtual void move() = 0;           // pure virtual — must override
    void refuel() { cout << "Refuelling..." << endl; }  // shared concrete method
};

// Interface (C++ convention — full abstraction)
class IDrivable {
public:
    virtual void accelerate() = 0;
    virtual void brake() = 0;
    virtual void steer() = 0;
    // no data members, no concrete methods
};
```

---

## 21. Diamond Problem & Virtual Inheritance

```
    A
   / \
  B   C     B and C both inherit from A
   \ /
    D       D gets TWO copies of A -> ambiguity!
```

```cpp
class A {
public:
    void show() { cout << "A show()" << endl; }
};

class B : public A { };
class C : public A { };
class D : public B, public C { };

int main() {
    D obj;
    // obj.show();       // ERROR: ambiguous! Which A::show?
    obj.B::show();       // OK: explicitly call B's copy
    obj.C::show();       // OK: explicitly call C's copy
    return 0;
}
```

### Solution: Virtual Inheritance
```cpp
class A {
public:
    void show() { cout << "A show()" << endl; }
};

class B : virtual public A { };   // virtual = share one copy of A
class C : virtual public A { };   // virtual
class D : public B, public C { };

int main() {
    D obj;
    obj.show();    // OK: only ONE copy of A now
    return 0;
}
```

### Why Java Doesn't Have This Problem

Java **does not support multiple class inheritance**. A class can extend only ONE class.
Java uses **interfaces** for multiple inheritance of behavior:

```java
// Java
interface Flyable  { void fly(); }
interface Swimmable { void swim(); }

class Duck implements Flyable, Swimmable {
    public void fly()  { System.out.println("Flying!"); }
    public void swim() { System.out.println("Swimming!"); }
}
```

> **Multiple inheritance of classes not supported in Java** -> use interfaces instead.

---

## 22. Pointers in Inheritance (Upcasting & Downcasting)

```cpp
class A { };
class B : public A { };
class C : public B { };
```

| Expression | Valid? | Rule |
|---|---|---|
| `A *p = new A()` | Yes | Base to base |
| `A *p = new B()` | Yes | **Upcasting** — always safe |
| `A *p = new C()` | Yes | C IS-A B IS-A A |
| `B *p = new C()` | Yes | Upcasting |
| `B *p = new A()` | **No** | Downcasting — not allowed directly |
| `C *p = new A()` | **No** | Not allowed |

- **Upcasting** (derived to base pointer): always safe, implicit
- **Downcasting** (base to derived pointer): requires explicit cast, unsafe
- Base class pointer **can** point to derived object — used to achieve polymorphism

---

## 23. Friend Function & Friend Class

A **friend function** is NOT a member of the class but is allowed to access `private` and `protected` members.

```cpp
class Box {
private:
    int length;
    int width;

public:
    Box(int l, int w) {
        length = l;
        width = w;
    }

    friend int area(Box b);   // declare inside class
};

int area(Box b) {             // define OUTSIDE — no Box:: prefix
    return b.length * b.width;   // access private members!
}

int main() {
    Box box(5, 4);
    cout << area(box) << endl;   // 20
    return 0;
}
```

### Friend Class

```cpp
class Account {
private:
    double balance = 5000;

    friend class Auditor;   // Auditor can access Account's private members
};

class Auditor {
public:
    void checkBalance(Account acc) {
        cout << "Balance: " << acc.balance << endl;   // OK!
    }
};

int main() {
    Account acc;
    Auditor aud;
    aud.checkBalance(acc);    // Balance: 5000
    return 0;
}
```

### Friendship Rules (Critical)

| Rule | Result |
|---|---|
| **Not mutual** | B is friend of A — does NOT mean A is friend of B |
| **Not inherited** | B is friend of A, D inherits A — B is NOT friend of D |
| **Not transitive** | B friend of A, C friend of B — C is NOT friend of A |

> Friendship must always be **explicitly declared** — never automatic.

---

## 24. Exception Handling

**Exception** = a runtime error that disrupts normal program flow.

| Error Type | Detected By | Example |
|---|---|---|
| Syntax Error | Compiler | Missing `;`, typo |
| Logical Error | Debugger | Wrong formula, off-by-one |
| Runtime Error | Exception handling | Division by zero, missing file, bad input |

**Goal:** Don't crash. Give meaningful message. Program continues normally after handling.

```cpp
#include <iostream>
using namespace std;

int divide(int a, int b) {
    if (b == 0) {
        throw "Division by zero!";   // throw — signals exception
    }
    return a / b;
}

int main() {
    try {
        cout << divide(10, 2) << endl;   // 5 — OK
        cout << divide(10, 0) << endl;   // throws!
    }
    catch (const char *msg) {
        cout << "Exception: " << msg << endl;
    }

    cout << "Program continues normally..." << endl;
    return 0;
}
```

### Multiple catch Blocks

```cpp
int main() {
    try {
        int choice = 2;
        if (choice == 1) throw 42;            // throw int
        if (choice == 2) throw "Error!";      // throw string
        if (choice == 3) throw 3.14;          // throw double
    }
    catch (int e)          { cout << "Int exception: " << e << endl; }
    catch (const char *e)  { cout << "String exception: " << e << endl; }
    catch (double e)       { cout << "Double exception: " << e << endl; }
    catch (...)            { cout << "Unknown exception!" << endl; }  // MUST be last!
    return 0;
}
```

### Important Rules
- `catch(...)` — generic catch-all. **Must always be the LAST catch block**
- Catch child exceptions **before** parent (otherwise parent catches everything)
- `throw;` (no value) — rethrows current exception to outer catch
- Throwing from **constructors** is best practice for failed object initialization
- `return` = for returning results | `throw` = for signaling errors

---

## 25. Static Keyword in OOP

### Static Data Member
Belongs to the **class**, not any individual object. ONE copy shared by all objects.

```cpp
class Student {
public:
    int id;
    string name;
    static int count;   // shared across ALL Student objects

    Student(int i, string n) {
        id = i;
        name = n;
        count++;        // increments for every new student
    }
};

int Student::count = 0;   // MUST define outside class

int main() {
    Student s1(1, "Alice");
    Student s2(2, "Bob");
    Student s3(3, "Charlie");

    cout << "Total students: " << Student::count << endl;   // 3
    cout << "Via object: "     << s1.count << endl;         // 3 (same)
    return 0;
}
```

### Static Member Function
Can be called **without creating an object**. No `this` pointer. Can only access static members.

```cpp
class MathUtils {
public:
    static int square(int x) { return x * x; }
    static int cube(int x)   { return x * x * x; }
};

int main() {
    cout << MathUtils::square(5) << endl;   // 25 — no object needed!
    cout << MathUtils::cube(3)   << endl;   // 27
    return 0;
}
```

---

## 26. Singleton Design Pattern

Ensures **only ONE object** of a class is ever created. Global access point.

**Use cases:** Logger, database connection, config manager, game settings.

```cpp
class Logger {
private:
    static Logger *instance;

    Logger() {                               // private constructor
        cout << "Logger created!" << endl;
    }

    Logger(const Logger &) = delete;         // prevent copy
    Logger& operator=(const Logger &) = delete;

public:
    static Logger *getInstance() {
        if (instance == nullptr) {
            instance = new Logger();         // created only once
        }
        return instance;                     // same instance every time
    }

    void log(string msg) {
        cout << "[LOG] " << msg << endl;
    }
};

Logger *Logger::instance = nullptr;

int main() {
    Logger *log1 = Logger::getInstance();
    log1->log("App started");

    Logger *log2 = Logger::getInstance();
    log2->log("User logged in");

    cout << (log1 == log2 ? "Same instance!" : "Different!") << endl;   // Same instance!
    return 0;
}
```

---

## 27. const Keyword

```cpp
// 1. Constant variable
const int MAX = 100;
// MAX = 200;   // ERROR: read-only

// 2. Three types of const pointers
int x = 5, y = 10;

const int *p1 = &x;    // data constant, pointer can move
// *p1 = 20;            // ERROR: data is const
p1 = &y;               // OK: pointer can point elsewhere

int *const p2 = &x;    // pointer constant, data can change
*p2 = 20;              // OK: data can change
// p2 = &y;             // ERROR: pointer is const

const int *const p3 = &x;   // both constant
// *p3 = 20;            // ERROR
// p3 = &y;             // ERROR

// 3. Const member function — cannot modify any data members
class Circle {
    double radius;
public:
    Circle(double r) { radius = r; }
    double getArea() const {         // const function
        // radius = 5;              // ERROR: cannot modify in const function
        return 3.14159 * radius * radius;
    }
};
```

---

## 28. final & enum Keywords

### final (C++11)
```cpp
// 1. Prevent method overriding
class Animal {
public:
    virtual void sound() final {    // no class can override this
        cout << "Animal sound" << endl;
    }
};

// 2. Prevent class from being inherited
class Singleton final {             // no class can inherit from Singleton
};
```

### enum
```cpp
enum Color { RED, GREEN, BLUE };          // RED=0, GREEN=1, BLUE=2
enum Week  { Mon=1, Tue, Wed, Thu, Fri }; // Mon=1, Tue=2 ...

Color c = GREEN;
cout << c << endl;   // 1

Week today = Wed;
cout << today << endl;   // 3

// Scoped enum (C++11) — avoids name conflicts
enum class Direction { NORTH, SOUTH, EAST, WEST };
Direction d = Direction::NORTH;   // must use class name
```

---

## 29. Struct vs Class

| Feature | Struct | Class |
|---|---|---|
| Default access specifier | `public` | `private` |
| Default inheritance | `public` | `private` |
| Can have member functions | Yes (in C++) | Yes |
| Can inherit | Yes (in C++) | Yes |
| Typical use | Simple data holders (POD) | Full OOP with encapsulation |

```cpp
// Struct — use for plain data grouping
struct Point {
    int x;     // public by default
    int y;
};

// Class — use for OOP with encapsulation
class BankAccount {
private:
    double balance;    // private by default
public:
    void deposit(double amount) { balance += amount; }
    double getBalance() { return balance; }
};
```

---

## 30. References vs Pointers

| Feature | Pointer | Reference |
|---|---|---|
| Can be null | Yes (`int* p = nullptr`) | **No — cannot be null** |
| Can be reassigned | Yes — can point to different variable | **No — bound forever to first variable** |
| Dereferencing | Needs `*` operator | **Automatic — no extra operator** |
| Arithmetic | Yes (`p++`, `p+5`) | No arithmetic |
| Memory | Has own address | Alias — same address as original |

```cpp
int x = 10, y = 20;

// Reference
int &r = x;           // r is an alias for x
r = y;                // does NOT rebind r — assigns value of y TO x!
cout << x << endl;    // 20 (x was changed, not r)
// int &r2;           // ERROR: reference must be initialized
// int &r3 = nullptr; // ERROR: reference cannot be null

// Pointer
int *p = &x;
p = &y;         // OK: pointer can switch to point at y
p = nullptr;    // OK: pointer can be null
```

---

## 31. Templates (Generic Programming)

Write code that works with **any data type**. Avoids code duplication.

```cpp
// Function template
template <typename T>
T add(T a, T b) {
    return a + b;
}

int main() {
    cout << add(3, 4) << endl;         // int: 7
    cout << add(3.5, 1.5) << endl;     // double: 5.0
    cout << add(string("Hi "), string("World")) << endl;  // string: Hi World
    return 0;
}
```

```cpp
// Class template
template <typename T>
class Stack {
    T arr[100];
    int top;
public:
    Stack() { top = -1; }

    void push(T val) { arr[++top] = val; }
    T pop()          { return arr[top--]; }
    T peek()         { return arr[top]; }
    bool isEmpty()   { return top == -1; }
};

int main() {
    Stack<int>    intStack;
    Stack<string> strStack;

    intStack.push(10);
    intStack.push(20);
    cout << intStack.pop() << endl;   // 20

    strStack.push("Hello");
    strStack.push("World");
    cout << strStack.pop() << endl;   // World
    return 0;
}
```

---

## 32. Smart Pointers (C++11)

Automatically manage memory — no need to manually call `delete`.

```cpp
#include <memory>

// unique_ptr: exclusive ownership — only ONE pointer can own the object
unique_ptr<int> p1 = make_unique<int>(42);
cout << *p1 << endl;   // 42
// unique_ptr<int> p2 = p1;    // ERROR: cannot copy
unique_ptr<int> p2 = move(p1); // OK: transfer ownership; p1 is now null

// shared_ptr: shared ownership — multiple pointers, ref count tracks owners
shared_ptr<int> sp1 = make_shared<int>(42);
shared_ptr<int> sp2 = sp1;     // both own it
cout << sp1.use_count() << endl;  // 2
sp1.reset();                    // sp1 gives up ownership
cout << sp2.use_count() << endl;  // 1 — sp2 still owns it

// weak_ptr: non-owning reference — does NOT increase ref count
weak_ptr<int> wp = sp2;
cout << sp2.use_count() << endl;  // still 1 — weak_ptr doesnt count
if (auto tmp = wp.lock()) {     // convert to shared_ptr to use safely
    cout << *tmp << endl;       // 42
}
```

| | `unique_ptr` | `shared_ptr` | `weak_ptr` |
|---|---|---|---|
| Owners | One | Many | Zero (non-owning) |
| Ref count | No | Yes | No |
| Copyable | No (move only) | Yes | Yes |
| Use for | Single owner | Multiple owners | Break circular refs |

---

## 33. Scope Resolution Operator `::` — 5 Uses

```cpp
// 1. Define function outside class
class MyClass { void show(); };
void MyClass::show() { cout << "Hello"; }

// 2. Access global variable hidden by local
int x = 10;
void fun() {
    int x = 20;
    cout << x;    // 20 — local
    cout << ::x;  // 10 — global
}

// 3. Access static members
cout << Student::count;

// 4. Resolve ambiguity in multiple inheritance
obj.A::show();   obj.B::show();

// 5. Access nested class
Outer::Inner innerObj;
```

---
