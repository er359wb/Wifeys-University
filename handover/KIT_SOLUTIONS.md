# Решения к заданиям B1-B9

Написаны мной и проверены компиляцией и запуском (g++, режим C++98, без ошибок и предупреждений, проверка памяти чистая). **Сначала попробуй сама**, а потом сверяйся. Это не единственный возможный вариант.

Задания A1-A8 это разделы 1-8 набора «Код наизусть», их решений здесь нет.

## B1. Complex

Знак мнимой части печатается отдельно, два знака после запятой даёт `fixed` и `setprecision(2)`. `add` принимает `Complex&`, поэтому в тесте второй объект это переменная `d`, а не временный `Complex(-1, 2)`.

```cpp
#include <iostream>
#include <iomanip>
using namespace std;

class Complex {
    double real, imaginary;
public:
    Complex(double r = 0.0, double i = 0.0) {
        real = r;
        imaginary = i;
    }
    Complex(const Complex& other) {
        real = other.real;
        imaginary = other.imaginary;
    }
    Complex conjugate() {
        return Complex(real, -imaginary);
    }
    void display() const {
        cout << fixed << setprecision(2) << real;
        if (imaginary < 0) cout << " - " << -imaginary << "i";
        else cout << " + " << imaginary << "i";
        cout << endl;
    }
    Complex add(Complex& other) {
        return Complex(real + other.real, imaginary + other.imaginary);
    }
};

int main() {
    Complex a(3, 4);
    Complex b(1, -2);
    Complex d(-1, 2);
    Complex e = a.conjugate();
    a.display();
    e.display();
    Complex c = b.add(d);
    c.display();
}
```

Что печатает:

```
3.00 + 4.00i
3.00 - 4.00i
0.00 + 0.00i
```

## B2. MyString по листу

По листу копировать и деструктор не требуются (утечки допустимы), поэтому их здесь нет. На экзамене, если в классе есть `new`, добавляй деструктор, copy-конструктор и `=` (раздел 6 набора). Длина считается циклом, `nullptr` заменён на `NULL`.

```cpp
#include <iostream>
using namespace std;

class MyString {
    char* data;
    int length;
public:
    MyString() {
        data = new char[1];
        data[0] = '\0';
        length = 0;
    }
    MyString(const char* str) {
        if (str == NULL) {
            data = new char[1];
            data[0] = '\0';
            length = 0;
            return;
        }
        int n = 0;
        while (str[n] != '\0') n++;
        data = new char[n + 1];
        for (int i = 0; i < n; i++) data[i] = str[i];
        data[n] = '\0';
        length = n;
    }
    int getLength() const {
        return length;
    }
    void print() const {
        cout << data << endl;
    }
    void append(const char* str) {
        if (str == NULL) return;
        int n = 0;
        while (str[n] != '\0') n++;
        char* p = new char[length + n + 1];
        for (int i = 0; i < length; i++) p[i] = data[i];
        for (int i = 0; i < n; i++) p[length + i] = str[i];
        p[length + n] = '\0';
        delete [] data;
        data = p;
        length = length + n;
    }
    void assign(const char* str) {
        delete [] data;
        if (str == NULL) {
            data = new char[1];
            data[0] = '\0';
            length = 0;
            return;
        }
        int n = 0;
        while (str[n] != '\0') n++;
        data = new char[n + 1];
        for (int i = 0; i < n; i++) data[i] = str[i];
        data[n] = '\0';
        length = n;
    }
    char* find(char ch) {
        for (int i = 0; i < length; i++) {
            if (data[i] == ch) return &data[i];
        }
        return NULL;
    }
};

int main() {
    MyString e;
    e.print();
    MyString s("hello");
    s.print();
    s.append(" world");
    s.print();
    cout << s.getLength() << endl;
    s.assign("abc");
    s.print();
    char* p = s.find('b');
    if (p != NULL) cout << p << endl;
    if (s.find('z') == NULL) cout << "not found" << endl;
}
```

Что печатает:

```

hello
hello world
11
abc
bc
not found
```

## B3. Fraction: недостающие операторы и сокращение

