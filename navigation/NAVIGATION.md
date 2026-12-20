# Navigation

A quick map of this branch's structure, kept up to date as content is
added. This is a manually-maintained substitute for an automated
code-graph tool (graphify) — that needs local system tooling this
environment doesn't reliably have, so we're doing the cheap version by
hand instead. See CLAUDE.md's "Repo navigation map" section.

## Read first, every session

1. `CLAUDE.md` (repo root) — working rules for this branch
2. `handover/HANDOVER.md` — where teaching left off, her level, what's next
3. This file

## Current structure

```
/
├── README.md              — subject overview
├── CLAUDE.md               — rules for sessions working in this branch
├── handover/
│   ├── HANDOVER.md         — live progress record, updated after every session
│   ├── MIDTERM_BRIEF.md    — self-contained summary for handing to another AI tutor (2026-11-17)
│   ├── KIT_EXERCISES.md    — from-scratch exercises for the eight code-kit patterns plus nine semester tasks (2026-12-17)
│   └── KIT_SOLUTIONS.md    — compiled reference solutions to the nine semester tasks B1-B9 (2026-12-17)
├── navigation/
│   └── NAVIGATION.md       — this file
├── curriculum/             — course worksheets, the syllabus and the goal
├── transcripts/            — full tutoring conversation history
│   └── images/             — photos of handwritten work, referenced by transcripts
└── archive/                — superseded planning docs, kept for history only
```

## curriculum/

The course worksheets. Filenames are dated `YYYYMMDD` by class date. These
are the authoritative source of what has to be learned — don't substitute an
invented curriculum for them.

