# Digital clock course project: items and key points

Source facts: `curriculum/course_project/clock_sample_design.md`.
Requirements and the 10 questions:
`curriculum/course_project/About_the_Course_Project.md`. Paper report
due 2027-01-03.

Work through the items in this order (it follows the signal path, so
each item uses the one before). "Required" key points must be in her
answer before it is accepted. "Deeper" points are follow-ups once the
required ones are in; put them in the report only if she gets them.

## S. Setup (no report text)

1. She opens `clock.qpf` in Quartus. The project's device is Cyclone
   EP1C12F324C8, which Quartus Prime Lite 25.1 does not support; set
   MAX 10 10M50DAF484C7G via Assignments -> Device, as in Lab 3.
2. She sends a screenshot of `clock.bdf` (Figure 1). Later figures:
   `cnt60.bdf`, `cnt24.bdf` (optional), and the dtsm block (required by
   Question 8).

## A. Task and system overview -> report sections 1 and 2

Explain: the 4 requirements; the blocks on clock.bdf: freq_divider,
three counters, two mux2, three DFF, zdbs, dtsm.

Ask: on her screenshot, which block gets the pin clk; which counter is
seconds, minutes, hours; which block drives seg and sel; what drives
speaker.

Required:
1. Pin clk goes to freq_divider (also to dtsm and to the chime AND
   gate).
2. inst2 = seconds (its clk is hz1), inst1 = minutes, inst = hours.
3. seg[6..0] and sel[2..0] come from dtsm; speaker comes from OR2.

## B. Frequency divider -> section 3.1, Questions 5 and 7

Explain: in a binary counter bit q(0) flips on every clock edge, so
its frequency is half of clk; each next bit halves it again, so
q(n) = clk / 2^(n+1). freq_divider.vhd is a 10-bit counter (q <= q+1).
Do a worked example on a different clock first (e.g. clk = 16 Hz).

Ask: with clk = 1024 Hz, the frequencies of q(0), q(3), q(7), q(9).
Then Question 5 (which signal, which frequency, what for), then
Question 7.

Required for Q5:
1. clk = 1024 Hz: input of the divider, scan clock of dtsm, high tone
   of the chime (AND2 inst34).
2. hz1 = q(9) = 1 Hz: clock of the seconds counter.
3. hz4 = q(7) = 4 Hz: fast correction (B input of both mux2).
4. hz64 = q(3) = 64 Hz: clock of the three DFFs that sample the
   switches.
5. hz512 = q(0) = 512 Hz: low tone of the chime (AND2 inst33).

Deeper for Q5: the carries act as clocks too: seconds tc (net cs)
clocks the minutes, minutes tc clocks the hours. Note for the report:
1024 Hz is worked out from the output names (hz512 = q(0) = clk/2), the
files do not state it, so write "the input clock is 1024 Hz, because
...".

Required for Q7:
1. The seconds counter would get 1024 Hz, so the clock would run 1024
   times too fast.
2. No 4 Hz for correction, no 64 Hz for the switch DFFs, no 512 Hz low
   tone.

Deeper for Q7: the display scan would still work, because dtsm uses
clk directly.

## C. Timing module -> section 3.2, Question 1

Explain: cnt60 and cnt24 are her Lab 3 counters (two T74LS160 + NAND
load). The counter's tc pin is the NAND output: 1 normally, 0 at the
last value (59 or 23), back to 1 when it reloads 00. That 0 -> 1 is a
rising edge, and it is what the next counter's clock sees.

Ask Question 1: why do the seconds count exactly once per second (where
does their clock come from, what does T74LS160 do on one edge)? Then:
at which moment do the minutes add 1, and why then?

Required for Q1:
1. Seconds clk = hz1 = 1 Hz from freq_divider.
2. T74LS160 adds 1 on each rising edge while p = t = 1 (units: VCC;
   tens: enabled by the units tc at 9).
3. One rising edge per second, so +1 per second; NAND4 detects 59,
   ld = 0, next edge loads 00.

Deeper: the minutes get the seconds tc (cs) as their clock through
mux2 inst13, so they add 1 at the 59 -> 00 step of the seconds; the
hours work the same way with the minutes tc.

## D. Time correction -> section 3.3, Questions 4, 2, 3, 9, 10

Explain mux2.vhd first: `y <= A when S='0' else B`. Then the wires:
switch -> DFF (64 Hz) -> NOT -> S. A = normal carry, B = hz4. Use a
table with the switch value, S, and what reaches the counter's clk.

### D1. Question 4 (normal timing vs correction)

Ask: for sb = 1 and for sb = 0, what reaches the minutes' clk?

Required:
1. sa (hours) and sb (minutes) choose the clock source through mux2.
2. Switch = 1 -> S = 0 -> A = normal carry = normal timing.
3. Switch = 0 -> S = 1 -> B = 4 Hz = correction.

### D2. Question 2 (rapid correction)

Required:
1. In correction the counter is clocked by hz4, so it adds 4 per second
   instead of 1 per minute (or per hour).
2. Minutes and hours are corrected separately (two mux2, sb and sa).

