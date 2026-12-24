# Report answers: digital clock course project

Used by .claude/skills/report-interview. Status per item: NOT STARTED,
IN PROGRESS (note which key point is still missing), ACCEPTED.

## S. Setup
Status: ACCEPTED (2026-12-23)
Notes: project at C:/DLC/clock/project/clock/clock, device changed to
MAX 10 10M50DAF484C7G (location assignments removed). Figure 1 =
her clock.bdf screenshot, Figure 2 = her cnt60.bdf screenshot (not
stored in repo; ask again when building).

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
Status: ACCEPTED (2026-12-24)
Her answer (short): Needed the "what is Hz" basics and the 3-bit
counter table first. clk: answered "9" (bit number), then "4 Hz"
(2 x 2); after full explanation (512 x 2 = 1024) she did q3 = 1024/16 =
64, q7 = 256 times = 4 Hz, q9 = 1024 times = 1 Hz herself. Traced
every signal: clk -> divider, dtsm, AND after zdbs; hz1 -> seconds;
hz4 -> mux2 inst5/inst13 (purpose: minutes/hours +1 four times a second,
correction, after one follow-up); hz64 -> all DFF (purpose not yet:
add in D4); hz512 -> sound (said "part of zdbs", corrected to the AND
gate). Q7: 1024 per second (hesitated "or 60"), no correction, sound:
said "sig500 disappears", corrected to hz512; check question "what is
left without the divider" -> "clk only" (right).
To add after D: hz64 purpose in Q5; in Q7 that the switch DFFs would
get no clock (only if she gets it).
Report text:
3.1 Frequency divider. The block freq_divider (inst6) is a 10-bit
binary counter q(9..0) that adds 1 on every rising edge of clk. In a
binary counter every bit is two times slower than the bit before it:
q(0) is 2 times slower than clk, q(1) 4 times, q(2) 8 times, and so on.
The output hz512 is q(0), so clk is 2 x 512 = 1024 Hz. From this the
other outputs are:
| Output | Bit | Times slower than clk | Frequency |
| hz512 | q(0) | 2 | 512 Hz |
| hz64 | q(3) | 16 | 64 Hz |
| hz4 | q(7) | 256 | 4 Hz |
| hz1 | q(9) | 1024 | 1 Hz |
The names of the outputs match the calculated frequencies.
Question 5. Five clock signals are used:
1. clk, 1024 Hz: the input of the frequency divider, the clock of the
display block dtsm, and the tone of the sound at sig1k (AND gate with
sig1k).
2. hz1, 1 Hz: the clock of the seconds counter.
3. hz4, 4 Hz: goes into the two mux2 blocks (inst5 and inst13). During
time correction the minutes or the hours get this clock, so they add 1
four times per second.
4. hz64, 64 Hz: the clock of the three D flip-flops (see section 3.3).
5. hz512, 512 Hz: the tone of the sound at sig500 (AND gate with
sig500).
Question 7. Without the frequency divider only clk would be left,
because hz1, hz4, hz64 and hz512 all come from it. If clk went straight
into the seconds counter, the seconds would count 1024 times in one
real second, so the clock would run much too fast. Without hz4 there
would be no fast time correction. Without hz512 the sound with sig500
would disappear, but the sound with sig1k would still work, because it
uses clk.

## C. Timing module (Q1)
Status: ACCEPTED (2026-12-24)
Her answer (short): Could not see the 74160s until shown that cnt60 is
a block with its own schematic (double-click); sent cnt60.bdf = Figure
2. First said seconds clk = 1024 Hz (fell for the PIN_J4 label inside
cnt60); after pointing at the contradiction with her "+1 per second"
she found hz1, 1 edge/s, +1/s. NAND4 inputs ql0 ql3 (9) qh0 qh2 (5) =
59 right. Confused the chip's tc (RCO) with the NAND wire named tc;
after full explanation the cnt24 check (23 -> ld = 0 -> 00) was right.
Cascade: cs = 0 at 59, 1 at 00 (rising edge); first called cs an
enable (it is the minutes' clock, p/t are VCC); 10:15:59 -> 10:16:00,
minute added when 59 goes to 00 (right). Hours' clock path not yet
(comes in D2).
Report text:
3.2 Timing module. The time is counted by three counters: cnt60 for
the seconds (inst2), cnt60 for the minutes (inst1) and cnt24 for the
hours (inst). Each counter is built like in Lab 3 from two T74LS160 BCD
counters, one for the units and one for the tens, and a NAND gate
(Figure 2 shows cnt60). The T74LS160 is a VHDL version of the 74160, so
its pins have other names: p and t are ENP and ENT, ld is LDN, clr is
CLRN, and tc is RCO. In cnt60 the NAND4 gate takes ql[0], ql[3] (units
1001 = 9) and qh[0], qh[2] (tens 0101 = 5), so it gives 0 only at 59.
Its output goes to ld of both chips. When ld is 0, the chips load the
value on data at the next rising edge. data is connected to GND (0000),
so after 59 the counter shows 00. In cnt24 the NAND3 gate does the same
at 23, so the hours go from 23 back to 00.
The output of the NAND gate also leaves the block as tc. For the
seconds counter this wire is called cs, and it goes through mux2 inst13
to the clk input of the minutes counter. cs is 0 at 59 and becomes 1 at
00, so it has a rising edge exactly when the seconds go from 59 to 00.
At this moment the minutes add 1, for example 10:15:59 becomes
10:16:00.
Question 1. The clk input of the seconds counter (inst2) gets hz1 from
the frequency divider. hz1 is 1 Hz, so it has one rising edge per
second. The T74LS160 adds 1 on every rising edge when p = t = 1, so the
seconds counter adds 1 every second. When it reaches 59, the NAND4 gate
makes ld = 0, and on the next rising edge the counter loads 00 and
starts again.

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
