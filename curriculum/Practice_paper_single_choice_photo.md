# Previous exam paper, single-choice part (photos of the classroom screen)

Source: four photos in two batches, sent 2026-12-14, taken from the back of the room: a paper is shown on the
projector (a word-processor window). She said it is a **previous exam**. The photos are not committed because
other people are in the frame. The window title and the table of scores at the top are not legible, so nothing is
recorded about which exam this paper comes from. Only the first seven questions have been photographed so far.

## Legible text

Header of the part: **I. Single Choice (2' x 14 = 28')**, so 14 questions of 2 points.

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
8. Starts "Given class A, how many times will the constructor be called when below statement ..." and is cut off.

Questions 9 to 14 are not visible yet.

## Answers, checked by compiling with g++ 13 (the photos carry no answer key)

1. **D.** `Point(Point);` is rejected: `error: invalid constructor; you probably meant 'Point (const Point&)'`.
   A, B and C compile.
2. **C.** `~ClassName(int)` and `~ClassName(ClassName)` fail with `destructors may not have parameters`;
   `void ~ClassName()` fails with `return type specification for destructor invalid`.
3. **B.** (A is wrong: creating with `new` calls the constructor.)
4. **B.** With `public` inheritance a public member of the base stays public and a protected one stays protected.
   With `protected` or `private` inheritance an outside caller cannot reach the base's public members
   (`d.pu = 1;` gives `'int B::pu' is inaccessible within this context`), while the derived class's own member
   functions can still use both. Public inheritance is the only one where `d.pu = 1;` from `main` compiles.
5. **A.** For a `class` the default is private inheritance (checked: `class D : B` makes `d.pu` inaccessible);
   for a `struct` the default is public (checked: `struct D : B` compiles).
6. **B.** Checked by running: `Base ctor, Derived ctor, Derived dtor, Base dtor`.
7. **D (Line B and Line D).** Line A is fine (a `Dog*` value goes into an `Animal*`). Line B fails:
   `error: invalid conversion from 'Animal*' to 'Dog*'` (a base pointer needs a cast to become a derived pointer).
   Line C is fine. Line D fails as read from the photo: `error: conversion from 'Animal*' to non-scalar type
   'Animal' requested`. If line D actually has a star (`Animal* catPtr = ptr;`) it compiles and the answer would
   be B; the photo shows no star and option D pairs the two lines, which fits the reading without a star.

## What this paper tells us about the exam

The topics are the same as the syllabus plus **inheritance types and the `protected` access level**
(questions 4 and 5), which she said her class had not covered when the bank assignment was done. Questions 1 to 3
and 6 are on constructors, destructors and call order, which she traced correctly on 2026-11-18.
