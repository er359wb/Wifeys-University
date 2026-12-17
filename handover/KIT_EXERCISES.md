# Задания «с нуля» к набору «Код наизусть»

Набор кода, который ты уже получила, не менялся: здесь только условия, чтобы писать самой. Как работать с каждым:
1. Закрой набор.
2. Напиши код с нуля (в Dev-C++), скомпилируй.
3. Пройди «Проверь себя» и поставь галочки.
4. Только потом сверься с набором (номер раздела указан) или пришли мне код.

Условия на английском, как на экзамене.

## Часть A. Восемь разделов набора (по порядку набора)

### A1. Класс, конструктор, copy-конструктор, деструктор (раздел 1)
**Task.** Write class `Fraction` with private `int numerator, denominator;`. Declare in the class a constructor with default values 0 and 1, a copy constructor and a destructor. Define all three outside the class.
- [ ] значения по умолчанию только в объявлении, не в определении
- [ ] в определениях `Fraction::`
- [ ] copy-конструктор берёт `const Fraction& other` и копирует оба поля из `other`
- [ ] у деструктора нет параметров и нет типа возврата
- [ ] после `class ... }` стоит `;`

### A2. Операторы (раздел 2)
**Task.** Add to `Fraction`: `operator=`, `operator<` (const), `operator+` (const, cross-multiply), prefix `++`, postfix `++`, `friend operator<<` and `friend operator>>`.
- [ ] `=` и префиксный `++` возвращают `Fraction&` и делают `return *this;`
- [ ] `<` возвращает `bool` и стоит `const`
- [ ] `+` возвращает новый объект по значению
- [ ] постфиксный `++` имеет `(int)`, сохраняет `Fraction temp = *this;` и возвращает `temp`
- [ ] `<<` возвращает `ostream&`, объект `const`, в конце `return out;`
- [ ] `>>` возвращает `istream&`, объект **без** `const`, знаменатель читается в цикле `do ... while (знаменатель == 0)`

### A3. Наследование, объект-член, порядок вызовов (раздел 3)
**Task.** Write `Time` (a field `hour`) that prints one line in its constructor and one in its destructor. Write `Account` (number, balance, an object member `Time opened`) with a constructor that uses an initializer list, a `virtual` destructor and `display() const`. Write `CreditCard : public Account` with `creditLimit` and its own `Time due`. Every constructor and destructor prints one line. **Before running**, write down what `CreditCard c(1001, 2000, 5000, 9, 17);` prints.
- [ ] в списке инициализации `CreditCard`: сначала `Account(...)`, потом поля
- [ ] твой прогноз порядка совпал с запуском: открытая дата, `Account`, срок платежа, `CreditCard`, а удаление в обратном порядке
- [ ] строки деструкторов не забыты

### A4. Абстрактный класс и полиморфизм (раздел 4)
**Task.** Write an abstract class `Shape` (pure virtual `double area() const`, virtual `void display() const`, virtual destructor), a class `Circle` (radius) and a class `Rect` (width, height). In `main`, put one of each into an array of `Shape*`, call `display()` in a loop and `delete` each element.
- [ ] `virtual double area() const = 0;`
- [ ] у потомков своя `area` и `display`
- [ ] вызов через указатель стрелкой `->`
- [ ] `Shape s;` не компилируется (проверь, что так и есть)

### A5. Связный список с головным узлом (раздел 5)
**Task.** Write `Node` (an `int` data, a `Node* next`, getters and setters) and `linkedlist` with a head node: a constructor, a destructor, a copy constructor, `insertSorted(int)`, `remove(int)` (returns `bool`), `length()`, `isSorted()` and `display()`.
- [ ] головной узел создаётся в конструкторе, первый узел с данными это `head->getnext()`
- [ ] `insertSorted`: цикл `while (p != NULL && p->getdata() < d)` и второй указатель `q`, который идёт на шаг позади
- [ ] `remove`: сначала `prev->setnext(curr->getnext());`, потом `delete curr;`
- [ ] деструктор запоминает следующий узел до `delete` и удаляет **все** узлы, включая головной
- [ ] copy-конструктор создаёт **новые** узлы, а не копирует указатель

### A6. Класс со своей памятью (раздел 6)
**Task.** Write class `MyString` that owns a `char* s` allocated with `new char[...]`: a constructor from `const char*` (default `""`), a copy constructor, `operator=` (with the self-assignment check), a destructor and `friend operator<<`.
- [ ] `new char[strlen(t) + 1]` и `strcpy`
- [ ] copy-конструктор и `=` копируют содержимое, а не указатель
- [ ] в `=` сначала `delete [] s;`, в конце `return *this;`
- [ ] деструктор освобождает через `delete [] s;` (с квадратными скобками)

### A7. Шаблон функции и перегрузка для строк (раздел 7)
**Task.** Write a function template `add` that returns the sum of all the elements of two arrays (give each array its size), and an ordinary function `char* add(char*, char*)` that returns the concatenation of two C-strings. Test with an `int` array, a `double` array and two strings.
- [ ] первая строка `template <class T>`
- [ ] `T total = 0;` и два цикла
- [ ] версия для строк выделяет `strlen(a) + strlen(b) + 1`, потом `strcpy` и `strcat`
- [ ] в `main` результат для строк освобождается `delete []`
- [ ] вызов с двумя строками выбирает обычную функцию, а не шаблон

### A8. Шаблон класса (раздел 8)
**Task.** Write a class template `Stack<T>` (a fixed array of 100 and a `top`) with `push`, `pop` and `empty`, and define **all** member functions outside the class. Then write a class template `Array<T, Size>` with `at(int)` and `size()`. Use them as `Stack<int>` and `Array<double, 10>`.
- [ ] перед каждой функцией вне класса `template <class T>` и `Stack<T>::`
- [ ] заголовок второго шаблона `template <class T, int Size>`
- [ ] размер `Size` это число, известное при компиляции (переменная не подойдёт)

## Часть B. Задания семестра, которых в наборе нет

Для них сверки с набором нет: напиши, и пришли мне код, я проверю.

### B1. Complex (первое задание семестра)
**Task.** Define class `Complex` with `Complex(double real = 0.0, double imaginary = 0.0)`, a copy constructor, `Complex conjugate()`, `void display() const` (format `3.00 + 4.00i` and `-2.00 - 1.50i`) and `Complex add(Complex& other)`. Test: `Complex a(3, 4), b(1, -2), d(-1, 2);` print `a.conjugate()` and `b.add(d)`.
- [ ] знак мнимой части печатается отдельно: при отрицательной `-` и модуль числа
- [ ] два знака после запятой: `fixed` и `setprecision(2)` из `<iomanip>`
- [ ] `conjugate` возвращает новый объект с `-imaginary`

### B2. MyString по листу
**Task.** Implement `MyString` from the sheet: two private members `char* data; int length;` (length without the terminator); a default constructor (`new char[1]`, `'\0'`), a constructor from `const char*` (length counted by a loop, `NULL` check), `getLength() const`, `print() const`, `append(const char*)` and `assign(const char*)`.
- [ ] длина считается **циклом**, а не `strlen`
- [ ] `append` выделяет новый блок `length + длина_строки + 1`, копирует, ставит `'\0'`, потом `delete []` старого
- [ ] в `assign` сначала `delete [] data;`
- [ ] в Dev-C++ пиши `NULL`, а не `nullptr`

### B3. Fraction: недостающие операторы и сокращение
**Task.** Add to `Fraction`: a private `simplify()` using a `gcd`, so `2/4` becomes `1/2`; `operator+=` (returns `Fraction&`), `operator==` (const), `operator[](int) const` that gives the numerator or the denominator by index, and a `display()` that prints a whole part (`3/2` as `1 1/2`).
- [ ] `gcd` объявлен выше первого использования
- [ ] знаменатель 0 не делит программу на ноль
- [ ] `+=` меняет объект и возвращает `*this`
- [ ] ты сама выбрала, какой индекс даёт числитель, и сказала об этом

