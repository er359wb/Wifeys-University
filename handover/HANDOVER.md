# Handover

Last updated: 2026-12-25 (course project report 10/10 questions, see Next steps 8). Before: 2026-12-14 (final exam WRITTEN; her scratch draft reviewed,
see "Exam draft review" under FINAL EXAM). Before: 2026-12-13 evening
(mock 2 = 78/100 after regrade; Mealy done; cheat sheet sent).
Earlier: 2026-12-11 (trainer module 1 flip-flops done, 13/14;
see FINAL EXAM. 2026-12-10: final exam review deck received. 2026-12-08: back to Ch4, behavioral verified, structural
started. 2026-11-21: Lab 2 4-bit adder built and simulated; see
Next steps 6. Before that, 2026-11-16: Ch4 VHDL started: entity and dataflow
verified; then she switched to Ch5 because her lecture is there.
Earlier: midterm 2026-10-26, Lab 1 report finished 2026-11-07.)

## FINAL EXAM: Monday 2026-12-14 (she told me on Friday 2026-12-11)

**2026-12-10: she sent the teacher's review deck, `curriculum/Review.md`
— the authoritative scope.** Key points: CH5 latches are OUT (only
edge-triggered D/T/JK expressions + modulo-N counter); CH6 sequence
detectors like "101", "1010", "1011" (not only the slide's "11"); CH4 =
VHDL file parts + adder/flip-flop/counter examples; CH3 = analysis
steps, design steps, building blocks. Its hidden slide calls the 22%
section "Conversions".

Plan agreed 2026-12-11 (3 days left): 1) flip-flop expressions D, T, JK;
2) modulo-N counter design; 3) Ch6 state diagram for a sequence
detector; 4) Ch3 multiplexers and decoders; 5) VHDL examples (adder,
flip-flop, counter); 6) mixed mocks Ch1/Ch2 and a cheat sheet.

**Study trainer (2026-12-11, her request):** she asked for "a program"
where she learns a little at a time with a test after each part and a
final test per topic. Built as a private artifact,
https://claude.ai/artifact/VafYHmPtLkAg93ZE9Zm6Jx (source was in the
session scratchpad; recover it with Artifact `read`). Module 1
"Flip-flops D, T, JK" is filled (5 steps + 14-question final test);
the other five modules are listed as "скоро" and get filled as we
reach them. Step quizzes: first wrong answer shows a hint, second shows
the answer (her rule from 2026-11-16). Every finished step and final
test is saved to the artifact db, collection `attempts` (kind, module,
step, firstTry/total, missed; for finals score and wrong answers):
read it with ArtifactData `list` before judging what she has learned. Ch4 step
"structural" and the adder8 check question are parked.

**Module 1 results (2026-12-11):** steps s1-s5 done (s2 two misses on
the first try, s3 4/4 after a re-explanation, s4 missed the JK
equation once); final test taken twice, 13/14 both times. Two remaining
gaps, each seen twice: (a) she thinks Q follows the input between clock
edges (s2 and final 1: "Q changes together with D"); (b) she treats T as
the value copied into Q instead of a command (step quiz answer "1,1,1"
for three T=1 edges; final 2: Qn=1, T=0 -> she said 0). Before s3 she
did not know how to read a timing diagram at all (what Clock is, what
the dashed lines and dots mean); a drawn diagram plus a per-edge table
(T at the edge | Q before | rule | Q after) fixed it. Task #11 stays open
until she answers a targeted check on (a) and (b). Check in chat: T=0 hold with Qn=0
(not discriminating), D between edges (a) correct, JK 00 hold correct;
the discriminating T sequence (Q=1, T = 0,1,0) she answered 1,1,1, so
she still reads T = 1 as "make Q = 1" (pointed at edge 2, retry pending).
Later the same day the counter re-teach settled it: in her own
handwritten tables she applied T = 0 as hold and T = 1 as flip correctly
every time (2-bit and 3-bit tables, 0111 -> T = 1111 -> 1000), so task
#11 is closed.

**Counter from T flip-flops (5.7.2), 2026-12-11:** she said she did not
understand trainer step s2. Re-taught in chat: 2-bit table with "did it
flip?" columns, then she drew Q1Q0 -> T1T0 herself (one T0 slip, fixed),
asked the right conceptual question (is T derived from Q or Q from T?
answer: design goes Q -> T, the running circuit goes T -> Q; T is the
command, not the next value), derived T1 = Q̄1Q0 + Q1Q0 = Q0 by combining
(first guessed absorption), filled the full 3-bit T2/T1/T0 table
correctly, T3 = Q2Q1Q0 correct, and after a worked example on 0101 did
0111 -> 1000 correctly. Next: trainer counters s2 retry, s3-s6, final,
then the mock exam.

**Study plan agreed 2026-12-11 (she asked how much per day):** Fri:
counters module. Sat morning: mock exam I-V (Ch1/Ch2 refresh, review her
mistakes); Sat afternoon: Ch6 module (new). Sun morning: Ch3 mux/decoder
+ short VHDL reading; Sun afternoon: full mock incl. VI; Sun evening:
cheat sheet. Mon: nothing new. If short on time, cut VHDL first.

**Trainer version 5 (2026-12-11):** module "Sequence detector (Ch6)" (6
steps: what a detector is + Moore/Mealy; slide "11" Moore diagram and
state table; recipe for 101 Moore with the "longest end = beginning"
rule for wrong bits; Mealy 101 (w/z on arrows, one state fewer); state
table, flip-flop count, D = next state, design-step order; drill on
1010/1011; 15-question final). All transition tables were generated and
brute-force checked by script; the "11" tables match slides 6.2.2/6.3.2.
Mock exam section VI added: state tables (select cells) for a Moore
"1011" and a Mealy "1010" detector, partial credit per cell; she draws
the diagram on paper. Modules left to build: mux/decoder, VHDL, cheat
sheet.

**Trainer version 6 (2026-12-11), her request "all possible written
tasks":** she said the midterm design task (rock-paper-scissors, 2-bit
codes R=00 P=01 S=10, outputs W_A/W_B) only needed truth table -> K-map
("таблица с квадратиками", she forgot the name) -> simplest SOP, no
circuit. Added module "Письменные задачи": 17 exam-level tasks done on
paper, final answers typed and auto-checked (expressions by truth table
with don't-cares, minimality by literal count; counter gates by
simulating the count; state tables per cell). Retry allowed; the
solution appears only when she presses "Показать решение" (logged as
kind 'task-reveal'). Tasks: IV design (RPS, BCD->Excess-3, 2-bit
comparator, full adder, 3-of-4 vote), IV analysis (NOR/AND -> XOR), III
K-maps (4-var, 3-var with two minimal answers, with don't-cares), V
(74161 mod-12, 74160 counting 2-8, two 74160 mod-36, M-input analysis
like slide Exercise 2), VI (110 Moore, 1001 Mealy, 0110 Moore, full
"10" Moore design with D flip-flops). All minimal answers computed by an
exhaustive minimizer script; detector tables by brute force. Next
exam-level counter task promised after she finishes the counters
module.

**Written counter tasks 10-12 on paper (2026-12-11 evening):** she did
not know how to draw a 74160/74161 circuit at all, so she got a blank
wiring template image (fixed pins in black, her decisions in orange)
and later a full two-chip diagram (new wires in blue). All three were
solved only with step-by-step guidance:
1. Task 10 (74161 mod-12): asked why the 74161 is used (74160 stops at
   9, mod-12 must reach 11). She first read "11" as two 1-bits, then
   put the last number 1011 on D C B A (mixing the roles: NAND detects
   *when* to jump, D C B A is *where* to jump). Fixed with a worked
   5..13 example and a per-edge table.
2. Task 11 (74160 counting 2-8): first drawing had 3 bits and "MOD-8,
   2^3" (carried over from the T flip-flop counter) and NAND(QA,QB,QC)
   ("last number = all ones"); a trace showing the count never reaches
   8 fixed it. She also called it mod-8 (it is mod-7).
3. Bubbles / active-low: she put CLRN = 0 and Clock = "1"; did not know
   what the bubble means. "Bubble = NOT before the inside; with a bubble
   0 switches the input on" plus a STOP/RESET drill (STOP wrong once,
   then RESET and CLRN right). The N in CLRN/LDN = active-low.
4. Task 12 (two 74160, mod-36): NAND detection right; wiring wrong
   twice (no CLK, both chips enabled by 1, NAND output not to LDN, later
   NAND inputs swapped after she swapped chip roles). She did not know
   what ENP/ENT or RCO do: taught EN = "may count", EN = 0 freezes (she
   answered 0, then 7 before getting it; then 5, 3 right) and RCO = 1
   only on 9 = carry to tens (43 -> 44, 49 -> 50 right). Then 35 ->
   NAND = 0 -> LDN = 0 -> load 00 right.
5. Task 13 (= slide Exercise 2, p.43): the slide's Chinese-textbook
   pin names (CP, EP/ET, LD-bar, R_D-bar, C -> Y, D0-D3, Q0-Q3) were what
   lost her; a mapping table to our names fixed it. She found last = 9,
   slipped once on M = 0 (1101/0100), then got 0010 -> mod 8 and did M = 1
   (0100 -> mod 6) alone.
6. Independent task (2026-12-12, counts 1..13): fully correct on her
   own: chose 74161, NAND of bits 3,2,0, A = 1 (bit order right), mod 13.
   Errors: CLRN = 0 again (third time), outputs labelled D0-D3 instead
   of Q, Clock unlabelled. Root of the CLRN error: she read "inside 0" as
   "the chip works". Fixed with: the inside signal is named after its
   action (CLR = clear, OE = output enable); step 1 "do I want this action
   to happen?", step 2 "bubble: happen = 0, not happen = 1"; the
   upside-down light switch analogy. She then answered OEN wrong once,
   PRN = 1 and STN = 0 right. Also covered: why clear is not used for
   modulo-N (asynchronous, slide 5.7.4 + TI datasheet; NAND on CLR would
   give mod-11 instead of 12), clear always gives 0000 while load takes
   A-D, and active-low marks (bubble, N, bar, "\", or nothing in VHDL
   `Clr`). Task #13 closed.

**Mock exam, first full attempt (2026-12-12): 22/100** (I 6/22, II
8/10, III 0/20, IV 0/24, V 8/12, VI 0/12 not yet taught). Her reaction:
"капец". Diagnosed gaps:
1. Hex letters shifted by one: she uses A = 9 (25 -> "1A"; 3A.C ->
   0011 1001.1011, i.e. A = 1001, C = 1011).
2. Wrong target/direction: 3A.C to decimal answered in binary; Gray
   asked binary -> Gray, she decoded Gray -> binary (1011 -> 1101); the
   BCD field held a hex answer.
3. Signed 1's/2's complement and Excess-3: blank ("не знаю").
4. II: said False to "Q of an edge-triggered D FF changes only at the
   edge" (old gap (a) again).
5. III: K-maps miss quads (BD centre, CD column) and include 0-cells
   (AB'C took 11, BC'D took 13); algebra A'D + ABCD -> "D + BC" (x + x' = 1
   on different products, then dropped one letter instead of absorbing);
   AB'+A'B+BC'+B'C -> "A xor B xor C".
6. IV: majority written as exactly-two (missed 111); NAND-NAND analysis
   gave B + C (lost A); XOR3 minterms unknown; BCD >= 5 blank.
7. V: mod-60 right except "U4" for the units 9 bit (should be U3).
Plan changed: Sat = fix 1-6 (Ch1, K-maps, IV), Sun morning = Ch6, Sun
afternoon = second mock, Sun evening = cheat sheet; VHDL dropped.

**Gap repair after the mock (2026-12-12), all with her own working:**
1. Hex letters: first answered A-F = 16..11 (reversed), then 10..15
   right; 25 -> 19 right; 3A.C -> 58.75 done two ways (via binary right;
   direct method dropped the A·16^0 term, found after a pointer).
2. Gray: her mock answer was the G->B chain applied to binary. A table
   "B->G = XOR of neighbours in the given binary; G->B = XOR with the bit
   just produced" fixed it: 1011 -> 1110 and back to 1011 right.
3. Signed: slide recipe (7-bit magnitude, sign 1, flip magnitude, +1):
   -0010110 1's/2's right; -0010000 right; reading 11111111 (2's) first
   gave -127 (read as S&M), then -1 by her own "subtract 1, then flip"
   idea (valid; order of steps reversed). -1111111: all three records
   right but wrote "= -1" at the end (representation vs value again;
   "кот/cat/Katze" explanation). The teacher's trick she remembered =
   all ones after flipping (-0): 2's of -0 overflows, carry dropped,
   one zero in 2's; 4-bit -0 answered right.
4. BCD/Excess-3: asked whether BCD is Excess-3 (no: digit vs digit+3);
   25.375 BCD right; 47 -> 0111 1010 right after she doubted writing 10.
5. D FF edge: camera analogy, check right.
6. K-maps: Σm(0,2,5,7,8,10,13,15) -> B'D' + BD right; with d she gave a
   redundant third group, then A'D + CD (valid alternative minimum);
   AB'+BC'+B'C+A'B by 3-var map -> A'C + BC' + AB' right. Algebra
   A'D + ABCD: she had seen the answer, so it was walked through, then
   AB' + A'B'C -> she lost a bar in the last step (BC for B'C), fixed.
   Asked how a substitution check works; explained per-step and
   whole-answer checks.
7. IV: NAND analysis needed a drawn circuit (text form confused her);
   De Morgan right, then wrote (AB)'' as A + B, fixed to AB + AC. XOR3
   minterms 1, 2, 4, 7 right (wrote "midterm" for minterm). Majority with
   111 -> AB + BC + AC right. BCD >= 5: map right, first gave AC' (a
   quad) where an 8-cell group A exists, then A + BD + BC right. Asked
   whether 6-cell groups are allowed (no: 1/2/4/8, overlap instead).

**Ch6 started (2026-12-12 evening, trainer step 3 onward):**
1. Asked why B + 0 gives "10" and not "110": the state keeps only the
   useful tail. Code-lock analogy (code 1-0-1) landed: "so from 11 only
   the last 1 goes on". Then asked how two digits survive (1010 -> "10"):
   rule is "longest end that equals a beginning", shown as a table of
   ends from long to short.
2. Said arrows from D look like guessing: gave the mechanical 8-row
   draft "state string + w -> longest end = beginning -> next state".
   She asked for names: draft table (no official name) -> state diagram
   -> state table; her teacher's table has Present | Next w=0, w=1 | z.
3. She redrew the 101 table and diagram (copied, correct; forgot z in
   the Moore circles). Then "01" detector on her own: 5/6 cells right,
   C,w=0 -> C fixed to B after a pointer; z in circles.
4. State assignment (she saw y2 y1 in her teacher's table; slide 6.2.3):
   first attempt invented 4 states and new arrows; second swapped z
   between B and C and wrote "A or D"; third correct (00: 01,00,0;
   01: 01,10,0; 10: 01,00,1) and she redrew the diagram with codes. When
   reordering rows into K-map order (00,01,11,10) she garbled the values
   twice (copying from the slide's "11" example). Given the full table
   with each cell traced to her own diagram; stopped for the day (tired,
   errors were copying, not logic).
5. K-map step (same evening, continued): Y2 map walked through, but she
   drew a 4x4 map and said "вообще ничего не понимаю", then "зачем мы их
   разделили Y2 и Y1?". Explained: two D flip-flops, one bit each, one
   K-map per wire (like S and Cout in the full adder); drew the
   two-flip-flop picture (scratchpad kmap/fsm01.png). She then split the
   coded table into a Y2 table and a Y1 table correctly by herself (wrote
   "dd" in one-bit cells), but filled her 2x4 K-map wrongly (1 in column
   01 in both w rows) and wrote "y2 = y1·w̄" (bar wrong) and a garbled
   Y1. Gap: transferring a table into a K-map. Taught "the table turned on
   its side": column w=0 top-to-bottom = map row w=0 left-to-right, same
   order 00,01,11,10 (picture kmap/fill.png with Y2 as worked example).
   Also: left side of the equation is capital Y (next state).
6. With the rule she filled the Y1 map right (Y1 = w̄), did z on a 2x2
   map (z = y2; labelled both axes y2). Circuit: first drawing was one
   box with D, D2, D1 and y2 wired into D2 (y vs Y confusion: small y =
   Q output, capital Y = D input; D2 = y2 would freeze the state). Gave a
   template with AND/NOT placed and blanks (kmap/circ01.png): she put z
   into the AND (z is an output, never an input), then y1 - correct.
   Trace from 00 with w = 0, 1: step 1 right; step 2 wrong twice (used the
   old state, then Y1 = 1 for w̄ with w = 1); after the full working she
   did 10, w=0 -> 01, z = 0 right. Asked whether to learn all flip-flop
   pictures (no: D, T, JK equations, Review.md CH5) and what the clock
   triangle means (edge-triggered; with bubble = falling edge; camera vs
   mirror analogy): answered falling edge = 1->0 right.
Status: "01" detector done end to end WITH guidance.
7. "10" detector (task 17) as the independent task. She got confused on
   how to start ("w=0 saves 0?"), asked for a drawing of 10 itself: gave
   scratchpad fsm/howto01.png (full procedure on 01: beginnings ->
   glue saved+w -> cut letters from the left until a beginning -> arrows)
   and fsm/howto10.png (A rows done, B/C rows blank). She asked "where are
   y2 y1?" (codes come after the letter table). She jumped to the coded
   table: A and C rows right, B row copied from the "01" detector (01,10);
   then B,w=0 -> C right, B,w=1 -> 00 then "d?" (d is only for unused
   code 11): full working given ("11" -> cut one -> "1" = B). Asked if Y2
   is the same as in "01" (no: own table, own formulas).
   Then ALONE and correct: Y2/Y1 split tables, K-maps Y2 = y1·w̄, Y1 = w,
   z = y2 (2x2 map, axes right), circuit (AND(y1, w̄) -> D2, w -> D1,
   z = y2, clock to both, drew a wire hop). Nits: 3 diagram arrows without
   w labels; lowercase y on the left of "="; w̄ drawn as a bubble on the W
   box instead of a NOT gate or a bubble on the AND input.
8. Sunday 2026-12-13 (~12:50-14:00 China): task 14 "110" Moore. She twice
   jumped to codes (3-state template from "01"/"10", then 000..110 as if
   the sequence were a state code; also heard "present state" as "reset
   state"). Explained: states = beginnings = length + 1 (Moore), codes
   last (2^n >= states, binary order, extras -> d). Then her coded table:
   forward steps right, all 4 fallback cells guessed wrong. Worked B+0
   fully ("10" -> "0" not a beginning -> keep cutting -> "" = A); she then
   fixed C+1, D+0, D+1 herself. Diagram: 7/8 arrows right (11,w=0 drawn as
   a self-loop instead of -> 00; fixed after an arrow-by-arrow check).
   ALONE and right: split tables, K-maps with the table->map row reorder
   (00,01,10,11 -> 00,01,11,10), Y2 = y2ȳ1 + ȳ2y1w (after pointers: "+"
   between groups, single cell needs all 3 variables), Y1 = ȳ2ȳ1w + y2y1w
   + y2ȳ1w̄, z = y2y1, full circuit. Only error: two AND outputs wired
   together, OR got one input (taught: 3-input OR, never join outputs).
Status: Moore detector design is solid end to end; transitions OK after
one worked fallback cell (watch: she stops cutting too early). Mealy not
covered yet (planned ~20 min in the free hour after the mock).
Earlier: K-maps -> D = Y -> circuit is now solid (independent evidence).

**Mux/decoder (Sun 2026-12-13, ~14:00-14:45 China), task #16 done:**
TV-remote analogy for MUX; 2-to-1 checks: twice she named the input (w1,
w0) but not its value or took s as the value - rule "s = which input,
answer = that input's value". 4-to-1: s1 is the MSB. "MUX = truth table
lookup": OR on MUX = 0,1,1,1 right. 3-variable function on 4-to-1 MUX
(A->s1, B->s0, pairs by AB -> 0/1/C/C'): asked for a picture (scratchpad
mux/mux3var.png, majority from the slide); then Σm(1,2,6,7) -> C, C', 0, 1
right after one pointer (had C for the 1,0 pair). Asked whether "MUX
1-to-4" means 1 input/4 outputs (naming X-to-Y = inputs-to-outputs; that
would be a DEMUX, not in slides). Decoder: y3 and En = 0 right; function =
OR of outputs with the minterm numbers: y1, y2, y6, y7 right.

**Trainer version 7: "Пробный экзамен 2"** (module id exam2, same
sections/weights, NEW numbers: 19.625, 2B.4, -19, -0011010, Gray both
ways, Excess-3 38, parity; T/F incl. JK toggle, MUX selects, decoder En,
Moore; K-maps Σm(0,1,2,5,6,7), Σm(0,1,4,5,10,11,14,15), Σm(0,2,8,10,14)+d(6,15),
consensus AB+A'C+BC; IV with NAND analysis, (A⊕B)C, exactly-one, MUX and
decoder for Σm(0,3,4,5); V counts 1..6, D=0010 + NAND(QD,QA) = mod 8,
mod-24; VI Moore "101" and "0110"). All answers verified by a headless run
(100/100). Drafts stored per module (draft_exam2); results saved to db
`attempts` with module 'exam2'. Mealy is not in it (not taught yet).
Weak spot: transitions (step 2), especially when the glued string is not
a beginning (cut ONE letter at a time) and copying rows from a previous
detector. Task #15 stays open. Sunday 9:00 first: task 14 "110" Moore,
diagram + table only, unguided; then trainer Ch6 steps 4-6 + final. Earlier plan for the "01" detector
from that table, then D = Y, then trainer steps 4-6 + final, written
tasks 14-17; second full mock; cheat sheet. Task #15 open.

**Mock 2 (Sun 2026-12-13, done ~17:15 China), db doc 5hxfswmh33yun4tagj3d:**
trainer score 52.1, but the parser rejects typed words ("not a") and a
Cyrillic "А", so she sent paper photos; manual regrade **78/100** (I 20.2,
II 6, III 20, IV 14.4, V 8, VI 9.4). Real errors and the review
(evening, all fixed with her own answers unless noted):
1. -19 in 2's typed 11100111 = -25: she read the remainders top-down
   (19 -> 11001). Re-taught with ±21 (pad zeros LEFT to 7 bits, sign bit,
   flip magnitude, +1; reverse direction). She then gave 19 = 10011,
   1's 11101100, 2's 11101101 right; S&M first had 7 digits (dropped the
   last 1; she said it was a slip and asked to move on). Asked what if the
   number needs more than 7 bits: range ±127 (2's down to -128), use more
   bits, or sign + magnitude length when no width is given (slide -111).
2. T/F "4-to-1 MUX has 2 selects": answered True in review but thought n =
   number of inputs; fixed (2^n data inputs, n selects).
3. T/F "A + AB = AB": False, "absorption" right.
4. NAND analysis: lost the bars (Ā + B + BC); explained double bar vs
   DeMorgan with a counterexample.
5. "Exactly one": she had written "idk"; after the "exactly two" worked
   example she gave m(1,2,4) and A'B'C + A'BC' + AB'C' right.
6. mod-24 (two 74160): wiring wrong (tens RCO -> units LDN, tens ENT/ENP
   = 1, T1 on QA, NAND to one LDN, bubbles on CLK). Corrected picture sent
   (scratchpad fix/mod24.png). She asked about the CLK triangle vs bubble /
   "CLKn": 74160 is rising edge (slide VHDL `rising_edge(clk)`), N suffix =
   active low = bubble (LDN, CLRN), CLK has none.
7. VI "101": only row D wrong (stopped cutting at "010"); redid it,
   K-map: one cell transposed (table row 01, w=0 put in map row w=1), then
   Y2 = y1w' + y2y1'w right after one pointer. Asked how to draw feedback:
   slide 6.2.5 draws Q/Q̄ wires back; picture fix/det101wires.png.
8. VI "0110": redid the table, 9/10 right; D·1 she took the LEFT part
   "011" of "0111" (kept the prefix instead of cutting to the end); then
   got A. Then full design ALONE: 5 states -> 3 flip-flops (asked why "6
   states" - my separate example confused her), Y3/Y2/Y1 tables and maps
   right but without the d rows (101,110,111); after "add d" (slide 6.2.3
   `11 | dd | dd | d`): Y3 = y2y1w', Y2 = y2'y1w + y2y1'w + y3w right;
   Y1 written y2w' + y2y1' twice - bar missing on y2 in the corner group
   (columns 00/10), full fix given after the second miss; z map had d on
   011 (= state D) instead of 101, fixed -> z = y3. Circuit drawn with
   real feedback wires and hops; z drawn through a one-input AND (a plain
   wire is enough).
Status: Moore design solid incl. 3 flip-flops and d; recurring slips =
missing bars and stopping the cut early / keeping the wrong end.
She asked whether each flip-flop takes its input from the previous one:
no, from its own gates, which take w and ALL y (slide 6.1 "internal
inputs: feedback from flip-flops (present state)"); picture
fix/fsmgen.png; "previous" only in time.

**Mealy (same evening), task #15 closed:** Moore vs Mealy "11" picture
(fix/mealy11.png, slides 6.3.1-6.3.2): z on arrows as w/z, states =
length. She said 3 states for "101" right; "didn't get z" -> rule "z = 1
only where state + w = the whole sequence" with the "11" glue table; her
first table had z = 1 copied from the "11" example (B, w=1), fixed to
C, w=1 after a pointer. Then ALONE and correct: diagram (6 arrows w/z),
codes, Y2 = y1w̄, Y1 = w, z = y2w (K-map with d), circuit (z = AND of Q2
and w). Nit: two T-junctions drawn without dots.

**Cheat sheet sent (task #17):** three PNG pages (scratchpad
cheat/p1-p3.png, HTML sources beside them): I conversions with worked
examples; II T/F traps, III laws + K-map rules, IV analysis/design/MUX/
decoder; flip-flop equations, V 74160 recipes, VI design order with
"101" Moore and Mealy answers. Each page ends with her own recurring
mistakes. Exam is Monday 2026-12-14: next session = ask how it went.
Exam morning (2026-12-14) she asked: is VHDL on the exam (Review lists
CH4, but no VHDL section in the score table -> at most T/F or fill-in);
what "expressions for edge-triggered flip-flops" means (characteristic
equations, JK derived by K-map); how to draw them (T/JK built from a D
flip-flop + AND/OR, picture fix/ffbuild.png); then asked for a CH4 page
per Review -> cheat/p4.png (file parts, half/full adder, D FF, upcount).

**Trainer version 4 (2026-12-11):** module 2 "Modulo-N counters" (6
steps: counter basics, T-counter T_n = AND of lower bits, Enable/Clear/
Load + 74160 pins, modulo-N design by synchronous load detecting N-1
with only the 1-bits (AND, or NAND for active-low LDN), reading a given
74160 circuit (modulo = detected - loaded + 1), cascading for 100/24/60;
15-question final). Verified against slides p.39 (mod-6: AND of Q2,Q0)
and p.40 (mod-10: AND of Q3,Q0). Her request: exam-format practice, not
only multiple choice, matching the final's sections and weights and her
midterm. Added "Пробный экзамен": sections I-V with typed answers
(fill-in conversions, T/F, Boolean expressions auto-checked by truth
table with half credit when equivalent but not minimal, 74160 counter
gate inputs checked by simulating the count), results saved as
kind 'exam' with per-section scores. Section VI waits for the Ch6
module. A web search found similar university finals (UESTC 74163
variable-modulus counter, sequence detectors), but the pages are blocked
by this environment's network, so the tasks are written from her
midterm, Review.md and the slides.

She forwarded the class announcement of the final exam question types:
I Fill in blanks 22%; II True or False 10%; III Function
simplifications 20%; IV Combinational circuits 24%; V Counter design
12%; VI Sequential circuit design, building the state diagram 12%.
VHDL (Ch4) has no section of its own. Mapping: III = Ch2 (algebra,
K-maps, don't-cares); IV = Ch3 (design, adders, mux, decoders, code
converters); V = Ch5 5.7 (needs flip-flops 5.2-5.6 first); VI = Ch6;
I/II = any chapter. Not yet taught: mux/decoders/converters, Ch5
beyond 5.1, all of Ch6.

### Exam draft review (2026-12-14, after the exam)

She sent 2 photos of her scratch paper (not committed; contains no
needed content). Checked every readable item by computation:
- Correct: 183.375 = 10110111.011 = 267.3 (oct) = B7.6 (hex);
  1's of -1011011 = 10100100; -10011 in 6 bits 110011/101100/101101;
  Gray 11011010 <-> 10110111 both ways; Excess-3 (2,7,8 -> 5,10,11;
  6,2,5 -> 9,5,8); K-maps A'+BC'+B'C, A'+B', A'C+AB (BC redundant),
  B', D (with d); NAND analysis AB+CD; decoder minterms 3,5,6;
  mod-24 with two 74160s, detect 23 (0010 0011) -> NAND -> load.
- Moore "1101" (overlap): table, encoding A..E = 000..100, Y3=y2y1w,
  Y2=y2'y1w+y2y1'+y3w, Y1=y3'y2'y1'w+y2y1'w', z=y3 -- all verified.
- Unclear: "2) 01101011" (2's of -1011011 is 10100101; 01101011 is the
  2's of 10010101 -- asked her what 2) was). T/F B'C+ABCD = B'C+ACD is
  TRUE (ACD = ABCD+AB'CD, AB'CD absorbed by B'C); she answered
  FALSE on the exam (lost that item). Her own test A=1,B=0,C=1,D=1
  gave "1+0 = 1+1"; she likely compared the terms instead of the OR
  totals (both are 1). Explained once after the exam. -10011 was done in 6 bits; she confirmed
  the task gave no bit width, so 6 bits is correct.
- No official score yet. My estimate from the draft: about 85-95/100
  (only what the draft shows; unseen items could change it).

## Progress so far

Curriculum in place: `curriculum/slides/` (6 decks, each with a `.md`
companion — read those, not the PDFs), `curriculum/textbook/`, and
`curriculum/SYLLABUS.md`. Prior tutoring transcripts in
`conversation_history/`.

**Midterm exam: Monday 2026-10-26** (she told me on Saturday
2026-10-24). Scope never confirmed: she was asked three times and did not
answer. Earlier she mentioned a test on "Chapter 2 fd2" (the Boolean
algebra deck) and said her teacher will NOT examine canonical SOP / POS.

Her decision: go through everything in order from the beginning (Ch1,
then Ch2, then Ch3), learning through worked examples and many mock sets
("пробники"), "to perfection". She also asked to cover canonical SOP /
POS in its place (2.5) even though it is not examined. Pace agreed: what
she already solved correctly gets a fast check, new material gets the
time. Plan for the end: a mixed mock over each chapter and a one-page
formula sheet.

**What the midterm contained** (from photos of her paper, 2026-10-26):
a decimal with a fraction to binary/octal/hex/BCD; 1's and 2's
complement of 7-bit magnitudes (8-bit results) and of −10000; Gray code
plus an even-parity code; decimal → BCD → Excess-3; a 3-variable K-map;
ĀD + ABCD; a 2-bit "game" design with outputs W_A, W_B (rules written as
00 → 10, 10 → 01, 01 → 00); F = Σm(0..7); F = AB̄ + BC̄ + B̄C + ĀB (the
slide 2.6 example); a 4-variable K-map. Visible errors: −10000 in 2's
(wrote 100000), the W_A column probably missing the (A = 00, B = 10)
row by symmetry, and AB̄ + BC̄ + B̄C + ĀB simplified wrongly to
B ⊕ (A + C). Several items unfinished or hidden in the photo.

### Unit 1 — Number Systems and Codes: done (except ASCII)

**Solid:**
- Radix/base, positional notation.
- binary <-> octal, binary <-> hex conversion (grouping method), incl.
  the direction point (group right-to-left, write left-to-right).
- Octal tables memorized by rote. Hex letters A-F were NOT solid
  (wrote A as 1001, 1101 as E, E as 15); fixed by a table plus a drill,
  and a repeat of the same 1101 case then came out right. Keep
  re-checking A-F.
- **Conversions (1.1.2), verified with mock sets this session:**
  grouping with padding in both directions, including numbers with a
  point (integer part right-to-left from the point, fraction
  left-to-right, pad zeros on the right); decimal -> binary by division
  by 2 (45, 100 correct); fractions by multiplication by 2 (0.375, 0.25
  correct; 0.8 had the right working but a mis-copied answer, and the
  non-terminating case was explained); binary -> decimal with
  fractions; hex -> decimal as digit x 16 + digit. Faster method that
  worked for her: use hex as the hub (binary <-> hex by table, hex ->
  decimal by x 16), because position labels in long expansions were
  error-prone. Octal -> decimal directly and decimal -> hex/octal were
  not drilled.
- **BCD**: what it is, digit-by-digit encoding, valid vs invalid 4-bit
  codes. Verified: (39)₁₀ → 0011 1001 correct; identified 1100/1011 as
  invalid.
- **BCD addition, single digit**: the plus-6 correction, both branches
  (result lands in 1010-1111, or carry-out of the 4-bit group).
  Verified 3/3 (3+4 no correction, 6+7 → 0001 0011, 9+9 → 0001 1000),
  including remembering the tens group.
- **Signed numbers and complement arithmetic (1.1.3-1.1.4), verified
  with handwritten sets:** writing negatives in sign-and-magnitude, 1's
  and 2's complement; reading a record back to a signed decimal (the
  first bit gives the sign; for a 1 in 1's/2's flip all bits [+1 for
  2's], read as binary, put the minus; positive records are read as
  plain binary); 2's complement addition and subtraction (A - B =
  A + (-B), drop the carry); 1's complement addition with end-around
  carry. It took several attempts; see the errors below.

- **Codes (1.2), verified 2026-10-25:** multi-digit BCD addition
  (48 + 27, and 67 + 58 with a carry into a new hundreds group; once
  forgot the +6 when the carry came out of the group, 59 + 38);
  Excess-3 both ways (once read the decoded groups as one binary number
  instead of digit by digit); Gray B -> G and G -> B with the XOR chain
  and a round-trip check; parity with the slide's XOR formulas (P for
  even/odd, check S). ASCII skipped as a pure lookup table.
- **Ch1 mixed test (2026-10-25): 11 of 13 fully correct.** Errors: Gray
  1110 -> binary gave 1010 (last bit; no round-trip check this time),
  and the odd-parity code was written without P.

### Unit 2 — Boolean Algebra: in progress

**2.1 Variables and functions** — she stated she understands it
(AND/OR/NOT, the 1+1=1 point). Taken on her word, not drilled.

**2.4 Rules — mastered, all verified by practice:**
- Single-variable theorems — initially confused `x + x = x` with
  `x + x̄ = 1`, and answered `C·C̄ = C̄`. Fixed by splitting into three
  groups (with constant / with itself / with its complement). Re-verified
  5/5.
- **Absorption** (`x + xy = x`, `x(x+y) = x`) — 3/3 incl. recognising
  when it does NOT apply (`M + N`).
- **Bar-forms** (`x + x̄y = x + y`, `x(x̄+y) = xy`) — full 4-shape
  discrimination matrix 4/4.
- **DeMorgan** — 3/3 incl. `(C̄D)‾ = C + D̄`.
- **Combining** (`xy + xȳ = x`) — 3/3 incl. spotting when the common
  factor is the *second* variable.
- **Duality & Inverse** — 3/3 after fixing a clean label swap (she
  executed both transformations perfectly but had the names attached to
  the wrong procedures).

**2.4 Consensus — NOT solid.** First explanation failed ("не поняла").
Re-taught concretely (when the third term would fire, one of the first
two already gives 1). She then gave the right verdict but the **wrong
reason** ("потому что даёт ноль"). Needs redoing.

**Algebraic simplification with her teacher's method — working, with
guidance.** The method: (a) write a term twice (`x = x + x`) so it can
join two different pairs; (b) split a term by multiplying by `(x + x̄)`
to manufacture a pair; (c) then combine pairs (`xy + xȳ = x`), absorb,
or use the bar-form. I once showed Shannon expansion; she asked why not
her teacher's way, so I named it, said it is not in the slides, and
dropped it. Stay with her teacher's method.
- Teacher's list of 5 exercises, worked together (reference answers):
  1) F = A + CD; 2) F = A + C + BD + B̄EF; 3) F = B + AC + D; 4) F = 1;
  5) F = ĀC + AC̄ + AB (also valid: ĀC + AC̄ + BC).
