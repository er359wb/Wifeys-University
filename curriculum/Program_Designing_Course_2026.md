# Program Designing Course 2026 (course design project)

Companion to `Program_Designing_Course_2026.docx` (received 2026-12-20). The
committed `.docx` has its author, last-modified-by and WPS custom properties
emptied; the body is unchanged. Two programs, a check with the teacher, and a
written report.

## Part I. Overall requirements

1. Complete **both** programs, show the teacher each program with a correct
   running result, and **answer the questions the teacher asks**.
   - Do not use any statement not introduced in class (e.g. `nullptr`,
     `override`).
   - Run on her own laptop; running on a phone is invalid.
   - Only students who pass the check may submit the report.
2. Book the check in the OOP group **at least 2 days in advance**.
   **Deadline for the check: January 12** (2027-01-12, a Tuesday). Missing the
   booked time means **no second chance**. No checks outside working hours.
3. The class monitor collects all reports (soft and hard copy) and submits
   them **before January 15** (2027-01-15, a Friday).
4. The report has these parts **for each question**:
   - Question
   - Analysis of the method/design
   - Running results that illustrate each function
   - Code segment for each function with necessary explanation
   - What was learned during these two weeks of programming
   - Appendix (complete source code)

   No report means no pass. Cover page: class, name, student ID, submission
   date. Print in black and white, organised and bound.

## Q1: Linked list (polymorphic course transcript)

A registry keeps a transcript per student. Three course types, each with its
own final-grade rule:

| Course type | Grade components | Final grade |
|---|---|---|
| Theory | daily score, final exam score | Daily × 40% + Final × 60% |
| Lab | experiment score, report score | Experiment × 50% + Report × 50% |
| Seminar | participation score, paper score | Participation × 30% + Paper × 70% |

Operations: **add a course, drop a course, display the whole transcript,
compute the credit-weighted GPA.**