### B4. Связный список по листу
**Task.** Write `Node` (a `char data`, `setNext`, `getNext`, `getData`) and class `Linkedlist` with a head node: `Linkedlist()` (empty list), `Linkedlist(char w, char d)` (two data nodes), `display()` and `length()`. Then add insertion at a position and deletion at a position.
- [ ] пустой список это один головной узел
- [ ] `length()` не считает головной узел
- [ ] для вставки на позицию идёшь к узлу **перед** ней и сначала подцепляешь остаток
- [ ] ты решила, с какого числа начинаются позиции (в листе не сказано), и написала это в комментарии

### B5. Банк: наследование
**Task.** Write `Account` (accountNo, ownerName, balance) with `deposit`, virtual `withdraw`, `getBalance() const` and `display() const`; `SavingAccount` (interestRate; `withdraw` refuses when the balance is too small; `addInterest`); `CreditCardAccount` (creditLimit; `withdraw` allowed down to `-creditLimit`; `repay`). In `main` create one of each, call `withdraw` directly on each object and through an `Account*`.
- [ ] конструкторы потомков передают данные базе в списке инициализации
- [ ] у потомка нет доступа к `private` полю базы, баланс меняется через `deposit`
- [ ] через `Account*` вызывается версия настоящего объекта (проверь, что без `virtual` это не так)

### B6. Банк: объект-член и строки-трассы
**Task.** Write `Date` with one trace line in its default (or defaulted) constructor, copy constructor and destructor. `Account` has a `Date openDate` set in the initializer list, `CreditCardAccount` has a `Date dueDate`; every constructor and destructor prints one trace line; `repay()` displays `dueDate`; `display()` shows both dates. In `main` create accounts in separate `{ }` blocks and copy-construct one account. Then write the table of the observed construction and destruction order yourself.
- [ ] копия счёта вызывает copy-конструктор `Date` **два раза** (для двух дат)
- [ ] таблица порядка написана тобой по запуску, а не списана

### B7. Фигуры с точками
**Task.** Write `Point` (x, y), an abstract `shape` (pure virtual area, virtual `display`), `circle` (a `Point` centre and a radius) and `rectangle` (two `Point`s that do not coincide). In `main` store both in `shape*` pointers and call `display()` and the area.
- [ ] объекты-члены `Point` создаются в списке инициализации
- [ ] площадь прямоугольника `|x2 - x1| * |y2 - y1|`
- [ ] площадь круга `3.14159 * radius * radius`

### B8. Шаблон `vector<T>` (практическое задание про шаблон класса)
**Task.** Write class template `vector<T>` with `T *p; int len;` and: `vector(int n, T a)`, `T& operator[](int)`, `int length() const`, a destructor, `push_back`, `pop_back`, `back`, `clear`, `insert(int n, T a)`, `insert(int n, int m, T a)` and `friend operator<<`. With `vector<int> v(5, 6);` the steps `push_back(8)`, `insert(3, 5)`, `insert(2, 2, 100)`, `pop_back()` must give `6 6 100 100 6 5 6 6`, then `back()` is 6 and `length()` is 8; after `clear()` print `empty`.
- [ ] поле называется не `length` (оно совпало бы с именем функции)
- [ ] перед каждой функцией вне класса `template <class T>` и `vector<T>::`
- [ ] `<<` написан как `friend`, а не как член
- [ ] значения совпали с теми, что выше

### B9. Шаблон суммы для `Complex`
**Task.** Use your `add` from A7 on an array of `Complex`. Make the `Complex` class compile with it and print the result.
- [ ] у `Complex` есть конструктор от числа (для `T total = 0;`)
- [ ] у `Complex` есть `operator+` и вывод `<<` или `display()`

## Если времени мало (например, перед самим экзаменом)

Делай только четыре: **A2, A5, A8, A3**. Они чаще всего встречаются в пропусках и в письменной части.
