# Object-Oriented Programming Assignment: Bank Account Class Design (object members, constructors and destructors)

Source: three photos of the printed sheet, sent 2026-11-30, plus a program pasted as text that she
said the teacher showed (the "study case"). The photos are not committed: the title carries a logo.
This extends `BankAccountInheritanceProblem.md` (the earlier inheritance-only version of the task).
Sub-title on the sheet: "(Inheritance · Object Members · Constructors and Destructors)".

## 1. Background

A bank system needs to manage two kinds of accounts: *savings accounts and credit card accounts*.
The two kinds share many common features, yet each has its own business rules. Use class
inheritance to design a proper class hierarchy for this task.

## 2. Design Requirement

- Define a base class `Account`, and derive `savingsaccount` and `creditcardaccounts` from it.
- In addition, this exercise is intended for practice of constructors and destructors.
- A helper class `Date` is introduced, and one **Date object member** is added to the
  `creditcardaccounts` class.
- (Red text) An object member is a data member whose type is a class: it is constructed before its
  owning class and destroyed after it, which makes the order of constructor and destructor calls
  visible in the program output.
- The `withdraw` functions in the derived classes are ordinary member functions that have the same
  name as the base-class one; call them directly on each account object.
- Each constructor and destructor prints exactly one trace line, for example (in study case):
  `[Date] [default]constructor, [Account] [default]constructor, [SavingAccount] [default]destructor.`
- (Blue text) The trace is the only way to observe the call order.

## 3. Members of the Base Class `Account`

Data members (all private, demonstrating encapsulation):
- Account number `accountNo` (int)
- Balance `balance` (double)
- **Object member `Date openDate` (private)**: the date on which the account was opened (highlighted yellow)

Member functions (public):
- `void deposit(double amount)`: deposit, increase the balance
- `void withdraw(double amount)`: base class provides a default implementation (deduct if balance is sufficient)
- `void display() const`: show account information including `openDate`
- **Constructor** (red): `Account(int no, double bal, int yy, int md, int dd);` initialise `openDate` in the
  member initializer list & print one trace information to observe the calling order
- **Destructor** (red): `~Account();` print one trace line

## 4. Members of the Derived Class `CreditCardAccount`

Inherit all members of `Account`, and extend as follows:
- New data member: credit limit `creditLimit` (double)
- New object member (private): `Date dueDate`, the payment due date of the current statement.
- New / **redefined** member functions (same name as the base-class version):
  - `void withdraw(double amount)`: redefinition: allow overdraft within the credit limit (the balance may
    be negative, but not below `-creditLimit`); refuse and print a message when the limit is exceeded;
  - `void repay(double amount)`: repay: increase the balance (note: repayment is different from an
    ordinary deposit). `repay()` must display `dueDate`.
  - `display()` must show both Date sub-objects.
- New special member functions (public):
  - `CreditCardAccount(int no, double bal,....);` constructor: initialise `Account(...)` and `dueDate` in
    the member initializer list & print one trace information to observe the calling order
  - `~CreditCardAccount();` destructor: print one trace line

## 5. Write a `main()` to Verify

Complete the following checks in main to observe the effect of inheritance and the order in which
constructors and destructors are called:
1. Create a savings account; deposit and withdraw money (including an insufficient-balance case); call
   `getBalance` and `display`;
2. Create a credit card account; withdraw money (including a normal overdraft and an over-limit case);
   call `repay`, then check the balance;
3. Call `withdraw` directly on each of the two account objects (do NOT use a base-class pointer) and observe
   that the same function name behaves differently in the two subclasses.
4. Create the accounts inside separate blocks `{ ... }` and record the trace lines printed by every
   constructor and destructor, including both Date object members.
5. Copy-construct one account object and check that BOTH Date sub-objects are copied by their own copy
   constructors.
6. Write down the observed construction and destruction order and compare it with the order predicted in
   Section 8.

## 7. Order of Construction and Destruction

(Highlighted yellow) **Please complete and show me this part according to your running result.**
The section is an empty heading on the photo: nothing else is printed under it.

## The teacher's example program (pasted by the student as text)