- Exercise 5 was given as Σm(1,3,4,6,7). She wrote the five minterms
  and paired them herself. Her written answer, ĀC + AB̄C̄ + AB, is
  correct but one step short of minimal (AB̄C̄ pairs with ABC̄ to give
  AC̄). The sticking point was "a minterm already used in a pair is
  gone" — it is not; `x = x + x` lets it be used again.
- Practice set 1 (A + C; B + A; (AB)‾ + AB = 1; Σm(1,2,5,6) =
  B̄C + BC̄) and set 2 items 1-3 were done by hand, with corrections
  (see recurring errors below). **Set 2 items 4 and 5 were never
  answered** (reference: Σm(2,3,6,7) = B; Σm(0,1,3,7) = ĀB̄ + BC).

**2.5 Canonical SOP (Σm) — usable, low exam priority.** The earlier
direct explanations (long, then compact) failed; what worked was meeting
it inside the exercises: Σm number → binary → letters (1 = plain letter,
0 = barred letter), done correctly for Σm(1,3,4,6,7) and Σm(1,2,5,6).
Building a canonical SOP from a truth table (check: F = 1 at rows 00
and 10) was posed but never answered. Her teacher said it is not
examined.

**2.7 K-map — started only.** 2-variable: a K-map is a redrawn truth
table, adjacent cells differ in one variable, merging adjacent 1s is
combining done visually. Check question F(A,B) = Σm(0,1) was never
answered. She then sent the 3-variable K-maps from the Unit 3 coded-lock
slide; the 3-variable method itself has not been taught.

**Ch2 second pass, 2026-10-25, in order:**
- 2.4 rules: first attempt she peeked and mixed up absorption and
  bar-form (R + RS = RS, X(X + Y) = XY); fixed with a one-page rule
  table, a side-by-side absorption/bar-form table and factoring
  (R + RS = R(1 + S) = R). Learned that a substitution check must use a
  set containing a 0 (all-ones sets passed wrong answers). Re-verified on
  new items without peeking. Teacher's emphasis: combining is the most
  important rule; b-versions are the duals of a-versions.
- 2.5 canonical SOP/POS (Σm/ΠM): correct; she mixes up the labels f and
  f̄ when she reads the zeros.
- 2.6 simplification: DeMorgan + bar-form (PQ + P̄R + Q̄R = PQ + R) and
  consensus via the teacher's (x + x̄) split, done independently on new
  items after one worked pair. She asked why only BC is multiplied out;
  explained that expanding everything gives canonical SOP (same answer,
  longer), which led straight into K-maps.
- 2.7 K-maps, SOP, 3 and 4 variables, incl. wrap-around and corners:
  verified. Early habit of making groups smaller than possible (would
  not reuse covered cells); fixed with the search order 8 -> 4 -> 2 -> 1.
  POS via K-map: once grouped the Σm cells instead of the zeros;
  understood, further practice skipped for time.