Deeper: hours input A = NAND2(NOT b, NOT minutes-tc) = b OR minutes-tc.
While the minutes are corrected, b = 1, so the hours see a constant 1
and get no rising edges: the hours do not change when the minutes wrap
during correction.

### D3. Question 3 (clearing the seconds)

Required:
1. Switch sc -> DFF inst15 -> clr of the seconds cnt60 (both
   T74LS160).
2. clr = 0 makes count = 0000 directly, without counting up to 59, and
   keeps it at 00 while sc = 0.

Deeper: the clear is synchronous (it is inside `rising_edge(clk)` in
T74LS160.vhd), so it happens at the next 1 Hz edge, within 1 s. The
minutes' clr is tied to VCC, so only the seconds can be cleared.

### D4. Question 9 (flip-flops)

Required:
1. Yes. Three DFF (inst12, inst14, inst15), clocked by hz64, with D =
   sa, sb, sc.
2. Purpose: they sample the switches 64 times a second, so the rest of
   the circuit gets a clean signal that changes only on a clock edge.

Deeper: the counters are flip-flops too: 6 x 4 bits in the T74LS160s,
10 in freq_divider, 3 (sel1) in dtsm. The compile report says 39
registers: 3 + 24 + 10 + 3 = 40, and one (dtsm sel1[0]) was merged with
freq_divider q[0].

### D5. Question 10 (multiplexers)

Required:
1. Yes, two mux2 on the top level: inst13 picks the minutes' clock,
   inst5 the hours' clock (normal carry or 4 Hz).
2. They are custom: mux2.vhd written by the developer and turned into a
   symbol, not a built-in Quartus module.

Deeper: inside dtsm, the case statement in process p2 is a 6-to-1
multiplexer, 4 bits wide (the "4 multiplexers" of the requirements),
also custom VHDL. Quartus warns "Found clock multiplexer mux2:inst5|Y"
and "...inst13|Y" in the 2012 map report. DFF, NOT, AND2, OR2, NAND2 are
built-in primitives.

## E. Hourly chime -> section 3.4, Question 6

Explain zdbs.vhd: the two conditions, then AND2 with the tones, then
OR2 to the speaker.

Required:
1. zdbs reads minutes and seconds (mh, ml, sh, sl), not the hours.
2. sig500 = 1 at 59:50, 59:52, 59:54, 59:56, 59:58 (one second each),
   AND 512 Hz -> five low beeps.
3. sig1k = 1 at 00:00, AND 1024 Hz (clk) -> one high beep at the full
   hour.
4. OR2 joins both into speaker.

## F. Dynamic scan -> section 3.5, Question 8

Explain: why all six tubes share one seg code; dtsm.vhd has three
processes: p1 = modulo-6 counter sel1 (0..5) on clk; p2 = multiplexer
(case) choosing the digit; p3 = BCD-to-7-segment decoder (bit order g
to a, 1 = segment on). Worked example: sel1 = 1 -> h(3 downto 0) =
hours units.

Ask: which digit is shown for sel1 = 3 and for sel1 = 4; what each
process does; why the scan must be faster than 25 Hz.

Required:
1. Name: dtsm (inst8). Screenshot of the block plus dtsm.vhd code in
   the report.
2. Three parts: modulo-6 counter, multiplexer, decoder.
3. sel says which tube is on; the same sel picks the digit.
4. One full scan = 6 clk edges: 1024 / 6 = about 171 Hz, above 25 Hz,
   so the eye sees all six digits at once.

## G. Other solutions -> section 4

The requirements ask her to "try to find some other solutions". Ask
for one change she would make and how it would work. Accept any valid
idea she can explain (what changes, how it works, what it improves).
Ideas to use only as follow-up hints after she has tried: counters
written in VHDL; dynamic scan by modular design (separate modulo-6
counter, muxes, bcd7seg.vhd, which is already in the project); cascade
by enable (ENT/ENP) with one common 1 Hz clock instead of tc as a
clock, which also removes the clock multiplexers; pulse keys instead of
switches.

## H. Conclusion -> section 5

Ask: what the design does and what she learned from it, in 2-4
sentences. Accept her points.

## Report layout

1. Task (A)
2. System overview, Figure 1 clock.bdf (A)
3. Implementation: 3.1 Frequency divider (B); 3.2 Timing module (C),
   optional figures cnt60/cnt24; 3.3 Time correction (D); 3.4 Hourly
   chime (E); 3.5 Dynamic scan, dtsm figure and code (F)
4. Answers to the 10 questions: short answers built from the accepted
   items, pointing back to section 3
5. Other solutions (G)
6. Conclusion (H)

## Progress log template (handover/report_answers_clock.md)

```
# Report answers: digital clock course project

Used by .claude/skills/report-interview. Status per item: NOT STARTED,
IN PROGRESS (note which key point is still missing), ACCEPTED.

## S. Setup
Status: NOT STARTED
Notes:

## A. Task and system overview
Status: NOT STARTED
Her answer (short):
Report text:
```

Repeat the A block for B, C, D1-D5, E, F, G, H.