Every file has a same-name `.md` companion (see CLAUDE.md's "Curriculum file
formats" section) — **read the `.md`, not the original**, unless a
discrepancy comes up, Wifey mentions something the `.md` doesn't cover, or
she explicitly asks to check the original. The originals stay as source of
truth and for her to view directly; don't re-extract them once the `.md`
exists.

| File | .md companion | Topic | Status |
|---|---|---|---|
| `20260402_if-else_statement.docx` | ✅ | If/else | Covered |
| `20260412_while_loop1.docx` | ✅ | While loops | Covered |
| `20260414_while_loop_2.doc` | ✅ | While loops 2 | Covered |
| `20260416_for_loop.docx` | ✅ | For loops, GCD | Covered |
| `20260420_nested_loop_2_.docx` | ✅ | Nested loops, patterns | Covered |
| `20260427_Array_Basics__.docx` | ✅ | Arrays: search, sum, max/min, reverse, insert, delete, sorting | Covered |
| `20260518__2-dimension_array.docx` | ✅ | 2D arrays, Pascal's triangle | Covered |
| `20260529_function_definition_and_calling_basic_2.docx` | ✅ | Functions, GCD/LCM | Covered |
| `20260612overloaded_function_.docx` | ✅ | Overloading, default arguments | Covered |
| `homework_on_pointers.doc` | ✅ | Pointers — exam-format practice: blanks, MCQ, tracing | Completed in full |
| `POINTER_FUNCTION.docx` | ✅ | 3 tasks: student sorting, palindromes, bank menu | Task 2 (palindromes) done; 1 and 3 not started |
| `20260610_struct_.docx` | ✅ | Structs | In progress |
| `20260617_recursion.docx` | ✅ | Recursion | Not started — largest remaining topic |
| `switch_statement_ATM_Simulator.docx` | ✅ | Switch / ATM | Not started, low priority |
| `palindrome_practice.docx` | ✅ | Extra palindrome practice | Not started, low priority |
| `mock_paper_2026-06.docx` | ✅ | **Full mock exam paper** — MCQ, tracing, fill-in-the-blank | Worked through in full |
| `Complex_Class_.docx` | ✅ | **New semester** — classes, constructors, copy constructor, `const` members | Just started 2026-09-21 |
| `String_Class-_copy_constructordestructor.docx` | ✅ | **New semester** — `MyString`: `new[]`/`delete[]`, `char*`, 7 member functions | Started 2026-10-08 |
| `Fraction_Class_photo_1.jpg`, `Fraction_Class_photo_2.jpg` | ✅ (`Fraction_Class_photo_1.md`) | **New semester** — `Fraction`: private `simplify`, `friend operator+`, mixed-number `display` | Started 2026-10-16. Two classroom-projector photos, no worksheet |
| *(pasted code, no file)* | `Linkedlist_Node_task.md` | **Linked list** — teacher's `Node` and `Linkedlist` skeleton; write the four `Linkedlist` members | Received 2026-11-05. Seven open points flagged in the `.md`, chiefly whether the head node carries data |
| *(screenshot, not committed)* | `Syllabus_Class_and_Objects.md` | **Midterm scope**, Thursday 2026-11-19: items 1.1–1.7, plus operator overloading and inheritance | Received 2026-11-16. Exam format unknown. Includes a coverage table: destructor and `this` not yet taught |
| `linked_list.docx` | ✅ (`linked_list.md`) | **Singly linked list with a head node**: terminology and the 13-operation list (`insertAt`, `removeAt`, `clear`, destructor...) | Received 2026-11-16, syllabus 1.7. No signatures or `main`; `pos` base not stated |
| *(.ppt not committed)* | `Chapter_I_objects_and_classes.md` | **Lecture deck, part I (90 slides)**: `this` pointer, const members, initializer list, destructor with `new`, deep copy, practice questions | Syllabus 1.1–1.6. Deck withheld: first slide names the lecturer and the school |
| *(.ppt not committed)* | `Chapter_I_operator_overloading.md` | **Lecture deck, part II (31 slides)**: friends, operator overloading rules, member vs friend, `=`, `<<`, `>>`, `++`/`--` | The lecture behind the `Fraction` assignment. Deck withheld, same reason |
| `constructor.pdf` | ✅ (`constructor.md`) | **Slides 4–4.1** — constructors, default constructors | Syllabus 1.3. Received 2026-11-16 |
| `copy_constructor.pdf` | ✅ (`copy_constructor.md`) | **Slides 4.3** — copy constructor, when it is called | Syllabus 1.4. The slide says `return A;` calls it; modern g++ elides that call, flagged in the `.md` |
| `deconstructor.pdf` | ✅ (`deconstructor.md`) | **Slides 4.2** — the destructor | Syllabus 1.5. File name misspelt; slides say destructor |
| `overload.pdf` | ✅ (`overload.md`) | **Slides 3.6–3.7** — overloading and default arguments of member functions | Syllabus 1.2. `o.add(3,4.5)` on the slide is actually ambiguous |
| *(PDF not committed)* | `construction_of_linked_list.md` | **Linked list case study**, plus the teacher's `node`/`linkedlist` code and the insertion/deletion steps | Syllabus 1.7. PDF withheld: each slide carries the institution's emblem. Insertion and deletion are the likely next exercises |
| `class.pdf` | ✅ (`class.md`) | **Lecture slides, ch. 3** — defining a class, access labels, data hiding, defining objects | Received 2026-11-16; syllabus item 1.1. The PDF here is a re-rendered copy with the original properties removed (they held a real name). Five slide-versus-compiler points flagged in the `.md` |
| `BankAccountInheritanceProblem.docx` | ✅ | **Inheritance** — `Account`, `SavingAccount`, `CreditCardAccount`; overriding `withdraw`; base-class pointer | Received 2026-11-16. Not started. Six open points flagged in the `.md`, chiefly that `virtual` is not mentioned but is required |
| *(3 photos, not committed: logo)* | `Bank_ObjectMember_task.md` | **Object members, constructors and destructors** — the same bank hierarchy with `Date openDate` in `Account`, `Date dueDate` in `CreditCardAccount`, a trace line in every constructor and destructor, six `main` checks and a Section 7 order table; includes the teacher's example program | Received 2026-11-30. Not started. Sheet gaps and the example program's differences are flagged at the bottom of the file |
| *(1 photo, not committed)* | `Polymorphic_shapes_task.md` | **Polymorphism** — base class `shape`, derived `circle` and `rectangle`, virtual `display`, pure virtual area, a `main` to test | Received 2026-12-03 (in class). Not started. Page 1 of the source was not photographed; open points listed in the file |
| *(1 photo, not committed)* | `Function_template_task.md` | **Function templates** — sum of the elements of two arrays (`int`, `double`, `Complex`), plus an overload that concatenates two C-strings | Received 2026-12-07 (in class). Not started. Open points listed in the file |
| *(19 photos, not committed: people in frame)* | `Practice_paper_single_choice_photo.md` | **Previous exam paper (photos)** — single choice 1-13 (14 cut off), a write-out program on template overloading, the `Fraction` fill-in blanks 8-15, and the teacher's linked-list drawing | Received 2026-12-14 and 2026-12-15. Blanks 1-7 and the other parts not photographed. Answers checked by compiling |
| `Mid.pdf` | ✅ | **Mid-Term Quiz (2026-11-17)** — the previous exam paper: 5 choices, 3 write-out-the-result programs, 2 fill-in-the-blank programs (linked list, `Book` with `<` and `--`), 1 programming task (`account` with `+`) | Received 2026-12-14. PDF re-rendered without metadata. Answers checked by compiling |
| `Practice_on_class_Template_1.docx` | ✅ | **Class template practice** — build a `vector<T>` class template (`push_back`, `insert`, `pop_back`, `back`, `clear`, `operator[]`, `<<`); the type of task the teacher said ends the final | Received 2026-12-15. Author fields and WPS custom properties removed from the committed copy. Sheet errors flagged; a compiled reference solution is in the `.md` |
| `Program_Designing_Course_2026.docx` | ✅ | **Course design project (two programs + report)** — Q1 polymorphic `Course` hierarchy in one head-node linked list (`Schedule`: add, drop, show, GPA, menu); Q2 `Set<T>` class template on a sorted dynamic array with `+`, `*`, `-`, `==`, `[]`, `<<`. Check with the teacher by 2027-01-12, report by 2027-01-15 | Received 2026-12-20. Not started. Author and WPS user fields emptied in the committed copy. Eight Q1 and five Q2 sheet problems listed in the `.md`, checked by compiling; no solution committed |
| `Operator_Overloading_Comprehensive.docx` | ✅ | **The written assignment** — full `Fraction` class: `=`, `+`, `+=`, `==`, `<`, `++` (prefix and postfix), `<<`, `>>`, `[]` | Received 2026-10-26. The class demos (`Fraction_Class_photo_*`) build toward it |
| *(photo not committed)* | `Fraction_Class_photo_3.md` | `Fraction` part 2 — member `operator==` and `operator-` | Added 2026-10-19. Photo withheld: a wall poster in it names the institution. The `.md` is the only record |

`mock_paper_2026-06.md` is now the most useful document here, ahead of
`homework_on_pointers.md`: it is the only one covering the whole exam shape
(all three section types) rather than pointers alone. Its answers were
derived and verified by compiling, not copied from a key — the paper ships
without one. It also contains a genuine flaw worth knowing about (a function
called with no prototype), noted in the `.md`.

`Complex_Class_.md` is the current assignment (autumn semester, first
class/constructor task). Its `.md` lists four inconsistencies in the source
sheet — a `display()` format that contradicts its own test sample, an
incomplete expected output, a non-const reference parameter on `add`, and a
missing `const` on `conjugate()`. They are flagged there rather than fixed;
the specified signatures are what gets marked.

`String_Class-_copy_constructordestructor.md` flags five problems in the
source sheet (garbled `find` signature, "address" vs "0-based index", a
filename that contradicts the text, no test sample). Its filename suggests
copy constructor and destructor are required; the sheet says they are not.

`Fraction_Class_photo_1.md` is a transcription of the teacher's live code
from two classroom photos, not a written worksheet. The photos have no EXIF
data and show no names or faces. The one uncertain character (the separator in
the `1 1/2` output, hidden by the mouse cursor) is flagged in the `.md`.

`Operator_Overloading_Comprehensive.md` is the actual assignment for the
`Fraction` class; the two `Fraction_Class_photo_*` notes are class demos that
build toward it. The sheet gives no expected output and no output format for
`operator<<`; the `.md` lists seven unspecified or inconsistent points and a
compiled reference run, rather than guessing.

`BankAccountInheritanceProblem.md` is the inheritance assignment. Its check 3
(a base-class pointer calling `withdraw`) cannot work unless the base `withdraw`
is `virtual`, which the sheet never says; the `.md` shows this with a compiled
run both ways, and lists five other open points.

`class.md` transcribes lecture slides that have no text layer. The original PDF
carried a real person's name as its author, so the committed `class.pdf` is a
re-rendered copy with no document properties. Two of its claims are worth
exam attention: members of a class's own type are forbidden (pointers are fine),
and in-class initializers such as `int year=2007;` are marked wrong on the slide
although modern C++ allows them.

`homework_on_pointers.md` is the most useful document in the folder — it is
the only one in the exam's own format. Its MCQ section transcribes the
source's own answer key exactly, including the questions the source leaves
unmarked — don't fill those in with a guessed answer.

`palindrome_practice.docx` was originally named `回文数练习.docx`; renamed for
consistency, contents unchanged. Document metadata (author/last-modified-by
fields embedded in the `.docx` files, not visible in the document body) has
been stripped from all 18 `.docx` files as part of the privacy pass — see
`handover/HANDOVER.md`'s session log / the commit history for details. The
two legacy `.doc` files (`20260414_while_loop_2.doc`,
`homework_on_pointers.doc`) still carry short author initials in their OLE
metadata that could not be safely stripped without risking file corruption;
flagged to the user rather than silently left in or silently edited.

## transcripts/

| File | Covers |
|---|---|
| `session_01_to_2026-08-29.md` | First session — setup through functions (`swap`, `gcd`). Anonymised: speakers are "Student" and "Tutor". |
| `session_02_to_2026-09-06.md` | Second session — arrays through 2D arrays and the start of `POINTER_FUNCTION`. Condensed, not verbatim. |
| `images/` | 41 photos of handwritten code from session 2, referenced by date in `images/README.md`. Code only — no names, faces, or institution markers found on spot-check. |

## archive/

Superseded, kept for history. Do not plan from these — both predate a week
of work; the live plan is `handover/HANDOVER.md`.

| File | Note |
|---|---|
| `handover_2026-08-29_STALE.md` | Old handover. Replaced by `handover/HANDOVER.md`. |
| `cpp_exam_plan_2026-08-29_STALE.md` | Old day-by-day plan. Its schedule has been overtaken; the live plan is section 5 of the handover. |

## Maintenance

Update this file whenever the folder structure changes — new files, new
folders, new organization. A stale map is worse than no map.