- 2.8 don't-cares: she skipped it ("same thing"), not verified.
- 2.9 cost (gates + inputs): explained via the slide 19 circuit after she
  asked for English terms (gate, input, output); 1 of 2 right first time.
- 2.10 multiple-output: her teacher said it is not needed.

### Unit 3 — Combinational Circuits: just started

She is following her live lecture, which is now at the coded-lock
example (`03_ch3_combinational_circuits.md`, E.g. 2) and sent that slide.
Her question: "how do I make this circuit myself?" Nothing is verified
yet.

Facts for teaching it:
- Inputs A, B, C (1 = pressed). Unlocked U = 1 at rows 101, 110, 111;
  Alarm = 1 at rows 001, 010, 011; rows 000 and 100 give nothing.
- U = Σm(5,6,7) = AB + AC = A(B + C). Alarm = Σm(1,2,3) = ĀB + ĀC =
  Ā(B + C).
- Slide map (PDF): 17 = truth table, 18 = Step 2 (two 3-variable
  K-maps: U = AB + AC, Alarm = ĀB + ĀC), 19 = Step 3 (the circuit).
- The slide's circuit: one OR2 on (B, C), shared; one AND2 of (A, OR
  output) driving U; one AND2 of (NOT A, OR output) driving Alarm. NOT A
  is drawn as a separate input terminal, not as a NOT gate. Slides 18-19
  name the Alarm output "A" (e.g. "A = Σm(1,2,3)"): the left-hand A is
  Alarm, not the input A. On slide 17 the Alarm cell of row 000 has a
  red 0 over an older digit; Σm(1,2,3) confirms it is 0.
- Likely snag: the written answer is AB + AC (two ANDs into an OR) but
  the drawn circuit is OR first, then AND. No slide writes the step
  AB + AC = A(B + C); it is skipped. That factoring lets one OR2 serve
  both outputs (3 gates drawn, 4 with a NOT gate for Ā; the two-level
  version needs 6, or 7 with the NOT).

Teaching so far: sent the gates table (AND2 / OR2 / NOT, one operation =
one gate) with three questions (OR2 and AND2 on inputs 1,0; NOT on 0;
gates for A(B + C)) — never answered, because she asked to be walked
through slides 17-19 instead. Order now: 17 -> 18 (table -> Σm ->
simplify with her pairing method; she repeats it for Alarm), then 19
(formula -> gates, the skipped factoring, the shared OR2), trace one row
through the circuit, then a small design she does alone.

### Unit 4 — VHDL: started 2026-11-16, paused

She said "I'm on chapter 4", worked two steps, then said her lecture is
now on Ch5 and Ch4 can wait ("к этому придём после").
- **4.2.1 Entity — done.** First and3 entity missed the `;` after `)`;
  in a find-the-errors item she caught `BIT;);` but missed `END or2`
  for `my_or`. Her next full answer had both right.
- **4.2.2 Dataflow architecture — verified.** Wrote a full and3
  (entity + `ARCHITECTURE dataflow OF and3`) correctly. Formula -> VHDL:
  first try for U = A(B + C) was `U <= b and c or a` (AND/OR swapped,
  no brackets, no `;`). Then G = (A + B)C̄ and F = AB̄ + C had the right
  operators but no brackets; she asked "можно скобки добавлять?" and
  fixed both. Knows line order does not matter (concurrent).
- Taught and worth reusing: Ch2 -> VHDL table (AB -> `a AND b`,
  A + B -> `a OR b`, B̄ -> `NOT b`, brackets stay); VHDL refuses AND/OR
  mixed without brackets (equal priority, unlike Ch2).
- **Behavioral (PROCESS, sensitivity list) — verified 2026-12-08** (she
  came back to Ch4 after Lab 2). First try: names swapped
  (`architecture and3 of behavioral_style`), then `process (f)` and an
  unneeded `case f is`, plus "idk what is this program for". Fixed by:
  the template `ARCHITECTURE <own name> OF <entity name> IS` with her
  own earlier correct dataflow line as proof; "behavioral = your
  dataflow line + the PROCESS wrapper"; "the list holds what wakes the
  process, i.e. the inputs". She then wrote and3 behavioral correctly
  (looking at the picture) and answered the missing-y question fully
  (does not wake; s stays 0, should be 1). She asked whether keywords
  must be in capitals: no, VHDL is case-insensitive (slide 4.3).
- **Structural: step A posted 2026-12-08** (COMPONENT + SIGNAL, mapped
  to her Lab 1 BDF full adder; picture with pins blue / internal
  signals orange). Questions waiting: which adder4 wires are SIGNALs
  (c1-c3); write the COMPONENT for a given fulladder entity. Step B
  (PORT MAP, h2 line, `carry <= h1_c OR h2_c;`) not yet taught. The
  slide itself stops after the h1 line and writes `SINGAL` (noted in
  the `.md`). 4.3-4.8 not started.
- Slide quirks in `04_chapterB_vhdl.md`: the dec2to4 example declares
  w1, w0 but uses w(1), w(0), has an extra `)` and ends with
  `END ha_concurrent;`; the with-select mux assigns `y` though the port
  is `f`; the PROCESS half adder uses a, b instead of x, y.

### Unit 5 — Latches, Flip-Flops, Counters: started 2026-11-16

