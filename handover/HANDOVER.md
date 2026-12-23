# HANDOVER — C++ Tutoring

**Last updated:** 2026-12-23 (course design project, Q1: menu main in progress, first full draft reviewed)
**Exam:** Friday 11 September 2026 — **3 days out**

> Date correction: earlier versions of this file said "Sunday 6 September,
> 5 days out". That came from the session setup instructions and was wrong;
> the system date confirms Tuesday 8 September. Monday and Tuesday daytime
> are already spent. Plan from the table in section 5, not from memory of
> the old one.
**Status:** Ahead of the original plan on arrays/pointers; structs and recursion untouched.

> Supersedes `archive/handover_2026-08-29_STALE.md`. That file predates a full
> week of work and should not be used for planning — keep it only as history.

---

## 1. Where things actually stand

### Course design project — received 2026-12-20 (the live task)

`curriculum/Program_Designing_Course_2026.md`. Two programs: **Q1** a polymorphic `Course`
hierarchy (Theory/Lab/Seminar) stored as `Course*` in one linked list `Schedule` with add, drop,
show, GPA and a menu `main`; **Q2** a `Set<T>` class template on a sorted dynamic array with deep
copy, `ensureCapacity`, binary search, insert/remove with shifting, and `+`/`*`/`-` by two-pointer
scan. Then a check in person (she must explain her code; book 2 days ahead; **deadline 2027-01-12,
no second chance if she misses her slot**) and a printed report per question (analysis, run
screenshots per function, code with explanation, what she learned, full source), collected
**before 2027-01-15**. No `nullptr`/`override`. The 2026-12-17 exam result is not reported.

She asked only how long it will take. Estimate given (~27 hours: Q1 ~9, Q2 ~11, report ~5, check
rehearsal ~2), built per function from what she has and has not written before (see the evidence
tables below). New to her in this project: deleting a linked-list node, a menu with `switch`,
deep copy, binary search, the two-pointer merge, the friend-template `<<` syntax. A private
compiled reference exists only in the session scratchpad (148 + 176 lines) and is not committed:
she wants to try first. Teach it piece by piece in her own files.

Q1 order agreed (classes first, because the list functions call `getId`/`display`/`calcTotalScore`):
(1) `Course` bodies, (2) `TheoryCourse` + first run, (3) Lab/Seminar, (4) `operator<<`, (5) `Node`,
`Schedule()`, (6) `addCourse` + `showAll`, (7) `calcGPA`, (8) `dropCourse`, (9) menu `main`.

**2026-12-21 progress.** Steps 1 and 4 done by her and verified by compiling and running: constructor
(assignments in the body rather than an initializer list; valid, kept), `getId`, `getCredit`, and
`operator<<` calling `c.display()`. She did not know why `getId` cannot `return i;` (scope of
parameters); explained with the compiler error, not yet re-checked. Not yet asked back: why
`operator<<` has no `Course::` (friend, not a member).

Steps 2 and 3 done the same day: all three derived classes are hers and verified (80/90 -> 86,
70/80 -> 75, 90/60 -> 69), and all three print correctly through `Course*` with her `operator<<`.
Costs on the way: the derived constructor first assigned `id`/`name`/`credit` in the body (error
`no matching function for call to 'Course::Course()'`), then wrote the base call **with types**
(`: Course(const string& i, ...)`), i.e. call vs declaration; fixed by the table "first line of a
function = types and names; a call = names only", using her own `gcd(a, b)`. `\n` outside quotes;
`calcTotalScore` without `()`; a `....` line pasted from the sheet's `Node` broke the build. She asked
why `experiment = e;` is needed: answered with lifetime (constructor runs once, `e` dies at its `}`,
later functions read the member). Trace-table check: key point right, but said `b.experiment` existed
after line 1 (objects exist only from their own declaration line). She works in **Visual Studio**,
not Dev-C++; she hit Overtype mode (Insert key) and the "cannot find .exe" box (build had failed).
Her own laptop run and the 70/50 hand calculation for Theory were never reported. Her labels are
inconsistent (`TheoryCourse:`, `Lab Course:`, `seminar Course:`), cosmetic.

Step 5 done the same day and **run on her own laptop** (7 course lines then `1`). On the way:
- **Head-node reading.** First thought `head->data` was the first course (her November model again). After
  the correction she over-generalised it and twice read the *first* course's data while standing in
  Box 2; she said herself the correction made her drop her own correct per-box idea. Fixed by a
  one-box-at-a-time table (Box 1/2/3/H -> data): 4/4. Walking with `->next`: 7/7. **When correcting
  one case, say explicitly which part of her idea stays right.**
