# Mid-Term Quiz (2026-11-17)

Source: `Mid.pdf`, sent 2026-12-14 as the paper from the previous exam. The copy kept in this repo was
re-rendered to drop the file's metadata. The "Name" and "StudentID" lines on the paper are blank. This is the
**format** the teacher uses: choices, "write out the running result", "fill in the blank", "programming".

## I. Choices

1. Given the class `Circle`, which of the following is a valid copy constructor declaration?
   A) `Circle(Circle);`  B) `Circle(const Circle*);`  C) `Circle(const Circle&);`  D) `Circle(Circle&, int);`
2. For a derived class `Derived` that publicly inherits from `Base`, which of the following constructor
   initialization list formats is correct?
   - A) `Derived(int x) : x(x), Base(x) {}`
   - B) `Derived(int x) : Base(x) {}`
   - C) `Derived(int x) { Base(x); }`
   - D) `Derived(int x) : Base::Base(x) {}`
3. How many times is the constructor of class `B` called when executing the statement `B arr[3] ;`?
   A) 1  B) 2  C) 3  D) 0
4. When overloading the prefix increment operator (`++`) as a member function of a class, which is the correct prototype?
   A) `MyClass* operator++();`  B) `MyClass& operator++();`  C) `MyClass operator++(int);`  D) `MyClass& operator++(int);`
5. Which of the following is the correct prototype for overloading the binary operator `+` as a non-member function
   for class `Vector`?
   - A) `Vector operator+(const Vector&, const Vector&);`
   - B) `Vector* operator+(Vector , Vector);`
   - C) `void operator+(const Vector&, const Vector&);`
   - D) `Vector operator+(Vector& a);`

## II. Write out the running result

**1.** `Robot` with `id`, `battery`; constructor `Robot(int i = 0)` sets `id = i; battery = 100;` and prints
`Robot <id> activated.`; `work()` does `battery -= 10;` and prints `Robot <id> working, battery left: <battery>%`;
destructor prints `Robot <id> deactivated.`. `main`: `Robot r1; r1.work(); return 0;`

**2.** `Battery` (field `level`; constructor `Battery(int l = 100) : level(l)` prints `Battery created with level <level>%`;
`display() const` prints `Battery level: <level>%` with no newline; destructor prints `Battery destroyed.`) and `Robot`
with fields `int id; Battery battery;  // object member`, constructor
`Robot(int i, int initialLevel) : id(i), battery(initialLevel)` printing `Robot <id> activated.`, `work()` printing
`Robot <id> is working.` then `battery.display();` then a newline, destructor printing `Robot <id> deactivated.`.
`main`: `Robot r(1, 80); r.work(); return 0;`

**3.** `Machine` (field `id`; constructor prints `Machine <id> constructor`; `getId() const`; destructor prints
`Machine <id> destructor`) and `Robot : public Machine` (field `string name`; constructor
`Robot(int i, string n) : Machine(i)` sets `name = n;` and prints `Robot <name> constructor`; `show() const` prints
`Robot <name>, Machine id = <getId()>`; destructor prints `Robot <name> destructor`). `main` prints
`===== Create Robot object =====`, creates `Robot r(101, "R2D2");`, calls `r.show();`, prints
`\n===== Object will be destroyed =====`, returns 0.

## III. Fill in the blank

**1.** Given `class Node { int data; Node *next; public: Node(int d, Node *p=NULL){ data=d; next=p; } void setdata(int d); void setnext(Node *p); int getdata(); Node* getnext(); };`
and a class `linkedlist` with private `Node *head;`, complete:

```cpp
linkedlist(int d) {          // head node plus first node holding d
     head = new Node(0);
     Node *p = new Node(d);
     head->setnext(p);
}
bool remove(int d) {          // remove the first node with value d
     Node *prev = head;
     Node *curr =   (1)   ;
     while (curr != NULL &&   (2)   ){
           prev = curr;
           curr =   (3)   ;
     }
     if (curr == NULL) return false;
     prev->setnext(   (4)   );
     delete curr;
     return true;
}
bool isSorted() const {        // non-decreasing order?
     if (head->getnext() == NULL) return true;
     Node *p =   (5)   ;
     while (   (6)   ){
           if (p->getdata() > p->getnext()->getdata()) return false;
           p =   (7)   ;
     }
     return true;
}
```

**2.** Class `Book` (blanks 8 to 15):