Her live lecture is here. Started at 5.1 (memory, the alarm example,
timing diagram, NOR table review).

**Unit 6: not started.**

## Learner profile

- **Language**: Russian, casual/informal. Technical terms stay in
  English with a short Russian gloss on first appearance. Her answers
  are clipped, transliterated shorthand ("не а плюс б", "ху", "де") and
  photos of handwritten work — read both loosely. The handwritten photos
  are the best view of her real working; ask for them on anything
  multi-step.
- **Message length is the single biggest failure mode.** Every hard
  shutdown ("нихуя не понятно", "да похуй") followed a block that did
  more than one step: canonical SOP, K-map, consensus, the first walk-
  through of exercise 1. Short blocks — one idea, a worked line or two,
  then 2-4 questions — work reliably. When she stalls, the fix is almost
  always *shorter*, not *more*. One rule per step.
- **Mechanics are reliable; picking the right rule is not.** Substituting
  values, opening brackets and spotting a combining pair are solid. What
  breaks is the choice of rule and the labels attached to it.
- **When a question's wording loses her, a worked example on different
  numbers, then the same steps on hers, works** (counter 0101 example ->
  she did 0111). Tables she draws by hand are her best evidence; she
  asks good "which direction" questions once a table is in front of her.
- **Use the English term for chip and timing words.** On 2026-12-11 she
  did not recognize "фронт" (edge) and asked for English: rising edge,
  enable, load, clear, carry, active-low, LSB/MSB. Explanations can stay
  in Russian, but name the thing as it appears on the exam.
- **For circuit drawing, give a picture template first.** She could not
  start a chip circuit from a text description; a rendered template
  (fixed parts in one colour, her decisions marked "?") got her drawing.
  When she does not know what a pin does, teach that pin alone with a
  tiny drill before returning to the task.
- **Timing diagrams need an explicit reading procedure.** She could not
  read Clock/T/Q waveforms until shown: time runs left to right, high =
  1, act only at the dashed edge lines, the dot is the input at that
  edge, then a per-edge table. Give her the table, not just the picture.
- **She follows her teacher's method.** She asked outright why a
  different method was shown. Use the method and notation from her
  lecture; mention alternatives only in passing.
- **Derive, don't decree.** Rules presented as consequences of things
  she already verified (e.g. combining derived from `y+ȳ=1` and `x·1=x`)
  land immediately. Rules presented as a list to memorize don't.
- **Substitution is her best self-check.** Plugging x=0 and x=1 to test
  a theorem clicked hard and she can run it independently. It also
  disproves wrong answers convincingly.
- **"Open the bracket" beats formula recall.** For any `x(...)`
  expression she does better distributing than pattern-matching a
  formula. Give her procedures over lookups where possible.
- **She jumps to whatever the live lecture is showing.** She has sent
  slide photos from Unit 1 (BCD, Gray code), Unit 2 (canonical SOP,
  exercises) and now Unit 3 (coded lock) and wants each explained *now*.
  Follow her lead; the planned order is secondary.
- **Under time pressure she abandons rather than pushes through.** When
  a test is close and something isn't landing, a compact written
  reference is worth more than continued drilling.
- **Table memorization over shortcuts**: the 8-4-2-1 bit-weight
  shortcut was tried long ago, confused her badly, and is **abandoned —
  do not reintroduce it in any form.**
- **Direction confusion** (group right-to-left, write left-to-right)
  recurs; restate it explicitly in every new context.
- **Notation**: always use proper subscripts — (101)₂, (7)₈, (2F)₁₆.
- **No emojis.**
- **Numbered lists, not bullets.** She asked that points, especially the
  list of her mistakes, be numbered 1, 2, 3 rather than bulleted.
- **Write the answer's base first.** Twice she converted to the wrong
  base (asked hex, gave decimal; asked decimal, gave binary) while the
  conversions themselves were correct. Her base subscripts were also
  unclear in handwriting (octal looked like ₆, hex like ₁₀) and missing
  on some answers; after a reminder she wrote them clearly.
- **Concrete drill sets suit her.** Short worked example, then 4-8
  items, photo of handwritten work, results explained as a numbered
  list. She asks for more mock sets when she wants to be sure.
- **A representation is not an operation.** With signed numbers she
  first treated "1's/2's complement" as an operation to apply to any bit
  string and answered "read this record" tasks by re-encoding it. What
  fixed it: each representation has a "change sign" action; writing -N =
  change the sign of +N; reading = change the sign again; then a
  one-step worked example.
- **When correcting, point to the error, do not hand over the fix.**
  2026-11-16 she objected strongly ("С какого фига ты мне дал ответ")
  when an error list spelled out what goes where and then asked her to
  rewrite the line. Agreed rule: name only where the error is (which
  part, which rule from the earlier list); full fix only if she asks or
  fails a second time. She then fixed both lines herself.
- **Dense feedback shuts her down.** After a four-point correction she
  wrote "Не понимаю твои объяснения". One idea per message, a small
  table, and a tiny drill that isolates the failing sub-skill worked.
- **She sometimes invents a valid variant.** For reading 2's records she
  kept the sign bit, flipped the rest, added 1 and read sign-and-
  magnitude; it fails only on 1000 (-8). Agreed rule: negative records
  only, flip all bits.
- **Typed answers hide the method.** When she types only final answers
  (doable in decimal in her head), ask for photos of the binary steps.
- **Practice should look like the slides.** She asked for problems of
  the same type as in the presentation (own numbers are fine) and for
  the slide's own method, e.g. parity by the XOR formula rather than by
  counting ones. When she says the presentation does it differently,
  switch to the slide's method and wording.

**Recurring errors to target:**
- Swapping `x + x = x` with `x + x̄ = 1`.
- Applying `x + x̄ = 1` to a pair of *different products*:
  `B̄C + BC̄ = 1` and `ĀB̄ + AB = 1` are both wrong; nothing cancels.
- Losing a bar when merging a pair (writing B where B̄ belongs).
- Reaching for the bar-form on `B̄ + AB̄C`; it is absorption (answer B̄).
- Deleting one letter instead of the whole term (`B + BCD → B + CD` is
  wrong; absorption gives `B`).
- Believing a term used once is gone, instead of reusing it via
  `x = x + x`.
- Consensus: right verdict, wrong reason.
- Mixing the names "duality" and "inverse" while executing both
  correctly.
- Answering the wrong conversion target (see above).
- Position labels in long binary expansions: off by one at the top bit
  or a skipped label (gave 114 instead of 178, 373 instead of 187). Use
  the hex hub instead of labelling bits.
- Slips when copying or adding the final answer despite correct working
  (0.1100 written as 0.1001; 15×16 + 7 written as 240; 32+16+8+4+2 for a
  bit that was 0).
- Signed numbers: writing negatives in sign-and-magnitude when 2's
  complement was asked; writing 0 for 1 + 1 + 1 in a binary column
  (should be 1, carry 1; fixed); forgetting the minus when the result's
  first bit is 1; applying flip + 1 to a positive result; treating the
  dropped carry as a sign bit.

## Next steps

0. **Current (2026-12-08): Ch4 again, at structural (step A answers
   pending, then PORT MAP), then 4.3 onward in order.** Ch5 was
   started 2026-11-16 at 5.1 (timing diagram and NOR table correct; the
   "which device needs memory" check is unanswered) and paused when she
   asked to continue Ch4. Ch5's VHDL part (5.8) needs PROCESS and IF from
   Ch4. Ch3 multiplexers are a
   prerequisite for 5.7.6 (parallel load) and the Ch4 mux examples.