`gcd` и `simplify` стоят **выше** конструктора, который их вызывает. В `display` разделитель целой части `u`, как на экране учителя (если нужен пробел, поменяй одну строку).

```cpp
#include <iostream>
using namespace std;

class Fraction {
    int numerator, denominator;
    int gcd(int a, int b) {
        if (a < 0) a = -a;
        if (b < 0) b = -b;
        while (b != 0) {
            int t = a % b;
            a = b;
            b = t;
        }
        return a;
    }
    void simplify() {
        int g = gcd(numerator, denominator);
        if (g != 0) {
            numerator = numerator / g;
            denominator = denominator / g;
        }
        if (denominator < 0) {
            numerator = -numerator;
            denominator = -denominator;
        }
    }
public:
    Fraction(int num = 0, int den = 1) {
        numerator = num;
        if (den == 0) den = 1;
        denominator = den;
        simplify();
    }
    Fraction& operator+=(const Fraction& other) {
        numerator = numerator * other.denominator + other.numerator * denominator;
        denominator = denominator * other.denominator;
        simplify();
        return *this;
    }
    bool operator==(const Fraction& other) const {
        return numerator * other.denominator == other.numerator * denominator;
    }
    int operator[](int index) const {
        if (index == 0) return numerator;
        return denominator;
    }
    void display() const {
        int whole = numerator / denominator;
        int rest = numerator % denominator;
        if (rest < 0) rest = -rest;
        if (rest == 0) cout << whole;
        else if (whole != 0) cout << whole << "u" << rest << "/" << denominator;
        else cout << numerator << "/" << denominator;
        cout << endl;
    }
};

int main() {
    Fraction a(2, 4), c(3, 2);
    a.display();
    c.display();
    a += c;
    a.display();
    Fraction two(2);
    cout << (a == two) << endl;
    cout << a[0] << "/" << a[1] << endl;
    Fraction z;
    z.display();
}
```

Что печатает:

```
1/2
1u1/2
2
1
2/1
0
```

## B4. Связный список по листу

Позиции считаются с 1 (первый узел с данными). В листе об этом не сказано, поэтому это моё решение. Деструктор я добавила сама, в листе его нет.

```cpp
#include <iostream>
using namespace std;

class Node {
    char data;
    Node *next;
public:
    Node() { next = NULL; }
    Node(char d) { data = d, next = NULL; }
    void setNext(Node* p) { next = p; }
    Node* getNext() { return next; }
    char getData() { return data; }
};

class Linkedlist {
    Node *Head;
public:
    Linkedlist() {
        Head = new Node;
    }
    Linkedlist(char w, char d) {
        Head = new Node;
        Node *p = new Node(w);
        Node *q = new Node(d);
        p->setNext(q);
        Head->setNext(p);
    }
    ~Linkedlist() {
        Node *p = Head;
        while (p != NULL) {
            Node *q = p->getNext();
            delete p;
            p = q;
        }
    }
    void display() {
        Node *p = Head->getNext();
        if (p == NULL) {
            cout << "Empty" << endl;
            return;
        }
        while (p != NULL) {
            cout << p->getData();
            p = p->getNext();
        }
        cout << endl;
    }
    int length() {
        int count = 0;
        Node *p = Head->getNext();
        while (p != NULL) {
            count++;
            p = p->getNext();
        }
        return count;
    }
    bool insertAt(int pos, char d) {
        if (pos < 1) return false;
        Node *q = Head;
        for (int i = 1; i < pos; i++) {
            q = q->getNext();
            if (q == NULL) return false;
        }
        Node *n = new Node(d);
        n->setNext(q->getNext());
        q->setNext(n);
        return true;
    }
    bool removeAt(int pos) {
        if (pos < 1) return false;
        Node *prev = Head;
        for (int i = 1; i < pos; i++) {
            prev = prev->getNext();
            if (prev == NULL) return false;
        }
        Node *curr = prev->getNext();
        if (curr == NULL) return false;
        prev->setNext(curr->getNext());
        delete curr;
        return true;
    }
};

int main() {
    Linkedlist L1, L2('A', 'B');
    L1.display();
    L2.display();
    cout << "there are " << L2.length() << " nodes in L2" << endl;
    L2.insertAt(2, 'X');
    L2.display();
    L2.insertAt(1, 'S');
    L2.display();
    L2.removeAt(3);
    L2.display();
    cout << L2.removeAt(9) << endl;
}
```