```cpp
class Book {
      (8) ;      //total pages & pages read so far
public:
      Book(int read = 0, int total = 1);
            (9)    ;
            (10) ;
      friend ostream& operator<<(ostream&, const Book&);
  };
         (11) {
            pagesRead--;
                (12)        ;
    }
              (13)                {
      os << b.pagesRead << "/" << b.totalPages;
      return os;
}
int main() {
      Book b1(50, 100);
      Book b2;
      cout << b1 << " < " << b2 << " : " << (b1 < b2) << endl;
      cout << "--b1 = " << --b1 << endl;
      return 0;
}
Book::Book(              (14)       ){
      pagesRead = read, totalPages = total;
}
bool Book::operator<(const Book& other) const {
      return         (15)       < other.pagesRead / (double)other.totalPages;
}
```

## IV. Programming

Given class `account` is defined to represent information of a person's bank account:
`class account{ int accountnumber; double balance; string name; public: ... };`
Complete the program according to the following requirements:
- Constructor is needed when an account is created;
- Show the information of a person's account;
- Overload `+` to combine two bank accounts of the same person: add the two balances, keep the account number and
  name of the left-hand account, and return the combined account by value.

## Answers and outputs, checked by compiling with g++ 13 (the file carries no answer key)

**I.** 1 **C** (`Circle(Circle);` is rejected: `invalid constructor; you probably meant 'Circle (const Circle&)'`;
`Circle(Circle&, int)` is not a copy constructor because its second parameter has no default). 2 **B** (C fails:
`no matching function for call to 'Base::Base()'`; A compiles but g++ warns `will be initialized after` when the
list order differs from the declaration order; D is accepted by g++ 13, but B is the standard form the question wants).
3 **C** (checked: prints `B B B`). 4 **B**. 5 **A** (the other three are not binary non-member forms: B returns a
pointer and takes by value, C returns `void`, D takes one parameter).

**II.**
1. `Robot 0 activated.` / `Robot 0 working, battery left: 90%` / `Robot 0 deactivated.`
2. `Battery created with level 80%` / `Robot 1 activated.` / `Robot 1 is working.` / `Battery level: 80%` /
   `Robot 1 deactivated.` / `Battery destroyed.`  (the object member is built before the owner and destroyed after it)
3. `===== Create Robot object =====` / `Machine 101 constructor` / `Robot R2D2 constructor` /
   `Robot R2D2, Machine id = 101` / (empty line) / `===== Object will be destroyed =====` /
   `Robot R2D2 destructor` / `Machine 101 destructor`

**III.** 1: (1) `head->getnext()`  (2) `curr->getdata() != d`  (3) `curr->getnext()`  (4) `curr->getnext()`
(5) `head->getnext()`  (6) `p->getnext() != NULL`  (7) `p->getnext()`. Checked with a small list built with a test
helper: sorted list gives 1, `remove(3)` gives 1, `remove(9)` gives 0, then an unsorted list gives 0. (The quiz's
`linkedlist` has no destructor, so a leak checker reports the nodes as leaked; that is the quiz's omission, not a
wrong blank.)
2: (8) `int pagesRead, totalPages`  (9) `bool operator<(const Book& other) const`  (10) `Book& operator--()`
(11) `Book& Book::operator--()`  (12) `return *this`  (13) `ostream& operator<<(ostream& os, const Book& b)`
(14) `int read, int total` (the defaults `= 0` and `= 1` are in the class declaration only; repeating them here is an
error)  (15) `pagesRead / (double)totalPages`. Output: `50/100 < 0/1 : 0` and `--b1 = 49/100`.

**IV.** One program that meets the requirements (the sheet does not fix the output format of "show the information"):

```cpp
class account{
     int accountnumber;
     double balance;
     string name;
     public:
     account(int no = 0, double b = 0, string n = "") { accountnumber = no; balance = b; name = n; }
     void display() const { cout << accountnumber << " " << name << " " << balance << endl; }
     account operator+(const account& other) const {
         return account(accountnumber, balance + other.balance, name);
     }
};
```
With `account a(1001, 500, "Ann"), b(1002, 250, "Ann"); account c = a + b; c.display();` it prints `1001 Ann 750`.

## What the paper tells us

Topics: copy constructor, derived-class constructor list, arrays of objects, prefix `++`, non-member `+`,
tracing with constructors and destructors, object members and inheritance, the linked list with a head node
(`remove`, `isSorted`), `operator<`, prefix `--`, `friend operator<<`, and writing a small class with a constructor,
`display` and `operator+`. No `template`, `virtual` or `protected` question appears on this page.