The agreed order is Ch1 -> Ch2 -> Ch3, example-driven, with a final
mixed mock and a one-page formula sheet before Monday.

1. **Ch1 is done.** If there is a spare minute before the exam: one
   more Gray -> binary with the round-trip check, and an odd-parity code.
2. **Ch2 is done** (2.10 not needed per her teacher; 2.8 skipped by her).
3. **Ch3, done 2026-10-25/26:** gates incl. NAND/NOR/XOR; 3.3 analysis
   (4-NAND XOR; needed help with the final DeMorgan step); 3.4 design
   end to end (once read ≥ as ≤ and drew OR-then-AND for a sum, then a
   fully correct design with circuit and cost); she drew the coded-lock
   circuit herself and understood the factored form via cost; 3.5.1 half
   adder correct, full adder truth table and carry correct (one misplaced
   cell in the s map). Ripple-carry check questions were not answered.
   Not done: multiplexers, decoders, code converters (she did not know
   whether they are examined).
4. **After the exam (written 2026-12-14):** draft reviewed (see "Exam
   draft review"). Waiting for her answer on what item 2) was, and for
   the official result; re-plan from there.
5. **Lab 1 (adders), report due Nov 10.** Teacher requires half adder
   (VHDL) + full adder built from two half adders + OR2 (BDF schematic),
   and a full-adder simulation; the DE10-Lite board is not required.
   Done 2026-11-07 in Quartus Prime Lite 25.1std (project C:\DL\FA,
   fulladder): ha.vhd compiles, fulladder.bdf compiles (5 pins),
   functional simulation correct for all 8 inputs (adder_in = x y cin,
   Count Value every 10 ns). Fixes she needed: extra `;` after the last
   port and "behabior" typo; VWF saved under the wrong name; Questa
   2025.2 rejects `-novopt` (remove it in Simulation Settings, per VWF
   file). She asked Claude to write the report; a filled .docx (teacher's
   template + her screenshots, Figure 3 updated to her renamed schematic)
   was sent to her, not committed (public repo). Report is finished
   except Student Name/ID, which she fills in. When she is in
   "get the deliverable done" mode she wants the file, not concept
   explanations (asked "just make the report" after an explanation of
   what a pin is). Lab template/guide are not saved in the repo
   (location question unanswered).
6. **Lab 2 (third project per her teacher): 4-bit ripple-carry adder,
   any method allowed.** Deadline and report requirements still unknown
   (asked, not answered). Concept verified: she asked what the chain of
   full adders is for; a vertical FA0..FA3 table confused her ("table is
   a bit odd"), written column addition with a carry row clicked, and she
   then solved 0101 + 0011 correctly (carries 1110, sum 1000). Built in
   the same project C:\DL\FA: fulladder.bsf symbol, adder4.bdf with four
   fulladder blocks FA0-FA3, carries c1-c3 drawn as wires, pins x0-x3,
   y0-y3, cin, s0-s3, cout (first attempt had duplicate pin names x/y/s2,
   fixed after explaining same name = same wire). Compiled: 0 errors,
   14 pins. Simulation (Waveform3.vwf): groups x, y, s in Binary; she
   used Reverse Group or Bus Bit Order and a 0001 test confirmed x0 is
   the LSB. Count Value on groups crashed Quartus (known bug on buses,
   Altera community thread); workaround: Overwrite Clock per bit (x0 20,
   x1 40, x2 80, x3 160, y0 320, y1 640, y2 1280, y3 2560, cin 5120 ns)
   with End Time 5.12 us; clocks start low. Clocks set before extending
   End Time stopped at 1 us and had to be re-applied. Final simulation
   checked correct on 0-440 ns (incl. 1111 + 0001 -> s 0000, cout 1) and
   earlier run showed cin = 1 cases correct.
7. **Lab 3: modulo-24 and modulo-60 counters** (teacher said only
   "design of modulo 24 and 60 counters"). Done the slide-47 way: two
   74160 BCD counters in a schematic, project C:\DLC\COUNTER\modulo24
   (device MAX 10 10M50DAF484C7G, set after she pressed Finish early and
   got Cyclone V). Concepts covered before wiring: MOD = modulo; 4 bits =
   MOD-16 (she answered); 74160 = MOD-10 vs 74161 = MOD-16 (first said
   74161 goes 1001 -> 0, then 1010 after a hint); BCD vs Gray (she
   confused BCD with the Gray XOR chain, and "10 states" with "after
   10"); RCO -> ENT/ENP; active-low LDN/CLRN; NAND vs AND (slide 39
   uses AND with active-high Load, 74160 needs NAND). She derived the
   23 bits herself (tens QB, units QB QA) after a format example.
   Slide 47 detail: tens CLRN is unconnected there (she noticed);
   unconnected CLRN defaults to 1. modulo24: compiled 0 errors, 10 pins,
   8 registers; simulation (clock 20 ns, groups QL/QR, Unsigned Decimal)
   counts 00-23 -> 00, carry low at 23. Group bit order was reversed
   again until Reverse Group or Bus Bit Order; she read 1000 as "8 times"
   before seeing it was 0001 mirrored. Next: modulo-60 (she should derive
   the 59 NAND inputs herself: tens 5 = QC QA, units 9 = QD QA), then the
   report. She also watched an external video on ripple MOD counters and
   proposed 5-bit/6-bit binary counters (correct for binary, but the lab
   follows the BCD slide design). DONE 2026-12-10: she derived the 59
   NAND inputs herself (tens QC QA, units QD QA), built and simulated
   modulo60 (00-59 -> 00), and the report (docx + pdf, not committed)
   was delivered.
8. **Course project: multifunctional digital clock** (received
   2026-12-23; paper report due 2027-01-03). Requirements and the 10
   report questions: `curriculum/course_project/About_the_Course_Project.md`.
   The teacher's sample design (clock.zip) is analysed in
   `curriculum/course_project/clock_sample_design.md`; the report must
   explain it and answer the questions, which require opening it in
   Quartus (old Cyclone EP1C12 device; Quartus 25.1 will ask for a new
   one). Its cnt24/cnt60 are exactly her Lab 3 counters. Teaching plan,
   one module per step with check questions: big picture -> frequency
   divider (Q5, Q7) -> counter cascade (Q1) -> time correction with
   mux2 + DFF (Q2-4, Q9, Q10) -> hourly chime zdbs (Q6) -> dynamic scan
   dtsm (Q8) -> report. Status
   2026-12-25: all 10 questions, other solutions and conclusion
   accepted; final report (10 pages, docx + pdf, not
   committed) sent to her with her own Quartus version clock_idea.bdf
   (one switch, mute, pause; compiles with 0 errors). 2026-12-28: humanized, section 4 =
   other solutions (one switch, counters in VHDL, both compiled)
   (final text at the end of the log). Left: she fills in
   name/ID/date and prints it, due Jan 3, 2027; fix whatever she asks.
   She got tired and said "i can't do it anymore": restart gently, one
   small question at a time. Works well for her: small fill-in tables
   and pointing at one table cell. Weak spots: a frequency vs "times
   slower" vs seconds; 1 flip-flop = 1 bit. At her request (2026-12-23)
   this runs through the skill `.claude/skills/report-interview`
   (explain -> ask -> judge -> deeper follow-up -> write the paragraph
   from her answer). Progress per item lives in
   `handover/report_answers_clock.md`; continue from its first item
   that is not ACCEPTED.
Per CLAUDE.md: nothing above is "done" unless it says verified with her
own correct answers. Consensus, canonical SOP from a truth table, K-map
and the circuit-building topic are explicitly not done.