Что печатает:

```
Empty
AB
there are 2 nodes in L2
AXB
SAXB
SAB
0
```

## B5. Банк: наследование

Через `Account*` вызывается версия настоящего объекта, потому что `withdraw` виртуальная. Без слова `virtual` обе строки `p->withdraw(10)` вызвали бы версию `Account`.

```cpp
#include <iostream>
#include <string>
using namespace std;

class Account {
    string accountNo;
    string ownerName;
    double balance;
public:
    Account(string no, string name, double b) {
        accountNo = no;
        ownerName = name;
        balance = b;
    }
    virtual ~Account() {
    }
    void deposit(double amount) {
        balance = balance + amount;
    }
    virtual void withdraw(double amount) {
        if (amount <= balance) balance = balance - amount;
        else cout << "Account: not enough money" << endl;
    }
    double getBalance() const {
        return balance;
    }
    void display() const {
        cout << accountNo << " " << ownerName << " " << balance << endl;
    }
};

class SavingAccount : public Account {
    double interestRate;
public:
    SavingAccount(string no, string name, double b, double rate)
        : Account(no, name, b), interestRate(rate) {
    }
    void withdraw(double amount) {
        if (amount <= getBalance()) deposit(-amount);
        else cout << "Saving: not enough money, refused" << endl;
    }
    void addInterest() {
        deposit(getBalance() * interestRate);
    }
};

class CreditCardAccount : public Account {
    double creditLimit;
public:
    CreditCardAccount(string no, string name, double b, double limit)
        : Account(no, name, b), creditLimit(limit) {
    }
    void withdraw(double amount) {
        if (getBalance() - amount >= -creditLimit) deposit(-amount);
        else cout << "Credit: limit exceeded, refused" << endl;
    }
    void repay(double amount) {
        deposit(amount);
    }
};

int main() {
    SavingAccount s("S1", "Ann", 100, 0.10);
    s.deposit(50);
    s.withdraw(30);
    s.withdraw(500);
    s.addInterest();
    cout << s.getBalance() << endl;
    s.display();

    CreditCardAccount c("C1", "Ann", 100, 500);
    c.withdraw(400);
    c.withdraw(300);
    c.repay(200);
    cout << c.getBalance() << endl;

    c.withdraw(50);
    s.withdraw(50);
    Account* p = &s;
    p->withdraw(10);
    p = &c;
    p->withdraw(10);
    s.display();
    c.display();
}
```

Что печатает:

```
Saving: not enough money, refused
132
S1 Ann 132
Credit: limit exceeded, refused
-100
S1 Ann 72
C1 Ann -160
```

## B6. Банк: объект-член и строки-трассы

Копия `CreditCardAccount` вызывает copy-конструктор `Date` **два раза** (дата открытия и срок платежа). Таблицу порядка создания и удаления для раздела 7 листа выпиши сама из вывода ниже.

