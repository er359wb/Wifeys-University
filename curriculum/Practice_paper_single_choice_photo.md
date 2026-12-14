# Practice paper, single-choice part (photo of the classroom screen)

Source: one photo, sent 2026-12-14, taken from the back of the room: a paper is shown on the projector
(a word-processor window). The photo is not committed because another person is in the frame.
Only the first part of the first page is legible. The window title and the table of scores at the top
are not readable, so nothing is recorded about which exam this paper comes from.

## Legible text

Header of the part: **I. Single Choice (2' x 14 = 28')**, so 14 questions of 2 points.

1. Given class `Point`, which of the following is **not** a correct constructor declaration?
   - A) `Point();`
   - B) `Point(const Point&);`
   - C) `Point(double);`
   - D) `Point(Point);`
2. Which of the following is the correct syntax for declaring a destructor?
   - A) `~ClassName(int);`
   - B) `void ~ClassName();`
   - C) `~ClassName();`
   - D) `~ClassName(ClassName);`
3. When is a destructor automatically called?
   - A) When an object is created using `new`
   - B) When an object goes out of scope or is explicitly deleted
   - (the remaining options are cut off at the bottom of the photo)

Questions 4 to 14 are not visible.

## Answers, checked by compiling with g++ 13 (the paper ships no answer key in the photo)

1. **D.** `Point(Point);` is rejected: `error: invalid constructor; you probably meant 'Point (const Point&)'`.
   A, B and C compile.
2. **C.** `~ClassName(int)` and `~ClassName(ClassName)` fail with `destructors may not have parameters`;
   `void ~ClassName()` fails with `return type specification for destructor invalid`.
3. **B** among the two visible options (A is wrong: creating with `new` calls the constructor). Options C and D
   were not visible, so the answer is not final.