- **Direction of `=` is a real gap, not a slip.** `n = next;` in the `Node` constructor, then three
  wrong `Schedule()` lines: `Node* p = head;` (the walker template, recurring mistake #8),
  `new Node(data) = head;`, `new Node(Course* d, Node* n) -> head;` (types in a call again, and the
  drawing's arrow written as code `->`). She reads `=` as "is" (symmetric, as in maths). What worked:
  `x = 5` vs `5 = x` compiled side by side; "is the left side a declared name?"; read `=` aloud as
  "gets a copy of"; a 4-option choice (she picked A, the reversed one, then accepted B after seeing all
  four compiled). `a=3; b=7; a=b; b=10;` answered correctly (7, 10), so "copy, not is" landed on ints.
  **Recheck the direction on pointers in step 6** (`p = p->next`, `prev->next = ...`).
- Visual Studio on Windows 11: the built `.exe` was blocked by "An Application Control policy has
  blocked this file" (Smart App Control, not Copilot as she thought). Told her it must be off to run
  her programs and that Microsoft says it cannot be turned back on without resetting Windows; it ran
  afterwards. Her Theory label is now `Theory Course:`.

**Step 6, `addCourse`: done by her and verified** (six IDs added in scrambled order; empty list,
new first, new last and middle all come out sorted). Built piece by piece: "ascending" and
dictionary order of `string` IDs (`"CS99" < "CS101"` is false; test with equal-length IDs); the
walk-and-compare procedure as a table (yes = keep walking, no = new box goes before this one, NULL =
at the end); two walkers `prev`/`p` (she wrote both start lines right first time); `&&` with the NULL
check first (reversed order crashed in a test); body `prev = p; p = p->next;` right first time. Then
the link line cost three tries: `p->data = c;` (overwrote CS150 and crashed on an empty list; shown by
running), then the right line `prev->next = new Node(c, p);` but **inside the loop and with the whole
function pasted inside itself** (paste-instead-of-edit again), then correct. She asked "in which part
do we actually save c" — the answer (the new box's `data`, via her own `Node` constructor) was what
made the link line make sense. She asked twice whether she may use `getId`/`next`/`data` in
`Schedule` (yes; `p->data->id` is the one that is refused, shown with the compiler).

**Stopped 2026-12-21 mid step 6 because she was tired.** Resume with **`showAll`**: already explained
(start at `head->next`, `while (p != NULL)`, print `*p->data` then move; the sheet's `p->data` prints an
address; the class says `showall` but test (3) says `showAll`, so pick one spelling everywhere) and a
test `main` adding Seminar CS103, Theory CS101, Lab CS102 out of order was given. Then step 7 `calcGPA`.
Time: about 2¼ h for steps 1-4 (predicted 2 h); steps 5 and half of 6 took roughly another 2 h.

**2026-12-22: she skipped ahead to step 8 and `dropCourse` is done, hers, verified** (drop middle,
first, last; missing ID returns false; dropping from an empty list returns false; adding after
emptying works; AddressSanitizer found no invalid access, only the expected end-of-program leaks since
`Schedule` has no destructor, which the sheet does not require). She reused `addCourse`'s two walkers
on her own. Costs: `==` where `!=` belongs (the loop condition is "keep walking while"); then the
`else` copied `addCourse`'s link line (`prev->next = new Node(id, p)`), put `virtual ~Course() {}`
inside the function, and wrote `delete Node(id, p)`; then `prev->next = prev` (shown printing CS101
forever); then offered `prev->next->next` (right) and `p->next->next->next` (one step too far, crash).
She said "I haven't used new anywhere" although `head = new Node(NULL)` and `new Node(c, p)` are her
lines: she does not recognise `new` in the middle of a line. "How unlink works" was answered with
before/after pictures and a run that crashes when the box is deleted without unlinking; after that
she wrote the full `else` correctly. Told to add `virtual ~Course() {}` to `Course` (Figure 1 has it;
without it g++ warns of undefined behaviour); not confirmed she did.

Later on 2026-12-22, `showall` and `calcGPA` also done, hers, run on her laptop / verified.
`showall`: first `p.display();` (`.` on a pointer, and a box is not a course); fixed to
`cout << *p->data << endl;` (the sheet's described way, with the missing `*`). Her own test `main`
first called courses as temporaries and `showall()` without an object. She asked how the list is
ordered: answered with character codes (digits < capitals < small letters; `"CS99"` sorts after
`"CS150"`), run through her own `addCourse`. I wrongly told her a third course was above her
screenshot; her `main` had only added two. `calcGPA` (79.5 for the 3-course test, 0 when empty, 73
after a drop): costs were a missing `p = p->next` (infinite loop), a single total (477), then
`p->showall();` because I wrote "the line at the end of your showall loop" (say the line itself),
then no empty check (`-nan`). "Polymorphically" explained as the three-step rule applied to
`calcTotalScore`.

**Q1 left: step 9, the menu `main` (in progress 2026-12-22/23).** She changed `dropCourse` to
`const string&` so `dropCourse("SC12")` compiles (explained with copy / `&` / `const&` table and runs;
she then asked whether adding a copy constructor would let her drop `const`: no, shown by test).
Her `showall` now uses `p->data->display()` and her `display`s end with `endl`. She had **forgotten
`switch`**: re-taught from scratch with a drink example (if-chain table, break fall-through run,
`case 1;` error, no strings, braces). She asked how a switch handles three course types: nested
switch on a type number; she then noticed the scores have different names (answered: constructor
arguments match by position, prompts differ, so read scores inside each inner case), and that the
inner `default` only fires after ID/name/credit (answered with a re-ask `do-while`, `||` vs `&&`
table; told it is optional, not in the sheet). Scope bit her again: she declared `type`, `id`, etc.
inside the `do { }` and used them after it ("not declared in this scope"); tied to "parameters die at
`}`". First full menu (2026-12-23) has: missing `}` closing the `do`; `Schedule s;` inside the loop
(shown: show prints nothing); no `break;` after case 1's inner switch (falls into drop); case 4
throws away `calcGPA()` and falls into default; no case 5 (default prints "Exit." for any wrong
number); menu text without a final `\n`. **Ignored three times so far:** inner case 3 still does
`new SeminarCourse` (should be Lab), `double credit` (should be `int`), and `virtual ~Course() {}`
still missing. She also never answered two quick checks (which of `f("AB")`/`g("AB")`/`f(name)`/
`g(name)` compile; the switch fall-through output for n = 1, 3, 5): she skips check questions when
she has code to send, so ask them again once the code is done. `cin >> name` reads one word only
(shown breaking on "Programming Design"); offered `getline`, not taken up.

**`virtual`, the long-standing weak spot, went from inverted to 12/12 on 2026-12-21.** First answer
had it backwards (with virtual = base version). Two separate gaps, found from her wrong cells:
(a) she read "without virtual" as "always the base" instead of "the written type", and (b) she did not
see that a `const Shape& s` parameter *is* the caller's object. Also, she did not know what "without
virtual" literally meant (same program, one word deleted) until shown the two lines side by side.
What fixed it: a three-step procedure filled in as table columns per call: **1. written type,
2. real object (for a `&` parameter, whatever was passed in), 3. virtual in the base? yes -> 2, no -> 1.**
On a fresh `Vehicle`/`Car` check (direct call, base reference, function taking `const Vehicle&`) she
filled all four columns of all three calls correctly. One correct check, not yet retested later:
recheck when the list calls `p->data->display()` through `Course*` (same rule with a pointer).

### New semester — classes and constructors (from 2026-09-21)

She told me on 2026-09-21 she is in the new semester "even though I haven't
passed the last one". The 2026-09-11 exam result is not recorded anywhere else.
The branch now follows the autumn course: classes, constructors, operator
overloading. Her own description: she gets the main idea but cannot write it.

| Assignment | Curriculum file | State |
|---|---|---|
| `Complex` class | `Complex_Class_.md` | In-class start was hers and compiled clean (constructor + copy constructor, `public:` in the right place, `a.real` used correctly). The rest I wrote when she had 20 minutes to the deadline — **not evidence of her understanding**. The four check questions I set (what is a data member, where does `area()` get `radius`, two objects = how many `radius`) were never answered |
| `MyString` class | `String_Class-_copy_constructordestructor.md` | Step 1 posed (explain `new char[1]`, she writes the default constructor). No answer; she moved on |
| `Fraction` class | `Fraction_Class_photo_1.md` | **Guided phase done 2026-10-16/17.** She wrote all five pieces (`gcd`, `simplify`, constructor, `display`, `operator+`); the assembled program compiles with `-Wall` and reproduces both on-screen mains (`1/2`, `1 1/2`, `1`; and `1/2`, `2`). **Not yet evidenced as understood:** no independent exercise given. Rounds per piece are below |

Verified small facts from this stretch: she correctly kept `real`/`imag` apart
from the constructor parameters `a`/`b`; she asked to drop `<iomanip>` and
`cout.precision(2)` with `fixed` was checked to give identical output; her one
attempt to add a default-argument constructor put it **outside** the class as a
new line (error: no type) instead of editing the existing one — the same
write-it-again-instead-of-edit pattern recorded earlier.

**Linked list and bank account, 2026-11-05 to 11-16 (details in `Linkedlist_Node_task.md`,
`BankAccountInheritanceProblem.md`).** Linked list: she wrote, with the compiler checking each
round, `Linkedlist()` (`Head=new Node;`) and the two-letter constructor (correct after two
typos), and `display()` (correct structure, two logic slips fixed: the walker must start at
`Head->getNext()`, and print before moving). `length()` is one word from correct
(`getData` where `getNext` belongs) and was not resent. Recurring slip: putting a `char`
where an address is expected (`setNext(d)`, then `Head->getData()`), and once she asked whether
`Head->getNext()` would be B, holding the model where Head is the first letter rather than an
empty head node; settled from her own constructor code. Bank account: new topic (inheritance,
`virtual`); the sheet omits `virtual`, which check 3 needs. **On 2026-11-16 she asked me to
write the whole program and I did (`Bank.cpp`, sent as a file, not committed). That is
tutor-written, not evidence she can write it.** She said they would extend it in class that
day, so the next step is to walk through it with her and have her write the pieces herself.

**MIDTERM: Thursday 2026-11-19 (stated 2026-11-16, three days away).** Scope per her: the
syllabus list in `Syllabus_Class_and_Objects.md` (1.1 classes, 1.2 overloading member functions,
1.3 constructors, 1.4 copy constructor, 1.5 destructor, 1.6 `this`, 1.7 linked list) plus operator
overloading and inheritance. **Format unknown; ask.** Taught on 2026-11-18 (see the cram-day block below): destructor, `this`, const members,
initializer list, operators, inheritance. Still untaught: overloading member functions, deep-copy copy constructor. Plan agreed in outline: day 1 finish `length()` then destructor and
`this` (the linked list gives a natural destructor); day 2 copy constructor and the `Fraction`
operators `=`, `+=`, `<`, `++`, `[]`; day 3 inheritance review and mixed trace practice. She
has said her time is short, so keep messages brief.

**Cram day 2026-11-18 (the day before the midterm), what she did and where it stayed shaky.**
Result of the midterm itself: not reported to me yet. Her answers below are her own unless stated.

| Topic | Evidence | Still shaky |
|---|---|---|
| Constructor and destructor order, blocks | Right after one correction (she missed that an inner block's object dies at its own `}`) | **Forgets the destructor lines** in a trace: first answer omitted them in 3 of 5 traces. Rule that helped: list every object with "born / prints / dies at", and `destroyed` lines = `created` + `copy` lines |
| Copy constructor (`T b(a)`, `T b = a`, pass by value, return by value counted per the slide; elision shown) | Right on the pass-by-value and return cases | Counted a copy for a `T&` parameter twice; counted a `C` for plain assignment `p3 = p1` once. Constructor chosen by argument **type** (`c(a)` is the copy constructor), not just argument count |
| `this`, name shadowing | Final nested trace right (8) | Mis-read direction of `=` once (`x = this->x`) and treated a bare `x` as the field once. What works: write "parameter" or "field" next to every `x` |
| `const` after the parentheses | Right on the exam-style question including the trap (`show()` not const) | Had not noticed it before; it is in her Complex/Bank/String sheets |
| Initializer list | `const` field only via the list (after one miss); declaration-order rule right on the second try | Wrote list order the first time |
| Operators | member vs friend, `<<`/`>>` signatures, `operator=` chain, return types 5/5, prefix/postfix `++` after one swap of old/new | Guessed `=` can be a friend (it must be a member). Swapped old/new values of `++a`/`a++`; fixed by tracing plain `int` first |
| Inheritance | Private base member not usable (right); base-first construction right on `Dog`; the `X, Y, Z` three-level trace right on the third attempt | First attempt wrote only `Z+` and invented `destroy z` lines; needed the Vehicle/Car walkthrough. Asked how to know when a destructor runs (answered with the scope rule) |
| `virtual` | Column "with virtual" right | **Not secure.** Asked three times what it does. "Without virtual" column wrong: she wrote both versions printing (`... woof`). The follow-up (array `zoo` reordered) was never answered |
| `.` versus `->`, `<<`/`>>` bodies | Explained when she asked | `->` is new to her in this form |

Not touched that day: the linked list (her `length()` still has `getData` where `getNext` belongs),
the `Complex` re-teach, `MyString`. She twice said she saw the answer in her typing bar before
answering, so one multiple-choice answer was discarded as evidence; ask her to answer in her own words.
She received `MIDTERM_BRIEF.md` (committed) and a combined text file of all this semester's sheets
and lectures (made in the scratchpad, not committed), and a one-screen cheat sheet minutes before the exam.

**2026-11-26, new in-class task (photo of the teacher's screen; Dev-C++ 5.11 with TDM-GCC 4.9.2 confirmed).**
Quote: "please add object member: opendate for your creditaccount (derived) // complete its
constructors & destructor // display possible information on the screen"; `main` is
`creditaccount a(..); a.display(); return 0;`. The base `display()` already prints the balance and then
calls `opendate.print();`. The teacher said **no virtual**. I do not yet have her full file (the `Date`
class, the base `Account`, her `creditaccount`); ask her to paste it so her own names are kept. Plan:
(1) add the `Date` member, (2) constructor with an initializer list for base and member,
(3) destructor, (4) `display()`. Construction order: base, then members, then the derived body; destruction
in reverse. Guide one step at a time.

**2026-11-30, the full written version of that task arrived** (three photos of the sheet plus the teacher's
example program): `curriculum/Bank_ObjectMember_task.md`. It asks for `Account` with `Date openDate`,
`SavingAccount`, `CreditCardAccount` with `Date dueDate`, **one trace line in every constructor and
destructor**, constructors with member initializer lists, six `main` checks (including accounts inside
`{ }` blocks and a copy-construct of an account) and a Section 7 table of the observed construction and
destruction order ("complete and show me"). What was built on 2026-11-26 (`Bank_opendate*.cpp`, tutor-written,
in the scratchpad only) is a smaller earlier version and does not meet this sheet. Deadline not known; ask her.

**2026-12-14: the exam is on Thursday (2026-12-17) at 13:30, by her words "I have only three days".** She
thinks the paper is 10 single-choice questions (20 points), then write-out-the-result and fill-in-the-blanks, then write code (points of parts 2 and 3 unknown).
She also sent `curriculum/Mid.pdf`, the **Mid-Term Quiz (2026-11-17)**: it shows the four-part format exactly
(choices, write out the running result, fill in the blank, programming) with the answers checked in `Mid.md`.
The teacher's own remarks on that paper (from a summary of the class recording she pasted on 2026-12-15) are in
`Practice_paper_single_choice_photo.md`; the points that change the plan: **the final's last programming question is about a
class template** (write at least `template <class T>` for 1 point), destructors are the thing students forget to
trace, object members are built before the class body, linked lists are always head-node lists. The audio itself
could not be transcribed here (no speech model; Hugging Face is blocked in the session), so none of it is committed. She started
sending photos of a **previous exam paper** shown in class (`curriculum/Practice_paper_single_choice_photo.md`;
single choice, 14 questions of 2 points, then presumably other parts). Questions 4 and 5 are on **public,
protected and private inheritance and the default for a `class`**, which have not been taught to her yet.
Open threads she left behind in December classes: bank `main` with blocks (step 7), the `Point` class for the
shapes task, the two-array template `add` and the C-string overload, and unanswered multiple-choice questions on
`Animal` (pure virtual), `maxOf` (template) and the three on the new paper. She is receiving photos from class
without a message; treat each as "teach and test this".

**2026-12-15:** she says the class has **covered abstract classes and polymorphism** (consistent with the shapes
homework and the previous exam paper). She also sent `curriculum/Practice_on_class_Template_1.docx` (a `vector<T>` class
template practice; the teacher said the final's last programming question is about a class template) with a compiled
reference solution in its `.md`, and a code kit of eight memorize-by-heart patterns (class and operators, inheritance with
object members, virtual and pure virtual, head-node linked list, a class that owns `new` memory, function template with an
overload, class template) built and checked in the session scratchpad, sent to her as a file and not committed.
Her answers in this stretch: almost none to the multiple-choice and trace questions I posed on 12-14 and 12-15, so
her actual level on the paper's topics is unmeasured.

**2026-12-15, a Part I quiz page for her** (an artifact, link lives nowhere else):
https://claude.ai/artifact/EyQmV7ANgnmb6HqNf5mow6 . 136 multiple-choice questions in 12 topics (classes, constructors,
copy constructor, destructor, this/const/overloading, operators, inheritance, polymorphism, templates, linked list,
what-does-it-print, miscellaneous), written by me and **each answer checked by compiling or running the code (167 checks,
all pass)**, with a Russian explanation per question. She picks an answer, writes why in her own words, then sees the
explanation and rates herself "understood / not quite". Her answers and reasons are stored in the page's database
(collection `answers`, one document per question: `picked`, `right`, `correct`, `why`, `understood`, `tries`); read them with
the `ArtifactData` tool (`list` on collection `answers`) to see which topics are weak and what she writes as reasons. The
question bank itself is the published file `bank.json` of that artifact (answers shuffled at build time).

**Fraction, what each piece cost her (so the next session aims at the real gaps):**

| Piece | What went wrong, in order | What fixed it |
|---|---|---|
| `gcd` | Guessed "if a > b the gcd is a" (disproved with her own worksheet row `1562 33 -> 11`). First loop never used its counter and left it uninitialised; two conditions but on the wrong things | Worked example by hand; then she chose to count **up** and overwrite `result`, which also works. Asked unprompted whether two conditions were needed (yes, `&&`) |
| `simplify` | Used the constructor's parameter names `num`/`den` inside a different function (not in scope); then added an `if` **after** the division with no braces, so `denominator = 0` ran for every fraction | She fixed the guard correctly on the third try: check `result != 0` **before** dividing, both lines in braces. Surfaced a real hole: her `gcd(0,1)` returns 0, so the default `Fraction c;` crashed with a division by zero |
| constructor | Left a debug `cout` in; called `simplify (num, den)` as if it took arguments | Method vs ordinary function: a method sees its own fields, so empty parentheses |
| `display` | Whole part by subtraction (right only for 3/2); printed the same variable twice; last branch printed the denominator; no `endl` | Whole part = `/`, remainder = `%`; all four fixed over two rounds. She folded `denominator != 1` into the second branch herself, a valid alternative to the order I had proposed |
| `operator+` | Added tops with tops and bottoms with bottoms; results computed and thrown away; no `return`; then returned text `newNum'/'newDum` | See below |

**The real gap on `operator+` is translating a hand calculation into code
names**, not the maths. She knew how to add fractions. What worked: do one
example by hand, then a table mapping each number in it to its code name
(`a.numerator`, `b.denominator`...). Even then she mixed `a.`/`b.` once, and her
line passed all three on-screen examples **by coincidence** (numerators of 1
make the swap harmless); it failed `1/2 + 2/3`. She then named the rule herself:
"крест накрест" (cross-multiply). Her final `return Fraction (newNum,newDen);`
is correct and more compact than the two-line form I had suggested.

**Correction, 2026-10-22: the mixed-number output on the teacher's screen is `1u1/2`, with a
letter `u`.** I had read it as a space hidden by the mouse cursor and told her `1 1/2` many
times, so her `display()` prints a space. The later photo shows the `u` with nothing covering
it. She typed `'u'` herself in her `operator<<` attempt, so she read the screen more carefully
than I did. What the teacher wants is not stated; the screen says `u`.

**She asked to use her own method and was right to.** When I told her to
discard her LCM line (`a.d / gcd(a.d, b.d) * b.d`, which was correct) in favour
of mine, she said "это ты объяснил свой метод же". I checked both methods on five
sums: identical results. Rule for next time: **if her route is valid, follow it.**

Questions she asked unprompted, all good ones about structure rather than
syntax: why the constructor body is outside the class; whether `if` needs a
loop; whether `simplify` is called automatically; whether it matters where
`simplify` sits in the file. I got one of those wrong first: I said `gcd` must be
above the class, which was too strong. The real rule, tested over four file
orders: a name must be declared before its first **use**. Anything declared in
the class (`simplify`, constructor, `display`, `operator+`) may be defined in any
order below it; `gcd` is not declared there, so it must precede `simplify`'s body.

Open weakness inherited from this work: **`0/1` prints `0/1`, not `0`** (not
specified on screen, left alone), and her `gcd` returns 0 when the first number
is 0.

How she asked to be taught on class work (her words, 2026-09-21 and 10-16):
**do not give the finished program; guide one step at a time and go on only
when she says so; do not change her variable names; do not make it too
clever.** Under a deadline she will still ask for the answer outright, as she
did on exam day; then give it but flag that it is not evidence of learning.

### Covered, with evidence (she wrote working code or answered checks correctly)

| Topic | Evidence |
|---|---|
| Pass by value vs. reference, `void` vs. typed return | Session 1: explained, then confirmed via `swap`/`gcd` below |
| `swap(int&, int&)` | Session 1: written from scratch across 3 corrected rounds (missing `int` on refs, overwritten value before the temp copy was used, `int`/no-`return` header mismatch) — final version fully correct |
| `gcd(int, int)` (subtraction) | Session 1: written from scratch across 2 corrected rounds (redundant condition, unnecessary `&`, forgot to capture return value) — final version fully correct, traced by hand (GCD(25,75)=25) |
| Print array with loop | Handwritten, corrected after 2 bound errors |
| Search element (bool flag + `break`) | Handwritten, corrected after a stray `=`/`==` and a flag-reset bug |
| Sum/average of positives, incl. "none found" edge case | Handwritten, corrected after using the loop index as the positives-count |
| Max/min in array | Handwritten, corrected after initializing to 0/1 instead of `arr[0]` |
| Reverse array in place (two indices) | Handwritten, corrected after an overwrite-instead-of-swap attempt |
| Insert into sorted array with shift | Handwritten, heavily scaffolded — several rounds (inverted search condition, wrong shift direction) |
| Delete from array with shift | Handwritten, corrected after an inconsistent loop direction |
| Default arguments (`power`) | Compiled, corrected after a missing default and an `a *= a` mixup |
| Function overloading (`maxOf` ×2) | Compiled and run, correct on the second attempt |
| `prime()` | Compiled and run, corrected after several conceptual restarts |
| `lcm()` calling `gcd()` | Compiled and run, correct first try |
| Goldbach (uses `prime()`) | Compiled and run, corrected after a misplaced `break` and a no-op input loop |
| `perfectNum()` | Compiled and run, simplified from an over-built first attempt |
| Selection sort | Handwritten, corrected after brace-placement issues |
| Bubble sort | Handwritten, corrected after brace-placement issues |
| **Pointers** (8 taught portions: address/value, read/write via pointer, pointer into array, `*(p+1)` vs `*p+1`, printing a pointer, array/pointer equivalence, `p++`, pointers as parameters) | Every comprehension check answered correctly except one slip (`cout << p`), corrected immediately |
| Dynamic allocation (`new`/`delete[]`) | Both check questions correct |
| C-strings (`\0`, strlen/strcpy/strcat/strcmp, manual versions) | Checks correct |
| 2D arrays — reading and tracing | Checks correct, scored perfectly once "outer loop = row" framing given |
| Pascal's triangle | Asked to be shown code outright, declined twice; built from a verbal structure, corrected after 3 named bugs |
| `isPalindrome()` + POINTER_FUNCTION task 2 (m, m², m³) | 2026-09-06: wrote the whole program herself, all 3 previous bugs fixed. Compiles clean, outputs the correct 11 / 101 / 111. Saved `original` before the destructive loop **unprompted** — that is recurring mistake #2, handled correctly without a nudge |

### Measured result — practice paper №2, 2026-09-11, 9 / 16

**The only clean measurement in this whole record.** She sat it unaided and
confirmed unprompted that she revealed each answer only *after* committing
her own. Answers read back from the artifact db.

| Section | Score |
|---|---|
| I — multiple choice | **4 / 10** |
| II — tracing | **4 / 4** |
| III — completing code | 1 / 2 (III-2: one blank of three) |

**Section II is solid and that is the expensive section.** All four exact,
including whitespace in the triangle and the negative in `9 -1`. On II-2 she
wrote out the full recursion descent (`2+g(406)` … `4+g(0)`) rather than just
the total — 5 minutes and 48 saves on that one question. Two days earlier she
could not trace recursion at all.

**Section I is where marks go, and the pattern is sharp.** Misses: 17%5 given
as 3; `*p` called "an address"; `sizeof`/`strlen` inverted; stray `;` after
`for` plus loop-variable scope; `NULL` treated as true; `sizeof` of an array
parameter (the one genuinely new item). **She knows four of these rules — she
has explained two of them to me.** They were answered by eye with nothing
written down. Where she writes, 4/4; where she can point, 4/10. The gap is
method, not knowledge.

Actionable and told to her: spend twenty seconds computing on paper for MCQs —
long-divide `17 % 5`, draw `a b c \0` before answering `sizeof` vs `strlen`.
That single habit recovers roughly four of the six lost marks.

Still-live weak spot confirmed: **truth values** (`NULL`/0 as false) missed
again, third time across the record. And on III-2 she lost the array argument
in the recursive call (`sumArr(n-1)` instead of `sumArr(arr, n-1)`) — the same
two-parameter slip as `power(x, n)`.

### Exam-day session — 2026-09-11 morning, exam moved to 16:00

The exam was not Friday morning; she reported it at 16:00 with ~6 hours left.
Session plan agreed: write-from-scratch drill, since Section II showed tracing
is solid and the blank page is not.

**Struct program, cold, from a blank page — failed, and the failure is
informative.** Second time writing a program she had already written
correctly on 2026-09-06. What came back:

- `struct student[4] { ... }` — put the array size in the *type definition*,
  so `list` was never declared at all. Everything downstream failed to
  compile. This is a **type vs. variable** confusion, and it recurred within
  the same hour (`Student[j].average` instead of `list[j].average`). New
  entry for the recurring-mistakes list, and the most damaging one: it kills
  the whole program, not one line.
- `n < 3` for 4 students; `c < 4` over `score[3]`; `total` never zeroed
  (recurring #3, again); two `cout` after a `for` with no braces (recurring
  #4, again).
- What was right, unprompted: all struct fields and types, `char name[20]`,
  the trailing `};`, the nested input loop with two distinct indices, and
  `double total / 3` avoiding integer division. The parts she got right are
  exactly the parts she got right in September; the parts she lost are
  structural.

**Bubble sort — taught from zero, by hand first, and this worked.** She had
never been able to write one ("i dont know how to make a bubble sort").
Walked 5 2 9 1 pair by pair, asking one comparison at a time. She got every
step right: no-swap on (5,2), swap on (2,9) giving `5 9 2 1`, no-swap on
(2,1), and she identified unprompted that 1 had reached its final place.
Pass 2 she did in one move: `9 5 2 1`. **She can do the algorithm on paper.**

**Then the code failed anyway**, and the reason is a separate gap worth
recording: asked for the body of the `if`, she wrote `double max = ...`.
She reached for the *find-the-maximum* template — a program she knows —
because it is the nearest thing in memory to "sorting". Nothing in her code
moved anything. Named it for her: sorting is not finding, it is moving.

**Swap re-taught with runnable evidence.** Compiled and showed
`a=b; b=a;` producing `a=9 b=9` next to the three-line version producing
`x=9 y=5`. The two-glasses analogy. Recurring mistake #2, now shown rather
than asserted.

She then asked outright for the answer twice (`blya just give me correct
answer`) and was given the complete compiled program, plus the file itself.
Under exam-day pressure the guided route was costing more than it returned —
switching to give-then-drill was the right call and should be the default
for the rest of today only.

### Program cheat sheet — 2026-09-11, exam day

https://claude.ai/code/artifact/e19af8dd-7866-48ab-baf2-65ab35b8ff79

Fifteen program skeletons for the write-a-program section: array sum/average,
max/min, sequential search, bubble sort, the three-line swap, reverse, insert,
delete, C-string length/palindrome/vowels, 2D row sums, star triangle, prime
check, `swap`-by-reference + gcd + lcm, four recursive functions plus a
trace procedure, the full struct program, and a switch/ATM menu. Then her own
six recurring bugs as a pre-submission checklist, plus the MCQ habit and the
truth-values rule.

**Every one of the fifteen was compiled with g++ and run** — the output block
under each program is real output, not expected output. Worth preserving:
that property is what makes the sheet trustworthy, and a future edit should
keep it (rebuild and re-run rather than hand-editing a code block).

Not registered for republish wakes — the session gateway refused the
subscription, so nothing notifies this session if she edits or comments.

### Three artifacts published for her — links live nowhere else

**Cheat sheet (2026-09-10):**
https://claude.ai/code/artifact/23c08f35-4766-45a2-988b-658130369a6c

**Practice paper №2 (2026-09-11) — answers are readable by Claude:**
https://claude.ai/code/artifact/cafa9153-c48e-4125-b9af-e90fbdebca07 —
same format again, 16 new questions, published with `capabilities: {db: {}}`
so her answers persist server-side. Read them with the Artifact tool:
`action: read_db`, `db_op: list`, `collection: "attempt2"` on that URL.
Each doc is `{question, answer, revealed, at}`, one per question, ids
`I-01`…`I-10`, `II-1`…`II-4`, `III-1`, `III-2`. Verified the read path
works (returns cleanly, empty until she answers). **No wake notification
fires when she finishes** — the subscription could not be registered in
this environment — so she has to say so, then go and read.

Questions aimed at: `sizeof` of an array parameter (I-3), the stray
semicolon plus loop-variable scope (I-6, her own recent bug), a recursive
step of `n-2` rather than `n-1` (I-7), her own insert-with-shift (II-3),
and recursive array sum (III-2) — the exact task the session was on when
teaching stopped.

**Practice paper №1 (2026-09-11, exam morning) — answers NOT visible:**
https://claude.ai/code/artifact/6eb0b2ab-2911-46f0-b281-9d610ba0ae8e —
she asked for a test in the same format as the June mock. 16 fresh
questions across the same three sections, answers hidden behind a reveal
button with a self-marked tally. Every answer was verified by compiling and
running, not reasoned out. Questions were aimed deliberately at her known
gaps: a function that prints before returning (II.2), `switch` fall-through
firing twice (II.1), `*p + 2` vs `*(p+2)` (I.7), `&&` where the last paper
had `||` (II.3). **Her results on it are not known** — it was published and
the session had no further contact.

### Exam-eve cheat sheet — 2026-09-10

The cheat sheet itself:

Organised by the exam's four question types, built only from mistakes she
actually made this week, with honest markers per item (hers vs. seen on the
mock vs. already solid). Ends with an eight-point pre-submission checklist
of her recurring bugs. If a later session needs it, that URL is the only
place it lives.

Worth knowing for planning: **the mock paper has no "write a program from
scratch" section, but the real exam does.** She spotted this herself and was
right — an earlier read of mine implied the exam leans toward reading over
writing, which was wrong. The real paper has all four types: fill-in-blanks,
multiple choice, tracing, and three hand-written programs. Her week of
writing full programs targets the section the mock simply omits.

### Mock paper worked in full — 2026-09-10 (day before the exam)

She sent the whole paper as a `.docx` (`curriculum/mock_paper_2026-06.docx`),
which turned out to be the same document she had photographed — section I is
the 10 MCQs already done on 6 Sep. Sections II and III were new and are now
done in full.

**Section II (tracing, 4 programs, 7 points each):**

| Q | Her answer | Correct | Note |
|---|---|---|---|
| 1 | `6 6` | `6 6` | **Right first try, and she cleared the `switch` fall-through trap** (`case 3` has no `break`) |
| 2 | `70 3 10` | `10 7` then `70 3 10` | Every value right, including the reference semantics; she **omitted the `cout` inside the function** |
| 3 | `33` | `25` | Counted `a[2][1]=8`, which satisfies neither condition |
| 4 | — | `He!lo` | Not attempted; she asked to move on |

**Section III** (fill in the blanks: pointer-returning search, and Goldbach)
was given as worked answers with explanations, all verified by compiling.
Also flagged a genuine flaw in the paper itself: `findFirstGreater` is called
before it is declared and there is no prototype, so the code as printed will
not compile.

**The one gap that cost her real marks, worth leading with if there is any
time left:** she believed a function only *returns*, and did not expect it to
*print* on the way. She asked twice, and what finally landed was running the
same program with the function's `cout` deleted — the output then became
exactly what she had predicted. The rule she needs at the exam: when a
tracing question calls a function, open its body and check for `cout` inside;
that output comes before anything `main` prints on the same line.

### Second exam-format MCQ paper — 2026-09-06, page 1 of 4

She produced a new mock paper (10 MCQs, "3 points each", followed by a
"Write out the result" tracing section on pages 2–4 — **pages 2–4 not yet
seen, ask for them**). This is the second document in exam format after
`homework_on_pointers.doc` and is not in `curriculum/`.

First pass: 4 clearly correct (2, 4, 7, 9), 2 wrong (5, 6), 1 blank (3),
1 ambiguous (1), and 2 where she circled more than one option (8, 10).

After being given the missing rule and asked to redo — **without being told
the answers** — she self-corrected every single one she retried: 3 → B,
5 → C, 6 → 34, 8 → D, 9 → D, 10 → C. Page 1 is now fully resolved, 10/10
after correction. On Q1 she confirmed she counts `\t` as one character and
added `\0` to reach 6 — the reasoning is sound and she avoided the paper's
actual trap (counting `\t` as two); the question itself is ambiguous
between strlen (5) and bytes in memory (6), so she was given the
"look for the words length/strlen vs bytes/memory" tactic instead of a
verdict.

Pattern worth noting, and it is the strongest signal in this session: she
gets these right as soon as she has the rule, and she asks for the rule
rather than guessing. The failures were missing knowledge, not faulty
reasoning.

### New gaps this paper exposed

1. **`!` (logical NOT) was genuinely unknown**, and she had truth values
   inverted — said "0 is true and 1 false". Corrected: 0 is false, non-zero
   is true, `!` flips it. She then redid the question correctly.
2. **`cout << charPointer` prints the string, not the address** — she read
   `cout << s+2` as text arithmetic ("Hello+2"). The contrast with
   `int*` (which does print an address) is now stated but not yet drilled.
3. **`sizeof(array)` vs `sizeof(pointer)`** — still open, see above. Same
   family as her `&pointer` vs `&element` cluster from the pointer homework:
   an array is not a pointer.

### `homework_on_pointers.doc` — completed in full

The one document in exam format:

- **Tracing (6 programs):** 5 of 6 correct first try. Missed the no-braces
  trap — assumed an `if` was inside a loop when only one line actually was.
- **MCQ (19 questions):** 5 wrong, clustered on two things: precedence of `*`
  against `++`/`+=`, and `&pointer` vs `&element`.
- **Fill-in-blanks:** 2 of 3 (gave `&a[0]` where the address of element *i*
  was asked for).

All wrong answers were walked through individually afterward, at her request.

### Not verified / not started

- **Cold recall of `swap`/`gcd` at the start of session 2** was assigned but
  the transcript does not record her answer — treat this as **not
  re-confirmed**, not as evidence of retention. Worth a quick re-check.
- **`POINTER_FUNCTION.docx`** — three tasks:
  1. Five students (ID + score): sort by score, highest scorer, above-average
     list. No `<algorithm>` allowed. **Not started.**
  2. Palindromes: all *m* in 11–999 where *m*, *m²*, *m³* are all palindromes.
     **Fully done, 2026-09-06.** Code correct (see evidence table above),
     and the why-check is now answered correctly too: traced n=121 by hand
     (n/num/rev all correct across 3 passes) and correctly explained that
     `return rev==n;` would give `false` even for a real palindrome, because
     `n` is always 0 by the time the loop exits — `original` is what
     survives the loop's destruction of `n`. This is her recurring mistake
     #2 (losing a variable before it's needed) explained in her own words,
     not just avoided by luck. Minor cleanups pointed out, not yet applied:
     redundant `m>=11` in the loop condition, redundant `int m=11;` before
     the loop, unused `<cmath>` — cosmetic, not blocking.
  3. Bank account menu — pass balance by reference, no globals, loop until exit.
     **Not started.**
- **`20260610_struct_.docx`** — structs. **Started 2026-09-06, in progress.**
  Done so far, all written by her:
  - `struct Student` definition — correct after 3 rounds. Round 1 used
    `string name` and `int score[] = {A,B,c}`; round 2 wrote `cstring name`
    as if `cstring` were a type keyword (it isn't — she'd taken the word
    literally); round 3 correct with `char name[20]` and `int score[3]`.
    She got the trailing `};` right unprompted from the first attempt.
  - Input loop with **nested loops and two distinct indices**
    (`n` = student, `j` = score) plus a `sum` accumulator — 3 of 4 blanks
    right first try after one round where she'd used a single counter for
    both jobs and wrote `cin >> "prompt"` (cin/cout direction confusion —
    worth watching, it was a real conceptual mixup, not a typo).
  - `average` computed as `double sum` / 3 — she fixed the integer-division
    trap herself when pointed at it.
  - Output loop: written on her own initiative. Took 3 rounds on one line
    (`list[n].average`): round 1 wouldn't compile (`n` out of scope), round
    2 she fixed the scope by moving the line inside the inner loop's braces
    — which compiled but printed three other students' averages per
    student. Showing her the actual wrong output was what landed it; round
    3 correct (`list[i].average`, placed after the inner loop). **This is
    the recurring two-indices-doing-the-wrong-jobs mistake again** — worth
    leading with next time she has nested loops.

  **Verified by compiling and running** on the worksheet's sample data:
  input, average, and output all correct — 89 / 60 / 91 / 45, matching the
  expected output exactly.

  - **Bubble sort by average, descending** — she said outright she no longer
    remembered bubble sort (she wrote both sorts on 5 Sep; four days was
    enough to lose it). Re-taught from the stated structure plus a
    fill-in-the-blanks skeleton. Across three rounds she got the swap
    (`Student temp`, three lines) correct, the counters consistent, the
    `.average` on both sides of the comparison, and the semicolon. **The
    sort logic is now correct.** Only the loop bounds are wrong *relative to
    the 4-student array* — she has `c<6`/`b<5`, which is internally correct
    for a 6-element array but must be 3/3 for this worksheet.

  ### Where she actually left off, and the thing to fix first next session

  Partway through the sorting work she **retyped the whole program from
  scratch** instead of adding the sort to the file that already worked, and
  the rewrite silently reintroduced errors she had already fixed:
  `student list[6]` (lowercase type name), `double sum` declared *outside*
  the per-student loop so it never resets, `cin >> list[n].name >> ' ' >>
  list[n].id >> endl`, and 6 students where the worksheet has 4. She was
  told twice to go back to the working file and did not — a tiredness
  signal, not a comprehension one.

  **Resolved at the end of the session:** she asked outright for the working
  version ("send me how it should be, I don't understand your explanation"),
  so the complete program was assembled *from her own already-correct lines*
  and sent to her as a file — compiled and verified to output
  Wang 91 / Zhang 89 / Li 60 / Zhao 45. Not a handed-over solution: every
  line was hers, written earlier the same day; the rewrite had lost them.

  **Next session, start here:** she just needs to paste that file into a
  fresh project, run it, and check the order matches. ~5 minutes, then
  structs are closed and recursion starts. She does not need to hunt for her
  old file — it is superseded. Do not let her retype the program.

  **Still to do on this worksheet after that:** per-course averages,
  highest-average student, below-60 list, ID tie-break, and the optional
  invalid-score challenge — all droppable per the cut list in section 5.
  Output formatting also needs separators.
- **`20260617_recursion.docx`** — recursion. **Started 2026-09-09.**
  **Tracing is now unlocked** — this was a real breakthrough and the route
  to it matters more than the result.

  What did *not* work: analogies (queue, stack diagrams), instrumented
  program output, and asking her to produce a whole trace. Three attempts,
  three failures, ending in "I can't read the code and say what comes out."

  What did work, and what to reuse: **give her a mechanical 3-rule
  procedure and ask for exactly one line at a time.** The rules used were
  (1) check the `if`; true → base, write the value and stop; false → write
  the second line with the inner call left unresolved, (2) repeat one level
  down, (3) from the base, substitute upward. She then produced each line
  correctly on request.

  Two prerequisite gaps surfaced and were fixed on the way, both worth
  re-checking if she wobbles:
  - **She did not know what `return` does.** Taught from scratch,
    non-recursively: `return X` both hands back a value and ends the
    function, and the call site is *replaced* by the returned value.
  - **She thought `f(0)` was still being called** at the base and asked,
    reasonably, how anything could come back if it was zero. The fix was
    seeing that `return 1` exits before the second line ever runs — the
    `if`/`return` means only one of the two paths executes.

  She also asked, unprompted, how the machine "knows" the next `n` is 2.
  Answered by connecting to pass-by-value, which she has solid from session
  1 — each call gets its own copy — and shown empirically by printing `&n`
  per level. That landed.

  **Evidence:** traced `f(3)` (factorial shape) correctly with guidance one
  line at a time, then traced `g(3)` (`n + g(n-1)`, base `n==0` returning 0)
  **completely on her own, first try, descent and ascent both correct** —
  including correctly descending one level further than the previous example
  because the base condition differed. Verified by compiling: `g(3) = 6`.

  **Still to do:** she has only *read* recursion, never *written* one.
  Writing is the next portion, then the worksheet's own functions. Per the
  section 5 cut list: core only, not all nine.
- **`switch_statement_ATM_Simulator.docx`** — never opened. Low priority.
- **`palindrome_practice.docx`** — never opened. Low priority.
- Mixed revision / cold recall before the exam.

---

## 2. Her level

Strong on: pointers (unusually clean — 8 portions, no wrong answers beyond
one immediately-corrected slip), reading and tracing code, spotting what a
loop does. She reasons about *why* rather than pattern-matching; given a
correct rule she applies it to new cases.

Weaker on: assembling a program from scratch. She can almost always fix code
once told *where* the problem is, but the blank page is hard. Expect several
rounds of correction on any new program shape.

### Recurring mistakes — check these first, every time

1. **Loop bound when the body reads `arr[i+1]`.** Needs `i < n-1`, she writes
   `i < n`. Recurred across insert, delete, and bubble sort — the single
   most persistent error.
2. **Overwrite instead of a three-line swap.** Writes `arr[i] = arr[j]` and
   loses the value. Recurred in `swap` itself, reverse, insert, and bubble
   sort.
3. **Uninitialised local variables.** She half-believes locals default to
   zero (told this in class). Corrected explicitly, still recurs.
4. **Brace placement** — a statement lands inside the wrong loop. Recurred in
   `prime`, selection sort, and the pointer-homework trace question.
5. **`=` vs `==`** in conditions.
6. **Loop counter used as an accumulator.** Tried to use the `for` index as
   the count of positives.
7. **Type name used as a variable.** `struct Student[4]` in the definition,
   `Student[j].average` in the body. The type is the blueprint; the array is
   `list`. Twice in one hour on 2026-09-11, and it is the costliest of the
   seven because nothing compiles afterwards. Rule given to her: after
   `struct`, the type's name appears exactly twice in the program — the
   definition and the declaration `Student list[4];` — and never again.
8. **Reaches for the nearest remembered template instead of the needed one.**
   Asked for a swap, she wrote find-the-maximum. Check that her code actually
   *moves* something when the task is to move something.

9. **Forgets destructor output in a trace** (blocks, function ends, `main`'s `}`), and adds
   output that nothing prints (`destroy z`, values of numbers). Only `cout` lines print.
10. **Pass by reference counted as a copy**, and plain assignment counted as a copy
    construction. Look for `&` in the header; a type before the name means "new object".
11. **Reads a bare `x` as the field when a parameter has the same name.** Label every `x`.
12. **Gives one answer where the question has several** (multiple choice with two right
    options, "two columns"). Say how many answers are expected.
13. **Takes the suggested reply in her typing bar as her answer.** Ask for her own words.

### Older pattern (from session 1, still worth watching)

The variable in the loop condition and the variable actually changing in the
body drift apart (seen in an early diamond attempt and the Armstrong number
exercise). Less frequent now, but was the dominant error early on.

---

## 3. How to teach her — she asked for this explicitly

- **Explain before testing.** She pushed back, correctly, on being handed a
  quiz question as first exposure to a concept. Teach the rule, then check.
- **Small portions with one check each.** Not walls of text. This is what she
  named as working, and the pointer block (8 short portions, all correct) is
  the evidence it does.
- **Never hand over complete code.** She noted herself that copying teaches
  her nothing — the one time it happened (Pascal's triangle, first pass) she
  said so. Give the structure in words, let her write it, then debug.
- **Point at the error, don't fix it.** Name the *kind* of error and roughly
  where; let her find it. She asked for this directly.
- **Photos only for genuinely new material.** For small repeat fixes she
  says what she changed and that's taken on trust — she asked for this to
  save time and it has worked fine.
- Interactive multiple-choice drilling works well for rules and traps —
  confirmed again 8 Sep: when she said she wasn't understanding structs, a
  blank-form analogy plus five lettered multiple-choice questions got 4/5,
  and the one she missed was exactly the one that mattered (she thought
  sorting swaps only the `average` field, not whole records). Use this
  format when she says she's lost; it locates the gap far faster than more
  explanation does.
- **Analogies land better than code for a new concept** — *but only for
  what a thing IS, not for how to do it.* The struct clicked as a blank
  paper form. Recursion did **not** click from analogies at all; what she
  needed there was a mechanical step-by-step procedure. Rule of thumb: use
  an analogy to answer "what is this", give a procedure to answer "how do I
  do this".
- **When she says she can't do something, ask for one line, not the whole
  thing.** Repeatedly asking for a full trace failed three times; asking
  for a single line at a time worked immediately and got her to a correct
  independent trace within a few exchanges. This is probably the single
  most useful thing learned about teaching her.
- **Check the prerequisites before blaming the topic.** Her recursion
  block was stuck on not knowing what `return` does — nothing to do with
  recursion. She has used `return` correctly for weeks without having the
  model for it. Expect more of these: assume nothing is known, ask early.
- **She retypes whole programs from scratch instead of editing.** This
  reintroduces bugs she already fixed and burns her energy. Watch for it and
  redirect her to the working file — and note that when tired she may not
  act on that redirection even when told twice.
- **Her client auto-suggests a reply in the input box, and it can contain the
  answer to a check question.** She flagged this and does not want it. It is
  the app's own suggested-reply feature, not something a session emits, so it
  can't be turned off from here — work around it instead: make check
  questions require a trace, a table, or written code rather than a
  one-sentence rule, so a suggested one-liner can't stand in for her own
  reasoning. A question a suggestion has already answered is spent — replace
  it, don't re-ask it.
- Tutoring language is Russian; she switches to English freely. Follow her lead.
- Sessions have run long. Short portions and real breaks work better than
  pushing on — quality drops off noticeably when she's tired, and stopping
  at a clean point has consistently been the better call.
- **Watch for distress, not just errors.** She had one moment of acute
  distress (feeling "too stupid," planning to skip sleep/food). The right
  response was to stop teaching content, address the distress directly with
  concrete counter-evidence, and only resume once that was settled.

---

### Added 2026-11-18 / 2026-11-26

- She asked for **exercises and test questions in English** (she studies in English); explanations stay in Russian.
- She asked to be given the **whole program**, not fragments, "so I can look at it".
- A **table to fill in** (object / born / prints / dies at; or call / with virtual / without) works far better
  than free text; she answers tables correctly more often than prose.
- When she says "I don't understand how to read this", walk the **same example line by line in numbered steps**
  on a different example, then re-ask the original. Telling her what something is *like* (e.g. `virtual` "like
  const") did not help her; what it *does* mechanically did.

### Added 2026-12-21

- A **with / without comparison table** of outputs did not teach her `virtual`: she read it back
  inverted. A **procedure with one column per step** (written type, real object, then the answer) did,
  on the next try. Same lesson as recursion: give "how to decide", not "what the results look like".
- Wrong cells are diagnostic: each of her two wrong cells came from a different missing idea. Name
  each gap separately rather than re-explaining the whole topic.
- She writes in English in this project; answers in English have worked fine.

## 4. Exam format (from her, not written in any document)

Four kinds of question:

1. Fill in the blanks
2. Multiple choice
3. **Read a program, write what it prints** (tracing)
4. Write a full program

ASCII appears in both the MCQ and the tracing sections. Covered informally
(`'A'`=65, `'a'`=97, `'0'`=48, the 32 gap, `cout << 'A'` vs `cout << (int)'A'`)
but never drilled — worth a few practice questions.

### Official syllabus she typed out (exists nowhere else)

1. Data Types & Variables — 1.1 Data Types, 1.2 Variables & Constants
2. Operators — 2.1 Arithmetic, 2.2 Logical
3. Selection — 3.1 Statements, 3.2 If, 3.3 Switch
4. Loops — 4.1 While, 4.2 Do-While, 4.3 For & Nested, 4.4 Break & Continue, 4.5 Practice
5. Compound Types — 5.1 Arrays (5.1.1 Sequential Search, 5.1.2 Bubble Sort, 5.1.3 C-strings), 5.2 Pointers, 5.3 Dynamic Allocation
6. Functions — 6.1 Basics, 6.2 Argument Passing, 6.3 Overloading, 6.4 Default Arguments

The official list stops at Functions, but the worksheets include structs and
recursion, and she confirmed both are still in scope for the retake. Note the
syllabus specifies **bubble** sort where the worksheets use **selection**
sort — both have now been taught.

---

## 5. Time left, and the risk

As of Tuesday evening 8 September, what is actually left:

| Day | Time |
|---|---|
| Tue 8 Sep (evening, in progress) | whatever remains of tonight |
| Wed 9 Sep | ~1.5 hours |
| Thu 10 Sep | less than an hour |
| **Fri 11 Sep** | **EXAM** |

Roughly 3–4 working hours total. Recursion is still completely untouched.
That does not all fit, and she has been told so plainly.

**Agreed cut list — this is the plan, not a suggestion:**

1. **Finish struct sorting** (she is mid-flow, ~15 min).
2. **Recursion** — the single biggest risk, a whole exam topic never opened.
   Core only: base case vs. recursive case, two or three functions, and
   hand-tracing a call stack (examinable in both the MCQ and tracing
   sections). Do not attempt all nine worksheet functions.
3. **Tracing practice** — pages 2–4 of her second mock paper. Highest value
   per minute: tracing is a whole exam section and it is her strongest skill.

**Dropped, deliberately:** `POINTER_FUNCTION` tasks 1 and 3, the ATM/switch
worksheet, the extra palindrome worksheet, the struct optional challenge,
and — if time runs short — the struct worksheet's three "added functions"
(course averages, highest student, below-60 list). Those three are simpler
than the sorting she will already have done and are the same shape.