```cpp
#include <iostream>
using namespace std;

class Date {
    int year, month, day;
public:
    Date() {
        year = 2000; month = 1; day = 1;
        cout << "[Date] [default] constructor" << endl;
    }
    Date(int y, int m, int d) {
        year = y; month = m; day = d;
        cout << "[Date] [parameterized] constructor" << endl;
    }
    Date(const Date& other) {
        year = other.year; month = other.month; day = other.day;
        cout << "[Date] [copy] constructor" << endl;
    }
    ~Date() {
        cout << "[Date] destructor" << endl;
    }
    void display() const {
        cout << year << "-" << month << "-" << day;
    }
};

class Account {
    int accountNo;
    double balance;
    Date openDate;
public:
    Account(int no, double bal, int yy, int md, int dd)
        : accountNo(no), balance(bal), openDate(yy, md, dd) {
        cout << "[Account] [parameterized] constructor" << endl;
    }
    Account(const Account& other)
        : accountNo(other.accountNo), balance(other.balance), openDate(other.openDate) {
        cout << "[Account] [copy] constructor" << endl;
    }
    virtual ~Account() {
        cout << "[Account] destructor" << endl;
    }
    void deposit(double amount) {
        balance = balance + amount;
    }
    virtual void withdraw(double amount) {
        if (amount <= balance) balance = balance - amount;
        else cout << "Account: not enough money" << endl;
    }
    double getBalance() const {
        return balance;
    }
    void display() const {
        cout << "Account " << accountNo << " balance " << balance << " opened ";
        openDate.display();
        cout << endl;
    }
};

class SavingAccount : public Account {
    double interestRate;
public:
    SavingAccount(int no, double bal, double rate, int yy, int md, int dd)
        : Account(no, bal, yy, md, dd), interestRate(rate) {
        cout << "[SavingAccount] [parameterized] constructor" << endl;
    }
    ~SavingAccount() {
        cout << "[SavingAccount] destructor" << endl;
    }
    void withdraw(double amount) {
        if (amount <= getBalance()) deposit(-amount);
        else cout << "Saving: not enough money, refused" << endl;
    }
    void addInterest() {
        deposit(getBalance() * interestRate);
    }
};

class CreditCardAccount : public Account {
    double creditLimit;
    Date dueDate;
public:
    CreditCardAccount(int no, double bal, double limit, int yy, int md, int dd, int dy, int dm, int dday)
        : Account(no, bal, yy, md, dd), creditLimit(limit), dueDate(dy, dm, dday) {
        cout << "[CreditCardAccount] [parameterized] constructor" << endl;
    }
    CreditCardAccount(const CreditCardAccount& other)
        : Account(other), creditLimit(other.creditLimit), dueDate(other.dueDate) {
        cout << "[CreditCardAccount] [copy] constructor" << endl;
    }
    ~CreditCardAccount() {
        cout << "[CreditCardAccount] destructor" << endl;
    }
    void withdraw(double amount) {
        if (getBalance() - amount >= -creditLimit) deposit(-amount);
        else cout << "Credit: limit exceeded, refused" << endl;
    }
    void repay(double amount) {
        deposit(amount);
        cout << "Repaid. Due date: ";
        dueDate.display();
        cout << endl;
    }
    void display() const {
        Account::display();
        cout << "Due date: ";
        dueDate.display();
        cout << endl;
    }
};

int main() {
    cout << "--- block 1: saving account" << endl;
    {
        SavingAccount s(1, 100, 0.05, 2026, 1, 15);
        s.deposit(50);
        s.withdraw(500);
        s.display();
    }
    cout << "--- block 2: credit card account" << endl;
    {
        CreditCardAccount c(2, 100, 500, 2026, 1, 15, 2026, 12, 30);
        c.withdraw(400);
        c.repay(100);
        c.display();
        cout << "--- copy" << endl;
        CreditCardAccount copy(c);
    }
    cout << "--- end" << endl;
}
```

Что печатает:

```
--- block 1: saving account
[Date] [parameterized] constructor
[Account] [parameterized] constructor
[SavingAccount] [parameterized] constructor
Saving: not enough money, refused
Account 1 balance 150 opened 2026-1-15
[SavingAccount] destructor
[Account] destructor
[Date] destructor
--- block 2: credit card account
[Date] [parameterized] constructor
[Account] [parameterized] constructor
[Date] [parameterized] constructor
[CreditCardAccount] [parameterized] constructor
Repaid. Due date: 2026-12-30
Account 2 balance -200 opened 2026-1-15
Due date: 2026-12-30
--- copy
[Date] [copy] constructor
[Account] [copy] constructor
[Date] [copy] constructor
[CreditCardAccount] [copy] constructor
[CreditCardAccount] destructor
[Date] destructor
[Account] destructor
[Date] destructor
[CreditCardAccount] destructor
[Date] destructor
[Account] destructor
[Date] destructor
--- end
```

## B7. Фигуры с точками

