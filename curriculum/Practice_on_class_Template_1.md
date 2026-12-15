# Practice on class Template (a `vector` class template)

Source: `Practice_on_class_Template_1.docx`, sent 2026-12-15 (the file's author fields and its WPS custom-properties
part were removed in the committed copy). It is the practice sheet for the **class template** question that the teacher
said ends the final exam.

## Text of the sheet

Heading: *Practice on class Template*, then **VECTOR**.

A background text: in C++ a vector is a dynamic array that can change size at runtime and belongs to the STL; it manages
its storage itself, can hold elements of any type that supports copying or moving, grows with `push_back()`, takes an
element at a given position with `insert()`, removes with `erase()` and `pop_back()`, is read with `operator[]` or the
bounds-checked `at()`, reports `size()` and `capacity()`, and can be asked for room with `reserve()`.

"Class template shown below is to define a simple vector class template, it provides member functions to access elements,
add or remove elements, and perform various other operations."

```cpp
#include <iostream>
using namespace std;
template<typename T>
class vector{
T *p;
int length;
public:
vector(int n,T a);  //  n elements, value a
T& operator[](int);
int length();
~vector(); 
void push_back(T a);
void pop_back();
T back();             //return the last element 
void clear();
void insert(int n ,T a);   //  insert a at index n
void insert(int n ,int m,T a); //insert  m as at index n  
void operator<<(ostream&o, vector v);
};
int main(){
vector<int> v(5,6);   //v:   6 6 6 6 6    length is 5 
v.push_back(8);     // v:   6 6 6 6 6 8   length is 6
v.insert(3,5)        //v:   6 6 6 5 6 6 8
v.insert(2,2,100);    //v:    6 6 100 100 6 5 6 6 8
v.pop_back();
cout<<v;            //display: 6 6 100 100 6 5 6 6 
cout<<v.back();     // display:6
cout<<v.length();   // display :8
    v.clear();   
    cout<<v;           //display: empty  ,length=0
}
```

The task is to define the members so that `main` produces what its comments say.

## Flagged after compiling with g++ 13

1. **The declaration as printed does not compile.** `int length;` (the data member) and `int length();` (the member
   function) have the same name: `error: 'int vector<T>::length()' conflicts with a previous declaration`. One of them
   has to be renamed (the data member to `len`, say).
2. `void operator<<(ostream&o, vector v);` as a **member** fails: `must have exactly one argument`. A `<<` for output is a
   friend (or non-member) taking `ostream&` and `const vector&` and returning `ostream&`.
3. `v.insert(3,5)` lacks its `;`.
4. The sheet gives no copy constructor or `operator=`, but a class that owns memory with `new` needs both (the compiler's
   copy would share the array and free it twice).
5. `insert(int n, int m, T a)` is described as "insert m as at index n": it inserts `m` copies of `a` at index `n`. With the
   numbers in `main` that reading gives the values shown in the comments (checked below).
6. For `clear()` the last comment says `empty ,length=0`; it is not stated whether `<<` prints both words or only `empty`.
   The reference below prints `empty`.
7. The class is named `vector`, the same name as `std::vector`; with `using namespace std;` and only `<iostream>`
   included it compiles with g++ 13, but with `<vector>` included it would clash.

## A reference solution (tutor-written, compiled and run)

Run with `main` of the sheet (plus output lines), it gives exactly the values in the sheet's comments: `6 6 6 6 6`,
`6 6 6 6 6 8`, `6 6 6 5 6 6 8`, `6 6 100 100 6 5 6 6 8`, then after `pop_back` `6 6 100 100 6 5 6 6`, `back()` = 6,
`length()` = 8, and `empty` after `clear()`. Checked with a memory checker (no errors, no leaks).

```cpp
#include <iostream>
using namespace std;

template<typename T>
class vector {
    T *p;
    int len;
public:
    vector(int n, T a);
    vector(const vector& other);
    vector& operator=(const vector& other);
    T& operator[](int i);
    int length() const;
    ~vector();
    void push_back(T a);
    void pop_back();
    T back() const;
    void clear();
    void insert(int n, T a);
    void insert(int n, int m, T a);
    friend ostream& operator<<(ostream& o, const vector& v) {
        if (v.len == 0) {
            o << "empty";
        } else {
            for (int i = 0; i < v.len; i++) o << v.p[i] << " ";
        }
        return o;
    }
};

template<typename T>
vector<T>::vector(int n, T a) {
    len = n;
    p = new T[n];
    for (int i = 0; i < n; i++) p[i] = a;
}
template<typename T>
vector<T>::vector(const vector& other) {
    len = other.len;
    p = new T[len];
    for (int i = 0; i < len; i++) p[i] = other.p[i];
}
template<typename T>
vector<T>& vector<T>::operator=(const vector& other) {
    if (this != &other) {
        delete [] p;
        len = other.len;
        p = new T[len];
        for (int i = 0; i < len; i++) p[i] = other.p[i];
    }
    return *this;
}
template<typename T>
T& vector<T>::operator[](int i) {
    return p[i];
}
template<typename T>
int vector<T>::length() const {
    return len;
}
template<typename T>
vector<T>::~vector() {
    delete [] p;
}
template<typename T>
void vector<T>::push_back(T a) {
    insert(len, a);
}
template<typename T>
void vector<T>::pop_back() {
    len--;
}
template<typename T>
T vector<T>::back() const {
    return p[len - 1];
}
template<typename T>
void vector<T>::clear() {
    delete [] p;
    p = NULL;
    len = 0;
}
template<typename T>
void vector<T>::insert(int n, T a) {
    insert(n, 1, a);
}
template<typename T>
void vector<T>::insert(int n, int m, T a) {
    T *q = new T[len + m];
    for (int i = 0; i < n; i++) q[i] = p[i];
    for (int i = 0; i < m; i++) q[n + i] = a;
    for (int i = n; i < len; i++) q[i + m] = p[i];
    delete [] p;
    p = q;
    len = len + m;
}

```
