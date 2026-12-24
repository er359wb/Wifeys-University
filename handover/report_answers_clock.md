# Report answers: digital clock course project

Used by .claude/skills/report-interview. Status per item: NOT STARTED,
IN PROGRESS (note which key point is still missing), ACCEPTED.

## S. Setup
Status: ACCEPTED (2026-12-23)
Notes: project at C:/DLC/clock/project/clock/clock, device changed to
MAX 10 10M50DAF484C7G (location assignments removed). Figure 1 =
her clock.bdf screenshot (not stored in repo; ask again when building).

## A. Task and system overview
Status: ACCEPTED (2026-12-24)
Her answer (short): clk -> freq_divider (inst6). First swapped the
counters (inst = seconds, inst2 = hours); after pointing to the type
names and the clk wire: inst = cnt24 = hours, inst2 = seconds because
its cs feeds inst1 = minutes. dtsm gives seg and sel. Speaker: first
said "from zdbs"; after two follow-ups: sig500 AND hz512, sig1k AND clk,
both into OR -> speaker; zdbs inputs jm (minutes) and js (seconds).
Not covered yet: DFF/mux2/switches (add a sentence to section 2 once D
is accepted).
Report text:
1. Task. The task of this project is to analyse a multifunctional
digital clock designed in Quartus Prime. The clock has to count hours,
minutes and seconds, let the user correct the time with switches or
keys, give an hourly chime through a speaker, and show the time on six
digital tubes using dynamic scan.
2. System overview. Figure 1 shows the top-level schematic clock.bdf.
The input clk (pin J4) goes into the frequency divider freq_divider
(inst6), which has the outputs hz1, hz4, hz64 and hz512. The time is
counted by three counters. inst2 is a modulo-60 counter (cnt60) and
counts the seconds. Its output cs is used by inst1, another cnt60,
which counts the minutes. inst is a modulo-24 counter (cnt24), so it
counts the hours from 00 to 23. The block dtsm (inst8) gives the
display outputs seg[6..0] and sel[2..0]. The block zdbs (inst7) takes
the minutes (jm) and the seconds (js) from the counters. Its output
sig500 goes into an AND gate together with hz512, and sig1k goes into
another AND gate together with clk. The outputs of both AND gates go
into an OR gate, and the OR gate drives the speaker output.

## B. Frequency divider (Q5, Q7)
Status: NOT STARTED
Her answer (short):
Report text:

## C. Timing module (Q1)
Status: NOT STARTED
Her answer (short):
Report text:

## D1. Normal timing vs correction (Q4)
Status: NOT STARTED
Her answer (short):
Report text:

## D2. Rapid correction (Q2)
Status: NOT STARTED
Her answer (short):
Report text:

## D3. Clearing the seconds (Q3)
Status: NOT STARTED
Her answer (short):
Report text:

## D4. Flip-flops (Q9)
Status: NOT STARTED
Her answer (short):
Report text:

## D5. Multiplexers (Q10)
Status: NOT STARTED
Her answer (short):
Report text:

## E. Hourly chime (Q6)
Status: NOT STARTED
Her answer (short):
Report text:

## F. Dynamic scan (Q8)
Status: NOT STARTED
Her answer (short):
Report text:

## G. Other solutions
Status: NOT STARTED
Her answer (short):
Report text:

## H. Conclusion
Status: NOT STARTED
Her answer (short):
Report text:
