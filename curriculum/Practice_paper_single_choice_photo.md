# Previous exam paper (photos of the classroom screen)

Source: photos sent 2026-12-14 and 2026-12-15, taken from the back of the room while the teacher went through a
**previous exam** on the projector (a word-processor window, page 2 of 7 at the time of the first photos). The photos
are not committed because other people are in the frame. The window title and the score table at the top are
not legible, so nothing is recorded about which exam this paper comes from. The photos cover only part of the paper:
the single-choice part (questions 1 to 14), one "write out the result" program, the start of "IV. Fill in the blanks
of the following programs", one fill-in program, and the teacher's blackboard drawing of a linked list.

## I. Single Choice (2' x 14 = 28')

1. Given class `Point`, which of the following is **not** a correct constructor declaration?
   - A) `Point();`  B) `Point(const Point&);`  C) `Point(double);`  D) `Point(Point);`
2. Which of the following is the correct syntax for declaring a destructor?
   - A) `~ClassName(int);`  B) `void ~ClassName();`  C) `~ClassName();`  D) `~ClassName(ClassName);`
3. When is a destructor automatically called?
   - A) When an object is created using `new`
   - B) When an object goes out of scope or is explicitly deleted
   - C) When a member function of the class is invoked
   - D) When the program starts execution
4. In C++, which type of inheritance allows the derived class to access the public and protected members of
   the base class as public and protected respectively?
   - A) Private inheritance  B) Public inheritance  C) Protected inheritance  D) All of the above
5. In a class hierarchy, what is the default inheritance type in C++ when no access specifier is provided?
   - A) private inheritance  B) public inheritance  C) protected inheritance  D) It depends on the compiler
6. What is the order of constructor and destructor execution when a derived class object is created and destroyed?
   - A) Derived constructor -> Base constructor -> Base destructor -> Derived destructor
   - B) Base constructor -> Derived constructor -> Derived destructor -> Base destructor
   - C) Base constructor -> Derived constructor -> Base destructor -> Derived destructor
   - D) The order depends on how the constructors are defined.
7. Which line of code below will cause a compilation error?
   ```cpp
   class Animal {
   public:
       virtual ~Animal() {}
   };
   class Dog : public Animal {};
   int main() {
       Animal* ptr;
       Dog dog;
       ptr = &dog;              // Line A
       Dog* dogPtr = ptr;       // Line B
       Dog* dogPtr2 = &dog;     // Line C
       Animal catPtr = ptr;}    // Line D   (as read from the photo: no `*` after `Animal`)
   ```
   - A) Line A  B) Line B  C) Line C  D) Line B & Line D

   An earlier photo (14:40) shows a different version of this question on the screen, which the teacher edited:
   `class Animal { public: virtual void f()=0; //pure virtual   ~Animal() { cout<<2; } };`
   `class Dog : public Animal { public: ~Dog(){ cout<<1; } };` and `int main() { Dog ptr; // delete ptr; }`.
8. Given class `A`, how many times will the constructor be called when below statement is executed?
   `A *array=new A(6);`
   - A) 0  B) 1  C) 2  D) unknown
9. When overloading the `<<` operator for output, what should be the return type and parameters?
   - A) `ostream& operator<<(ostream&, const MyClass&);`
   - B) `void operator<<(ostream, MyClass&);`
   - C) `MyClass& operator<<(ostream, MyClass&);`
   - D) `bool operator<<(const MyClass&);`
10. Given class `Complex`, which of the following is the **correct** prototype? (The word `operator` is missing from
    every option on the screen, as printed.)
    - A) `void Complex::Complex>(Complex&);`
    - B) `Complex Complex::Complex!(Complex&);`
    - C) `Complex Complex::Complex*(Complex&);`
    - D) `Complex Complex::Complex==();`
11. Given statements: `Myclass a;` which of following is a possible **correct** statement interpretation of statement `a++;`?
    - A) `a.operator++(1);`  B) `operator++(a);`  C) `operator++(1);`  D) `a.operator++(a);`
    (In one photo option A is highlighted, which probably marks the teacher's answer.)
12. What happens if you try to create an object of an abstract class?
    - A) The object is created but cannot be used  B) A compilation error occurs
    - C) A runtime exception  D) Only the base class portion of the object is created
13. What is the **correct** syntax to define a function template that returns the maximum of two values?
    - A) `template <class T> T max(T a, T b) { return (a > b) ? a : b; }`
    - B) `template <typename T> max(T a, T b) { if(a > b) return a; else return b; }`
    - C) `T template <typename T> max(T a, T b) { return a > b ? a : b; }`
    - D) `function template <T> T max(T a, T b) { return (a > b) ? a : b; }`
14. Consider this class template. Which instantiation is **invalid**?
    `template<typename T, int Size> class Array { T elements[Size]; public: // ... methods };`
    The options are cut off at the bottom of every photo.