Объекты-члены `Point` строятся в списке инициализации. Площадь прямоугольника по модулю, чтобы не получить отрицательное число.

```cpp
#include <iostream>
#include <cmath>
using namespace std;

class Point {
    double x, y;
public:
    Point(double a = 0, double b = 0) {
        x = a;
        y = b;
    }
    double getX() const { return x; }
    double getY() const { return y; }
    void display() const {
        cout << "(" << x << ", " << y << ")";
    }
};

class shape {
public:
    virtual double area() const = 0;
    virtual void display() const {
        cout << "shape" << endl;
    }
    virtual ~shape() {
    }
};

class circle : public shape {
    Point center;
    double radius;
public:
    circle(double cx, double cy, double r) : center(cx, cy), radius(r) {
    }
    double area() const {
        return 3.14159 * radius * radius;
    }
    void display() const {
        cout << "circle, center ";
        center.display();
        cout << ", radius " << radius << ", area " << area() << endl;
    }
};

class rectangle : public shape {
    Point p1, p2;
public:
    rectangle(double x1, double y1, double x2, double y2) : p1(x1, y1), p2(x2, y2) {
        if (x1 == x2 && y1 == y2) cout << "the two points must not coincide" << endl;
    }
    double area() const {
        return fabs((p2.getX() - p1.getX()) * (p2.getY() - p1.getY()));
    }
    void display() const {
        cout << "rectangle, corners ";
        p1.display();
        cout << " and ";
        p2.display();
        cout << ", area " << area() << endl;
    }
};

int main() {
    shape* list[2];
    list[0] = new circle(0, 0, 2);
    list[1] = new rectangle(1, 1, 4, 3);
    for (int i = 0; i < 2; i++) {
        list[i]->display();
        delete list[i];
    }
}
```

Что печатает:

```
circle, center (0, 0), radius 2, area 12.5664
rectangle, corners (1, 1) and (4, 3), area 6
```

## B8. Шаблон `vector<T>`

Поле называется `len`, чтобы не совпасть с функцией `length()`. Добавлены copy-конструктор и `=`, потому что в классе есть `new`. `<<` написан внутри класса как `friend`.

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

int main() {
    vector<int> v(5, 6);
    v.push_back(8);
    v.insert(3, 5);
    v.insert(2, 2, 100);
    v.pop_back();
    cout << v << endl;
    cout << v.back() << endl;
    cout << v.length() << endl;
    v.clear();
    cout << v << endl;
    return 0;
}
```

Что печатает:

```
6 6 100 100 6 5 6 6 
6
8
empty
```

## B9. Шаблон суммы для `Complex`

Для `T total = 0;` у `Complex` есть конструктор от числа, для `total + x[i]` есть `operator+`, для вывода `<<`.

```cpp
#include <iostream>
using namespace std;

class Complex {
    double real, imaginary;
public:
    Complex(double r = 0.0, double i = 0.0) {
        real = r;
        imaginary = i;
    }
    Complex operator+(const Complex& other) const {
        return Complex(real + other.real, imaginary + other.imaginary);
    }
    friend ostream& operator<<(ostream& out, const Complex& c);
};

ostream& operator<<(ostream& out, const Complex& c) {
    out << c.real;
    if (c.imaginary < 0) out << " - " << -c.imaginary << "i";
    else out << " + " << c.imaginary << "i";
    return out;
}

template <class T>
T add(T x[], int n, T y[], int m) {
    T total = 0;
    for (int i = 0; i < n; i++) total = total + x[i];
    for (int i = 0; i < m; i++) total = total + y[i];
    return total;
}

int main() {
    int a[] = {1, 2, 3}, b[] = {4, 5};
    double c[] = {1.5, 2.5}, d[] = {0.5};
    Complex e[] = {Complex(1, 2), Complex(3, 4)}, f[] = {Complex(5, -6)};
    cout << add(a, 3, b, 2) << endl;
    cout << add(c, 2, d, 1) << endl;
    cout << add(e, 2, f, 1) << endl;
}
```

Что печатает:

```
15
4.5
9 + 0i
```