Why polymorphism (sheet's argument): without it, three separate lists and
three copies of every operation; adding a new course type would mean changing
the transcript code (Open-Closed Principle). With abstract base `Course` and
virtual functions there is **one singly linked list**, every operation goes
through the base-class interface, and a new type only needs a new derived
class.

Sheet notes: "Function *Clone and destructor* are not required." "Data of
`Node` should be a pointer to the base class so that polymorphism can be
implemented. `Schedule` calls everything through `data->xxx()`."

**Figure 1** (diagram): `Course (abstract class)` with `# id, name, credit`,
`+ calcTotalScore() = 0`, `+ display() = 0`, `+ clone() = 0`,
`+ virtual ~Course()`. Public inheritance (is-a) arrows from
`TheoryCourse` (`- daily, finalScore`), `LabCourse` (`- experiment, report`)
and `SeminarCourse` (`- speech, paper`), each with `+ calcTotalScore()` and
`+ display() / clone()`. Separately, `Node (singly linked list node)` holding
`Course* data; Node* next;`, and `Schedule (student transcript)` with
`head -> Node -> Node -> ...`, linked by "Composition / management". Caption:
"One Course* linked list manages all three course types: runtime polymorphism
via base-class pointers."

### 1. Class definition (as given)

```cpp
#include <iostream>
#include <string>
using namespace std;

// ===== Abstract base class: Course =====
class Course {
protected:
    string id;     // Course ID, basis for ascending sort
    string name;   // Course name
    int credit;    // Credit value, basis for GPA weighting
public:
    Course(const string& i, const string& n, int c);

    virtual double calcTotalScore() const = 0; // Calculate final grade
    virtual void display() const = 0;          // Display course information

    string getId() const;
    int getCredit() const;

    friend ostream& operator<<(ostream& os, const Course& c); // calls display() internally
};

// ===== Derived class: Theory Course =====
class TheoryCourse : public Course {
    double daily;      // Daily score
    double finalScore; // Final exam score
public:
    TheoryCourse(const string& i, const string& n, int c, double d, double f);
    double calcTotalScore() const;
    void display() const;
};

// ===== Derived class: Lab Course =====
class LabCourse : public Course {
    double experiment; // Experiment score
    double report;     // Report score
public:
    LabCourse(const string& i, const string& n, int c, double e, double r);
    double calcTotalScore() const;
    void display() const;
};

// ===== Derived class: Seminar Course =====
class SeminarCourse : public Course {
    double speech; // Participation score
    double paper;  // Paper score
public:
    SeminarCourse(const string& i, const string& n, int c, double s, double p);
    double calcTotalScore() const;
    void display() const;
    SeminarCourse* clone() const;
};

// ===== Singly linked list node =====
struct Node {
    Course* data;
    Node* next;
    Node(Course* d, Node* n = NULL);
    ....
};

// ===== Transcript class =====
class Schedule {
    Node* head;
public:
    Schedule();
    bool addCourse( Course* c);    // Insert in ascending order of course ID
    bool dropCourse( string& id);  // Drop and release
    void showall() ;               // Polymorphic display
    double calcGPA() ;             // Credit-weighted average
};
```

### 2. Member function requirements (as given)

| Function | Requirement |
|---|---|
| `addCourse(Course*)` | Traverse the list, insert the course in the end |
| `dropCourse(string&)` | Find the course by ID, record its predecessor; first delete the `Course*` in the node, then delete the node, decrement count; return false if not found |
| `show()` | Traverse from head to tail and execute `cout << p->data << endl;` for each node, achieving polymorphic display through the friend's virtual call |
| `calcGPA()` | Σ(final grade × credits) / Σcredits, final grade obtained polymorphically via `p->data->calcTotalScore()`; returns 0 for an empty list |

### 3. Main function test requirements

A menu loop with at least:

1. Add a course: enter ID, name, credits and the two scores for a Theory,
   Lab or Seminar course, then insert it with `addCourse()`.
2. Drop a course: enter a course ID and call `dropCourse()`.
3. Display the transcript: call `showAll()` and verify that all three course
   types are output **in ascending order of course ID**.
4. View GPA: call `calcGPA()` and output the credit-weighted result.
5. Exit.

## Q2: Template (`Set<T>`)

Each course has a list of enrolled students with no duplicate IDs. Staff need:

- **Union**: students in Mathematics **or** Computer Science;
- **Intersection**: students in **both**;
- **Difference**: in Mathematics but **not** Computer Science.

Implement a generic `Set<T>` backed by a **dynamic sorted array** with
automatic deduplication; overload operators so `main` can write **`A + B`,
`A * B`, `A - B`**.

### 1. Class definition (as given)

```cpp
template <class T>
class Set {
private:
    T* elements;   // dynamic array, elements kept in ascending order
    int count;     // current number of elements
    int capacity;  // current array capacity

    void ensureCapacity(int minCap);  // expand capacity
    int Search(const T& value) ;      // search: returns index or insertion position

public:
    Set();                             // default constructor
    Set(const T* arr, int n);          // construct from an array, auto-deduplicate
    Set(const Set& other);             // copy constructor
    Set& operator=(const Set& other);  // assignment operator
    ~Set();                            // destructor

    bool insert(const T& value);   // insert an element
    bool remove(const T& value);   // remove an element
    bool contains(const T& value); // check whether an element exists
    int size() const;              // number of elements
    bool empty() const;            // whether the set is empty
    void clear();                  // clear all elements

    Set operator+(const Set& other) ;   // union
    Set operator*(const Set& other) t;  // intersection
    Set operator-(const Set& other);    // difference
    bool operator==(const Set& other) ; // equality

    T operator[](int index) const;      // indexed access

    friend ostream& operator<< <T>(ostream& os, const Set<T>& s);
};
```

### 2. Data members

| Member | Type | Requirement |
|---|---|---|
| `elements` | `T*` | Dynamically allocated array, always **ascending**; allocated by the constructor, freed by the destructor |
| `count` | `int` | Number of elements, initially 0, always `count <= capacity` |
| `capacity` | `int` | Array capacity, **8 by default, doubled on expansion** |

All three **private**; only member functions may touch them.

### 3. Member functions

**3.1 Constructors and destructor**

- `Set()`: allocate an array of capacity 8; `count = 0`, `capacity = 8`.
- `Set(const T* arr, int n)`: initialise as the default constructor, then
  call `insert()` for each of the first `n` elements (dedup and sorting come
  from `insert`).
- `Set(const Set& other)`: allocate `new T[other.capacity]` and copy the
  elements one by one: a **deep copy**, the two sets never share an array.
- `Set& operator=(const Set& other)`: check self-assignment first
  (`if (this == &other) return *this;`), then free the old array and copy
  the elements and capacity from `other`.
- `~Set()`: `delete[] elements`.

**3.2 Private helpers**

- `void ensureCapacity(int minCap)`: if `capacity < minCap`, allocate
  `new T[capacity * 2]` (or `minCap` if doubling is still too small), copy the
  `count` elements, `delete[]` the old array, update pointer and capacity.
- `int binarySearch(const T& value) const`: search over `[0, count)`; return
  the index if found, otherwise the **insertion position** (index of the first
  element greater than `value`), for direct use by `insert()`. Needs `T` to
  support `<` and `==`.

**3.3 Basic operations**

- `bool insert(const T& value)`: call Search; if `i < count && elements[i] == value`
  return false (dedup). Otherwise `ensureCapacity(count + 1)`, shift `[i, count)`
  one place right, write `value`, `count++`, return true.
- `bool remove(const T& value)`: locate by binary search, shift the later
  elements one place left, `count--`, return true; false if not found.
- `bool contains(const T& value) const`: call Search, return whether found.
- `int size() const` / `bool empty() const`: `count` / `count == 0`.
- `void clear()`: set `count = 0`; keep the array for reuse.

**3.4 Operator overloading (core)**

| Operator | Meaning | Notes |
|---|---|---|
| `operator+` | Union | Two-pointer scan `i`, `j` over the two sorted arrays; insert the smaller; equal elements inserted once. O(n+m) |
| `operator*` | Intersection | Two-pointer scan; insert only when equal. O(n+m) |
| `operator-` | Difference | Two-pointer scan; insert only when `A[i] < B[j]` (in A, not in B). O(n+m) |
| `operator==` | Equality | Compare `count`, then element by element; needs `T ==` |
| `operator[]` | Indexed access | Returns `elements[index]` |
| `operator<<` | Output | Friend template; format `{1001, 1003, 1005}`. In-class declaration `friend ostream& operator<< <T>(...)`, with **two forward declarations before the class** |

### 4. Main function test requirements

Build two sets from arrays of student IDs and show union, intersection and
difference. A menu is optional ("enter student ID / display union,
intersection and difference / exit"). Reference `main` (as given):

```cpp
int main()
{
    int math[] = {1001, 1003, 1005, 1007, 1009}; // students enrolled in Mathematics
    int comp[] = {1003, 1004, 1005, 1008};       // students enrolled in Computer Science

    Set<int> A(math, 5); // Mathematics class
    Set<int> B(comp, 4); // Computer Science class

    cout << "Mathematics students: " << A << endl;
    cout << "Computer Science students: " << B << endl;

    cout << "Both courses (intersection): " << (A * B) << endl;  // expected: {1003, 1005}
    cout << "All students (union): " << (A + B) << endl;         // expected: {1001,1003,1004,1005,1007,1008,1009}
    cout << "Mathematics only (difference): " << (A - B) << endl; // expected: {1001, 1007, 1009}

    cout << "Did 1005 enroll in Computer Science? "
         << (B.contains(1005) ? "Yes" : "No") << endl;

    A.insert(1010);
    A.remove(1001);
    cout << "Mathematics class after update: " << A << endl;
    cout << "Total enrollment count: " << (A.size() + B.size()) << endl;

    return 0;
}
```

## Sheet problems (checked by compiling, `g++ -std=c++98 -Wall`)

A private reference solution was built in the session scratchpad to measure
the work and test these points; it is **not committed**, so she can write the
programs herself. It came to 148 non-blank lines for Q1 and 176 for Q2, and
reproduced all three "expected" lines of the Q2 `main`.

Q1:

1. **Where `addCourse` inserts is contradictory.** The class comment says
   "insert in ascending order of course ID"; the table says "insert in the
   end"; test (3) says the display must come out in ascending ID order.
   Inserting at the end only gives ascending order if the user types the IDs
   in order. Ascending insertion satisfies all three statements.
2. **"Decrement count"** in `dropCourse`, but `Schedule` has no `count` member.
3. **Three names for one function:** `showall()` in the class, `show()` in the
   table, `showAll()` in the test list.
4. **`cout << p->data` prints an address, not the course.** `p->data` is a
   `Course*`; the friend `operator<<` takes a `const Course&`. Tested: the
   sheet's line printed `0x564181913340`. It needs `*p->data`.
5. **Destructor.** The sheet says the destructor is not required, but Figure 1
   shows `virtual ~Course()`, and `dropCourse` deletes a derived object through
   a `Course*`. Without a virtual destructor g++ warns: "deleting object of
   abstract class type 'Course' which has non-virtual destructor will cause
   undefined behavior". The figure's `virtual ~Course() {}` (one line) removes it.
6. `SeminarCourse` declares `clone()` although clone is "not required"; a
   declared but never-called, never-defined member links fine.
7. `dropCourse(string& id)` takes a non-const reference, so it cannot be
   called with a literal such as `dropCourse("CS101")`; a `string` variable
   read from `cin` is fine.
8. Head node or not is not stated. The teacher has said this course's linked
   lists are always head-node lists (`Practice_paper_single_choice_photo.md`).

Q2:

1. The helper is `Search` in the class and `binarySearch ... const` in 3.2.
2. `Set operator*(const Set& other) t;` has a stray `t` (will not compile).
3. `contains` is non-const in the class but `const` in 3.3; a `const`
   `contains` can only call `Search` if `Search` is also `const`.
4. `operator=` says "free the old array and copy the elements and capacity";
   a new array of `other.capacity` must be allocated between those steps.
5. The friend `operator<< <T>` needs the two forward declarations
   (`template <class T> class Set;` and the `operator<<` template) before the
   class, as the sheet says.