## A write-out-the-result program (number 3 of its part)

```cpp
#include <iostream>
using namespace std;
template <typename T>
T process(T a, T b) {
        return a / b + a - b;
}
 double process(double a, double b) {
        return a / b + a + b;
}
 int main() {
        cout << process(5, 2) << endl;
        cout << process(5.2, 2.6) << endl;
        cout << process<int>(5, 2.5) << endl;
        return 0;
 }
```

It is followed directly by the heading **"IV. Fill in the blanks of the following programs"**.

## IV. Fill in the blanks (the `Fraction` program, blanks 8 to 15 as numbered on the paper)

Blanks 1 to 7 (a linked list; the teacher's drawing is below) are not in the photos.

```cpp
#include <iostream>
#include <cmath>
using namespace std;
class Fraction {
      (8) ;
    int denominator;
public:
    Fraction(int num = 0, int den = 1);
      (9) ;
    bool operator<(const Fraction& other) const;
      (10) ;
    Fraction& operator++();       // Prefix ++
};
int main() {
    Fraction f1(1, 2);
    cin>>f2;
    cout << f1 << " < " << f2 << " : " << (f1 < f2) << endl;
    cout << "++f1 = " << ++f1 << endl;
    return 0;
}
Fraction& Fraction::operator++() {   // Prefix ++
    numerator+=denominator;
        (11)  ;
}
Fraction::Fraction(int num, int den) {
    numerator = num, denominator = den;
}
   (12)   { Fraction::Fraction(const const Fraction& other )     <- as printed, garbled
    numerator = other.numerator, denominator = other.denominator;
}
istream& operator>>(istream& is, Fraction& frac) {
    is >> frac.numerator;
    do
        is >> frac.denominator;
    while ( (13) );
       (14)   ;
}
bool Fraction::operator<(const Fraction& other)   (15)   {
    return numerator / (double)denominator - other.numerator / (double)other.denominator<0?1:0;
}
```

As printed, `main` declares only `Fraction f1(1, 2);` and then reads `f2` (no declaration of `f2` is visible) and uses
`cout << f1`, but no `operator<<` definition is visible in the photographed part.

## Blackboard drawing (linked list)

Top row: an arrow labelled `head` pointing at a node whose data part is hatched, labelled **Head Node**; its
pointer part leads to a node holding `d1` labelled **first Node**, with a pointer `p` drawn pointing at it; that node
leads to a node holding `d2` with a `^` (null) in its pointer part. Below: the word `Other` and a ringed second list
drawn the same way (a hatched head node, then a node, then `...`), which reads as another list of the same shape
(for example the one a copy constructor would copy from). The teacher is shown pointing at the second node
in the later photo; what she said is not recorded.

## Answers, checked by compiling with g++ 13 (the photos carry no answer key)

1. **D.** `Point(Point);` is rejected: `error: invalid constructor; you probably meant 'Point (const Point&)'`.
2. **C.** `~ClassName(int)` and `~ClassName(ClassName)` fail with `destructors may not have parameters`;
   `void ~ClassName()` fails with `return type specification for destructor invalid`.
3. **B.**
4. **B.** With `public` inheritance a public member of the base stays public and a protected one stays protected.
   With `protected` or `private` inheritance an outside caller cannot reach the base's public members.
5. **A.** For a `class` the default is private inheritance (checked: `class D : B` makes `d.pu` inaccessible);
   for a `struct` the default is public (checked).
6. **B.** Checked by running: `Base ctor, Derived ctor, Derived dtor, Base dtor`.
7. **D (Line B and Line D).** Line B: `error: invalid conversion from 'Animal*' to 'Dog*'`. Line D, as read:
   `error: conversion from 'Animal*' to non-scalar type 'Animal' requested`. If line D has a star it compiles and the
   answer would be B; the photo shows no star and option D pairs the two lines. The earlier version of the question
   (`Dog` does not define the pure virtual `f()`): `Dog ptr;` fails with `cannot declare variable 'ptr' to be of
   abstract type 'Dog'`.
8. **B (1).** `new A(6)` creates **one** object and passes 6 to its constructor (checked: one `ctor(6)`). `new A[6]`
   would call the default constructor six times (checked).
9. **A.** `ostream&` return so that calls chain, `ostream&` and `const MyClass&` parameters, written as a non-member.
10. **C**, on the reading that the missing word is `operator`: a binary `*` as a member takes one parameter and
    returns a `Complex`. B (`!` with a parameter) fails: `'operator!' must have no arguments`. D (`==` with no
    parameter) fails: `must have exactly one argument`. A also compiles (`void` return for `>` is legal but unusual),
    so C is the intended one and the question is loose.
11. **A.** `a++` is `a.operator++(int)`; the `int` argument is a dummy (checked: `a++`, `a.operator++(1)` and
    `a.operator++(0)` all call the postfix version).
12. **B.** Creating an abstract-class object is a compile error.
13. **A.** B has no return type (`ISO C++ forbids declaration of 'max2' with no type`), C starts with `T template`,
    D uses `function template`. `class` and `typename` are interchangeable in `template <...>`.
14. Not answerable from the photos.

**Write-out program `process`:** the output is `5`, `9.8`, `5`. `process(5, 2)` picks the **template** with
`T = int` (exact match): 5/2 + 5 - 2 = 2 + 3 = 5. `process(5.2, 2.6)` fits the template and the ordinary
`double` function equally well, and the **ordinary function wins**: 5.2/2.6 + 5.2 + 2.6 = 9.8.
`process<int>(5, 2.5)` forces the template with `T = int`: 2.5 becomes 2, so 5/2 + 5 - 2 = 5.

**Fill-in `Fraction`**, best reading of the blanks: (8) `int numerator`; (9) the copy constructor declaration
`Fraction(const Fraction& other)`; (10) a friend declaration, `friend istream& operator>>(istream&, Fraction&)` (the
`>>` below reads private fields), and `<<` needs one too since `main` uses `cout << f1`; (11) `return *this`;
(12) `Fraction::Fraction(const Fraction& other)`; (13) `frac.denominator == 0` (read again while the denominator is
zero); (14) `return is`; (15) `const` (the declaration is `const`, so the definition must be too). The photos do not
show which of `<<` and `>>` the (10) blank is meant for; both friend declarations are needed for the program to compile.

## What the paper tells us

Same four-part format as `Mid.md`. New topics compared with the single-choice page of the first batch: `new A(6)`
versus `new A[6]`, the return type and parameters of `operator<<`, the member prototypes of unary and binary
operators, the dummy `int` of postfix `++`, abstract classes, function-template syntax, and function templates
overloaded with an ordinary function (which one is chosen). A class template with a non-type parameter
(`template<typename T, int Size>`) is also there (question 14).

## What the teacher said while going through this paper

Source: a text summary of a one-hour class recording (14 December), pasted by the student. It is a machine summary
with translated parts, so wording is approximate; only the exam-relevant points are kept here, and none of the
chat about other subjects. These are the teacher's remarks, not checked answers; each was also compiled above.

- **Question 1:** which constructor is called depends on the arguments (no argument calls the default constructor;
  a double calls the double one; `c = a` style initialisation needs a copy constructor).
- **Destructors:** a destructor is called for an object made with `new` only when it is `delete`d, and for an
  ordinary object when it goes out of scope. "This is important for the write-out-the-result questions", and
  "if I define a destructor, please notice it; it is always ignored when you trace the program".
- **Access:** `protected` is private for outside code but public for derived classes. Private inheritance makes
  everything inherited private whatever its label; with no specifier a `class` inherits privately.
- **Order:** base constructor, then derived constructor; destruction is the reverse. **If the class has object members,
  they are built before the class's own constructor body**: the base's object members, then the base constructor,
  then the derived class's object members, then the derived constructor. Destruction is exactly reversed.
- **Virtual destructor:** with `Animal* ptr = new Dog; delete ptr;` and constructors printing 2 (Animal) and 1 (Dog),
  destructors printing 2 and 1: without `virtual` on the base destructor the output is `2 1 2`; with `virtual` it is
  `2 1 1 2`.
- **Pure virtual and abstract classes:** only a virtual function can be `= 0`; a class with one cannot be instantiated;
  a derived class inherits the pure virtual function and is abstract too unless it implements it. Only constructors
  and destructors are not inherited.
- **Compile error versus runtime exception:** a compilation error stops at compile; a runtime exception happens
  when the program that compiled runs.
- **Templates:** option B of the template question has no return type; the first line is `template <class T>`.
  **The last programming question of the final is about a class template; "at least write one statement and you
  get 1 point"** (the first line `template <class T>`).
- **Fraction blanks:** the constructor body `numerator = num; denominator = den;` (a denominator check was suggested),
  `friend istream& operator>>(istream&, Fraction&)` is not const because it assigns into the object, while `<<` takes
  `const Fraction&`; prefix `++` returns `*this`; postfix `++` takes an unnamed `int`, saves `Fraction temp = *this;`,
  increments and returns `temp`; the copy constructor `Fraction(const Fraction& other)`; the input operator uses a
  do-while that re-reads the denominator `while (f.denominator == 0)`.
- **Linked list:** "in the final exam the linked list is always a list with a head node": `head` points to the head
  node and `head->getNext()` is the first node. For inserting into a sorted list: `p = head->getNext();`, loop
  `while (p != NULL && p->getData() < d) { q = p; p = p->getNext(); }`, then create `new Node(d)` and link it
  between `q` and `p`. ("q" starts at the head node, which the summary does not state.)
- The teacher also said that if the problems covered that day are done, the exam will be fine.