```cpp
#include <iostream>
using namespace std;
class Date {
    int year, month, day;
public:
    Date(int y=2009, int m=9, int d=9) {
    	cout<<"Date parameterized constructor is called!\n"; //print a trace line 
        year = y;month = m;day = d;  
	}
    void display() const{ cout<<year<<"-"<<month<<"-"<<day<<"\n";}
};
class BankAccount{
    long accountNumber;
    double balance;
public:
	BankAccount(){
    	cout<<"BankAccount default constructor is called!\n";
	    accountNumber=0;
        balance=0;   
	}
	BankAccount(int accNum,double initBalance){
		cout<<"BankAccount parameterized is called!\n";
	    accountNumber=accNum;
	    balance=initBalance;
	}
    void display() const{
    	 cout << " Account Number: " <<accountNumber<<"\n"
              << " Balance:        $"<<balance<< "\n";  
	}
	void withdraw(double value) {
        if (value > balance||value <= 0) 
            cout << "Operation Cancelled." << endl;
        else {
            balance -= value;
            cout << "Operation Successful!" << endl;
        }
    }
    double getB(){ return balance;	}
    void setB(double amount){ balance=amount;}
};
class CreditCard:public BankAccount {
private:
    double creditLimit;
    Date Duedate;
public:
    CreditCard( int ac,double balance, double limit,int y,int m,int d)
	:BankAccount(ac,balance),Duedate(y,m,d) { 
      creditLimit=limit;
	  cout<<"CreditCard constructor is called!\n";
	}
	void display() const{
	    BankAccount::display();
	    cout<<"Duedate:";
	    Duedate.display();
	}
	void withdraw(double amount){
        if (amount <= 0||getB() - amount < -creditLimit)
            cout << "Operation Cancelled." << endl;
        else {
            setB(getB() - amount);
            cout << "Operation Successful! (Credit withdrawn)" << endl;
        }
    }
    void repay(double amount) {
        if (amount > 0) {
            setB(getB() + amount);
            cout << "Repayment Successful!" << endl;
        } else 
            cout << "Amount Must Be Positive! Operation Cancelled." << endl;
    }
};
int main() {
    CreditCard  c(1001,2000,5000,2026,11,30); 
	c.display();   
	c.withdraw(4000) ;
	c.display();    
    return 0;
}
```

## Flagged after compiling with g++ 13 and reading the sheet against the program

1. **The program compiles and prints** (run as pasted):
   ```
   BankAccount parameterized is called!
   Date parameterized constructor is called!
   CreditCard constructor is called!
    Account Number: 1001
    Balance:        $2000
   Duedate:2026-11-30
   Operation Successful! (Credit withdrawn)
    Account Number: 1001
    Balance:        $-2000
   Duedate:2026-11-30
   ```
   Construction order shown: base `BankAccount`, then the `Date` member, then the body of `CreditCard`.
2. **The pasted program is a different shape from the sheet.** Class names `BankAccount` / `CreditCard` / member
   `Duedate` versus the sheet's `Account` / `CreditCardAccount` / `dueDate`; no `openDate` in the base class;
   no `SavingAccount`; no destructors at all, so it shows no destruction order; `Date` has no copy constructor
   and no destructor; `main` runs none of the six checks.
3. The pasted `BankAccount` has a default constructor, a trace line in each constructor, and `long accountNumber`;
   the sheet asks for `int accountNo` and a constructor `Account(int no, double bal, int yy, int md, int dd)`
   that initialises `openDate` in the member initializer list.
4. **Gaps in the sheet itself:** Section 3 does not list `getBalance() const` although check 1 calls it;
   `SavingAccount` has no member list in this version (the earlier sheet gave `interestRate`, `withdraw`,
   `addInterest`); the `CreditCardAccount` constructor is written with `...` after `bal`; check 6 refers to
   "Section 8" but the order section is Section 7; the Section 7 heading has no body.
5. The sheet's example trace format is `[Class] [kind]constructor` / `destructor`; the teacher's program prints
   sentences instead. Either is "one trace line"; the sheet says exactly one per constructor and destructor.
6. On the Date class: a screen photo from the lecture the same week showed `Date(int y, int m, int d);`,
   `Date(const Date&);` and `void display() const;` with the default values `2009, 9, 9` written in the
   out-of-class definition. The program above has the defaults inline and no copy constructor.
