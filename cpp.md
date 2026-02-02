# A Whirlwind Tour of C++

**Author:** Elizabeth Dinella  
**Editor:** Josh Hanson  

C++ was originally created in the 1980s as an extension of the C language to add support for classes. Since its inception, C++ has grown enormously to include a host of features such as exception handling, templates, an expansion of library functions, stronger type checking, inheritance, and other object-oriented concepts. This article will serve as a primer for C++ in this course as well as a source of resources for a more complete documentation.

This article is organized into three parts: **Classes & Objects**, **General Use C++**, and **C++ for LLVM**. **Classes & Objects** will cover classes in C++, access modifiers, and object-oriented concepts such as single and multiple inheritance, and polymorphism. **C++ for LLVM** will serve as an introduction to the LLVM API which will be heavily used in the assignments for this course. Conversely, **General Use C++** will detail features that are not specific to the LLVM API, but will likely be frequently used in the assignments for this course.

You are encouraged to try out different C++ features in this Online C++ IDE as you read through the rest of this article.

---

## Part 1: Classes & Objects

Classes are an expanded concept of data structures: like data structures, they can contain data members, but they can also contain functions as members. An object is an instantiation of a class. In terms of variables, a class would be the type, and an object would be the variable.

Readers that are familiar with other languages such as Java are presumably familiar with many of the object-oriented concepts discussed in this section. Nevertheless, there are some notable features that may be new to readers such as multiple inheritance, compilation, destructors, and manual object management.

---

### C++ Class Syntax

Class implementation is usually split between two files: a header and an implementation file. The header file typically contains the class declaration including list of member variables and member function headers. A function header includes the name of the function and tells the compiler what type of data it expects to receive and what type of data it will return. The function body with the actual instructions to execute when called are written in the implementation file. The header and implementation files typically share the same name and end in “.h” and “.cpp” respectively.

Here is an example of a Time class split between a header and implementation file. In this example, notice that the header file is referenced in the implementation file using:

```cpp
#include "Time.h"
```

This line tells the C++ compiler to use in Time.cpp the function and class declarations written inside of Time.h.

Suppose that we additionally include a file that itself also includes Time.h. Now, we have multiple definitions of the members and functions defined in Time.h. In order to prevent this, C++ has a mechanism to prevent headers from being compiled more than once. These mechanisms, called **include guards**, are illustrated in the following lines in Time.h:

```cpp
#ifndef TIME_H
#define TIME_H
...
#endif
```

These lines tell the compiler to compile the Time.h functions only if they have not been compiled yet, to prevent double declaration.

---

### C++ Scope Resolution Operator

To access a member function, member variable, or member class, you can use the double colon (`::`) operator. Examples include `ClassName::functionName`, `ClassName::variableName`, `namespace::ClassName`, or `EnumName::Member`.

Within class scope, the member functions and variables are accessible without explicit scope resolution; but note that in implementation files, the scope resolution operator must be used when defining functions that are declared in the header file.

---

### Class Compilation

The compilation of a C++ program consists of two stages: **compilation** and **linking**.

- Compilation includes preprocessing (macro and include expansion), transforming the program into an intermediate language such as LLVM IR, optimizing the intermediate program, and generating object code such as x86 assembly.
- Linking puts together one or many object code files into an executable program. In this stage, the compiler matches function calls with their definitions and ensures that each function that is called has exactly one definition.

Linking is a common source of errors for users that are new to C++ classes.

---

### Access Specifiers

Access specifiers identify access rights for the members they are applied to. Access can be either **private**, **public**, or **protected**.

By default, a class has private access to all of its members. This means that members of the class are only accessible from within members of the same class.

Conversely:

- A public member variable is accessible from everywhere that the object is visible.
- A protected member variable is accessible from members of the same class and members of its child classes.

These rules change slightly when the `friend` keyword is introduced. This feature will be detailed in the Friendship section below.

---

### Constructors and Destructors

Each class has a specific constructor function that is called each time a new object of the class is created. The constructor has the same name as the class and is typically used to initialize member variables and/or perform some setup.

The **default constructor** is a special constructor that is called when an object of the class is declared but is not initialized with any arguments.

```cpp
Rectangle r1; // ok, default constructor called
Rectangle r2(); // oops, default constructor NOT called
```

The default constructor is called for `r1`. Note that `r1` is not even constructed with an empty set of parentheses. This is because the empty set of parentheses make `r2` a function declaration instead of an object declaration: it is a function that takes no arguments and returns a value of type `Rectangle`.

Another special constructor type is the **copy constructor**. This is executed when an object of the same type is passed to the constructor. By default, it performs a shallow copy of all member variables.

If a different semantics is preferred, the developer can write their own copy constructor with the signature:

```cpp
Rectangle::Rectangle(const Rectangle& x)
```

Likewise, the destructor function is called each time an object of the class is destroyed. It has the same name as the class (and the constructor), but is preceded with the tilde sign (`~`). It is typically used to perform some cleanup of heap allocated memory.

Constructors can use initialization lists to avoid wasteful double-construction:

```cpp
Rectangle::Rectangle(int x, int y) : width(x), height(y) { }
```

---

### `this` keyword

The keyword `this` represents a pointer to the object whose member function is being executed. It is used within a class’s member function to refer to the object itself.

---

### Static members

A static member of a class is a variable that is shared between all objects of the class. Likewise, a static member function is not associated with any specific object.

```cpp
ClassName::staticMemberVariable
```

---

### Friendship

The `friend` keyword defines access relationships between functions and classes.

---

### Inheritance

Inheritance creates an is-a relationship between the derived and base class.

```cpp
class Rectangle: public Shape { ... }
```

---

### Multiple Inheritance and Virtualism

Unlike Java, C++ supports multiple inheritance.

Virtual inheritance can solve the “Diamond Problem”:

```cpp
Class B : public virtual A { }
Class C : public virtual A { }
```

---

### Polymorphism

A pointer to a derived class is type-compatible with a pointer of the base class.

---

## Part 2: General C++

### Templates

Templates provide a way to write programs that are generic or independent of any particular type.

```cpp
template <typename T>
void Swap(T& n1, T& n2) {
    T temp;
    temp = n1;
    n1 = n2;
    n2 = temp;
}
```

---

### C++ Type Checking

In C++, an enum defines an actual type.

```cpp
enum direction { North, South, West, East };
direction myDir = 3;
```

---

### Command Line Arguments

```cpp
int main(int argc, char* argv[]) {
    if (std::string(argv[1]) == std::string("blue")) {
        std::cout << "my favorite color is blue too!" << std::endl;
    }
}
```

---

### References and Pointers

Pointer member access:

```cpp
ptr->member
```

---

### Const

`const` variables cannot be modified.

---

### Local type inference

Use `auto` to infer types locally.

---

### For-each loops

```cpp
for (T element : collection) {
    ...
}
```

---

### `new` and `delete` keywords

```cpp
int* foo = new int;
delete foo;

int* baz = new int[100];
delete [] baz;
```

---

## C++ Standard Library

Highlights: **iterators**, **strings**, **I/O streams**, and **data structures**.

---

### Iterators

```cpp
for (j = 0; j < 4; ++j) {
    cout << v[j] << " ";
}

for (i = v.begin(); i != v.end(); ++i) {
    cout << *i << " ";
}
```

---

### Strings

C++ strings simplify character array manipulation compared to C.

---

### I/O Streams

```cpp
#include <iostream>
#include <fstream>

int main() {
    std::cout << "Hello World!" << std::endl;

    std::ofstream myfile;
    myfile.open("out.txt");
    myfile << "Hello File!" << std::endl;
    myfile.close();
}
```

LLVM forbids IOStreams; use `raw_ostream` instead (see below).

---

### Smart Pointers

Main types:

- `std::unique_ptr`
- `std::shared_ptr`
- `std::weak_ptr`

---

## Part 3: C++ for LLVM

### LLVM data structures

LLVM provides fast specialized structures:

- `SmallVector`
- `DenseMap`
- `StringMap`
- `SmallSet`

---

### `raw_ostream`

LLVM alternative to iostream:

```cpp
int main() {
    outs() << "Hello World!\n";
}
```

---

### Dynamic Casting

Use LLVM's `dyn_cast`:

```cpp
if (auto *AI = dyn_cast<AllocationInst>(Val)) {
    // ...
}
```

Note: use `dyn_cast`, not C++ `dynamic_cast`.

---

## Acknowledgements

We thank Kihong Heo, Greg Kofman, and Pardis Pashakhanloo for suggestions to improve this article.
