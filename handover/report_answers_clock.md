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
The switches sa, sb and sc are used for time correction: sa for the
hours, sb for the minutes and sc for clearing the seconds. Each switch
goes through its own D flip-flop (section 3.3).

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
hz64 purpose added to Q5 after D4. Optional for Q7: the switch DFFs
would get no clock (only if she gets it).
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
4. hz64, 64 Hz: the clock of the three D flip-flops, which take the
values of the switches sa, sb and sc and remove their bouncing.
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
Status: ACCEPTED (2026-12-25)
Her answer (short): mux2 (S=0 -> A, S=1 -> B) right at once; said
"every 59 seconds" (fixed to once per 60 s). Called hz4 "slower by 4",
then "256 per second / slower"; after full explanation (256 is vs clk;
4 per second vs 1 per 60 s) check 10:15 -> 10:40 = 6.25 s right.
Filled the sb table herself (sb 1 -> Q 1 -> S 0 -> cs normal; sb 0 ->
S 1 -> hz4 correction). Found the hours chain sa -> DFF -> NOT -> mux2
inst5 herself; sa = 0 -> S = 1 -> correction right.
Report text:
3.3 Time correction (part 1). The minutes and the hours each have
their own mux2 block, which chooses the clock for the counter. mux2 is
a 2-to-1 multiplexer: Y = A when S = 0, and Y = B when S = 1. For the
minutes (mux2 inst13), A is cs, the carry from the seconds, and B is
hz4. The select input S comes from the switch sb: sb goes into a D
flip-flop (inst14), its output Q goes through a NOT gate (inst16), and
the result b goes to S. The hours have the same chain with the switch
sa, the D flip-flop inst12, a NOT gate and mux2 inst5, and B is again
hz4.
For the hours, A does not come straight from the minutes. The tc
output of the minutes goes through a NOT gate into a NAND2 gate, and
the other input of the NAND2 is NOT b. In normal mode b = 0, so NOT b =
1 and the NAND2 output is equal to tc of the minutes. The hours then
add 1 when the minutes go from 59 to 00, for example 10:59:59 becomes
11:00:00. When the minutes are being corrected, b = 1 and NOT b = 0, so
the NAND2 output is always 1. A has no rising edge, so the hours do not
change while only the minutes are corrected.
Question 4. The clock uses the switches sa and sb to tell normal timing
from time correction. Each switch goes through a D flip-flop and a NOT
gate to the S input of a mux2. If the switch is 1, then Q = 1 and S =
0, so the mux passes A, the carry from the lower counter, and the clock
counts normally. If the switch is 0, then Q = 0 and S = 1, so the mux
passes B = hz4 and the counter is in time correction.

## D2. Rapid correction (Q2)
Status: ACCEPTED (2026-12-25)
Her answer (short): Hours speed: said "240 seconds add" twice (mixed
with my 60-second comparison); after explanation, check 08 -> 20 = 3 s
right. NAND2 (deeper point): traced it herself from the wires; filled
the b = 0 table right (A = tc of minutes, "similar to cs"); b = 1
table right (1, 1) but first said hours still change; after pointing at
her table (no rising edge): "only minutes are changing" (right).
Report text:
Question 2. During time correction the counter gets hz4 instead of the
normal carry. hz4 has 4 rising edges per second, so the minutes (or the
hours) add 1 four times per second, while normally the minutes add 1
only once in 60 seconds. For example, to change 10:15 to 10:40 the
minutes correction needs only about 25 / 4 = 6.25 seconds. The minutes
and the hours have separate switches (sb and sa) and separate mux2
blocks, so they are corrected separately. (The NAND2 detail is in
section 3.3.)

## D3. Clearing the seconds (Q3)
Status: ACCEPTED (2026-12-25)
Her answer (short): No NOT gate, sc = 0 clears, stays cleared while
held (right at once). Synchronous clear: "1 rising edge later" (right),
but called hz1 "just a bit slower than clk", then took 1024 as seconds
("17 minutes"). After full explanation, check (press at 2.3 s): "after
a second", roughly right; exact answer (at 3 s, 0.7 s later) was told
to her. Weak spot: ratio between frequencies vs time in seconds.
Report text:
Question 3. The switch sc goes through the D flip-flop inst15 to the
clr input of the seconds counter (inst2). There is no NOT gate here, so
sc = 0 gives clr = 0, and both T74LS160 chips are cleared to 0000. The
seconds do not have to count up to 59, they go directly to 00. The
clear happens on the next rising edge of hz1, so it takes one second at
most. While sc stays 0, the seconds stay at 00. When sc is 1 again, the
seconds count on from 00.

## D4. Flip-flops (Q9)
Status: ACCEPTED (2026-12-25)
Her answer (short): 3 DFF, clock hz64, D = sa sb sc (right at once).
Purpose: first only "important for correction"; bounce timing table
(first try 1 0 0 0 1, after the edge rule 1 1 1 1 0): sb changes 3
times, Q once, "MUX gets Q since it doesn't change that often" (right).
Flip-flops in counters: said 2, then 1 per chip; told 4 bits = 4 per
chip, 6 x 4 = 24; check freq_divider q(9..0) = 10 (right on second
ask). Weak spot: 1 flip-flop = 1 bit; re-check it on dtsm sel1 (3 bits)
in F.
The 2012 compile report says 39
registers = 3 + 24 + 10 + 3 - 1 merged.
Report text:
Question 9. Yes. The top-level schematic has three D flip-flops
(inst12, inst14 and inst15). Their D inputs are the switches sa, sb and
sc, and all three use hz64 as the clock. A real switch bounces: when it
is moved, its signal can change several times in a few milliseconds. A
D flip-flop copies D to Q only on a rising edge of its clock, about
every 16 ms, and keeps the old value between the edges. So sb can
change three times while Q changes only once, and the mux2 blocks get a
clean signal.
There are also flip-flops inside the counters, because one flip-flop
stores one bit. Each T74LS160 stores a 4-bit digit, so it has 4
flip-flops, and the six chips have 6 x 4 = 24. The frequency divider is
a 10-bit counter, so it has 10 flip-flops. The counter sel1 in dtsm
has 3 bits, so it has 3 flip-flops.

## D5. Multiplexers (Q10)
Status: ACCEPTED (2026-12-25)
Her answer (short): "proper timing for the minutes and hours"; filled
A = cs, B = hz4 for inst13 in a small table (tired, one question at a
time worked). Opened mux2.vhd herself: "customized since I see the vhd".
Report text:
Question 10. Yes. There are two multiplexers mux2 on the top-level
schematic, and they choose the clock for the counters. inst13 is for
the minutes: input A is cs, the carry from the seconds, for normal
timing, and input B is hz4 for time correction. inst5 does the same for
the hours: A is the carry from the minutes and B is hz4. The mux2 block
was customized by the developer. When it is opened in Quartus, it shows
the VHDL file mux2.vhd from the project, and its main line is
y<=A when S='0' else B;
There is one more multiplexer inside dtsm. The process p2 takes the six
digits of the time and passes one of them, chosen by sel1, to the
decoder. It is also written by the developer in VHDL.

## E. Hourly chime (Q6)
Status: ACCEPTED (2026-12-25)
Her answer (short): sig1k: first "minutes, seconds and hours 0", after
looking at the code "it doesn't have hours in it". sig500: 59:50, 54,
56, 58, missed 52, added it. Said 00:00 is "louder" (corrected to
higher). Sound table 59:50 to 00:01 all right: sig500, nothing, sig500,
nothing, sig1k, nothing. AND/OR wiring was found by her in A.
Report text:
3.4 Hourly chime. The block zdbs (inst7) reads the minutes and the
seconds from the counters, but not the hours, so it works the same way
every hour. It has two outputs. sig500 is 1 at 59:50, 59:52, 59:54,
59:56 and 59:58. sig1k is 1 at 00:00, when a new hour starts. Each of
them stays 1 for one second.
sig500 goes into an AND gate with hz512, and sig1k goes into an AND
gate with clk (1024 Hz). The AND gate lets the tone through only while
the signal is 1. Both AND gates go into an OR gate, which drives the
speaker.
Question 6. Before a new hour the speaker gives five low sounds (512
Hz) at 59:50, 59:52, 59:54, 59:56 and 59:58, with one second of silence
after each. At 00:00 it gives one higher sound (1024 Hz) for one
second, and then it is silent until the end of the next hour. The
module does this with the block zdbs, which finds the right time, two
AND gates, which let the tones through, and an OR gate, which joins them
into the speaker output.

## F. Dynamic scan (Q8)
Status: ACCEPTED (2026-12-25)
Her answer (short): sent the dtsm screenshot (Figure 3) and the full
dtsm.vhd. 12:34:56 with sel 011 and 100 -> 4 and 5 (right). sel1 =
modulo-6, 0 to 5 (right). Rounds per second: said 1024, then 6 edges =
6 circles; after an edge table (6 edges = 1 round, 1024/6 = 171) the
check with 60 Hz -> 10 rounds, eye sees flicker (right). Digit 1 =
0000110 -> segments c and b (right).
sel1 (2 downto 0): first "2 bits", then 3 bits = 3 flip-flops (right,
added to Q9). p2 = multiplexer, picked from three options (added to
Q10).
Report text:
3.5 Dynamic scan. The clock shows six digits, but all six tubes share
one output seg[6..0]. So the block dtsm (inst8, Figure 3) shows the
digits one after another. seg says which digit to draw, and sel says
which of the six tubes is on. The other five tubes are off at that
moment.
The VHDL code of dtsm has three processes:
1. p1 is a modulo-6 counter. sel1 counts from 0 to 5 on the rising
edges of clk, and its value goes to the output sel.
2. p2 chooses the digit for the current sel1. For example, if the time
is 12:34:56, then 011 gives the units of the minutes, 4, and 100 gives
the tens of the seconds, 5.
3. p3 is the BCD to 7-segment decoder. It changes the digit into seven
bits in the order g f e d c b a, where 1 means that the segment is on.
For example, the digit 1 is 0000110, so only the segments b and c are
on.
One full round needs 6 rising edges of clk. clk is 1024 Hz, so there
are 1024 / 6 = about 171 rounds per second. This is more than 25, so
the eye sees all six digits at the same time without flickering. With a
60 Hz clock there would be only 10 rounds per second, and the display
would flicker.
Question 8. The dynamic scan is done by the component dtsm (inst8). It
is shown in Figure 3, and its VHDL code is below. [insert dtsm.vhd]
After the code (added at her request, "need more than just picture"):
The inputs of dtsm are clk (1024 Hz) and the time from the counters: h
(hours), m (minutes) and s (seconds). The outputs are seg7out, which
draws the digit, and sel, which turns on one of the six tubes. Three
steps: p1 counts sel1 from 0 to 5 again and again, one step on every
rising edge of clk; p2 takes the digit that belongs to this sel1; p3
changes this digit into the seven segments. Table for 12:34:56: sel 000
to 101 -> h tens 1, h units 2, m tens 3, m units 4, s tens 5, s units 6.
Only one tube is on at a time, but the round repeats about 171 times
per second, so the eye sees the whole time 12:34:56.

## G. Other solutions
Status: ACCEPTED (2026-12-25)
Her answer (short): Her own idea: holding the minutes correction should
also carry into the hours, 59 -> 00 adds an hour, after 23:59 back to
00:00. Circuit change, also hers: remove the hours mux2 and connect the
minutes tc to clk of the hours ("into tc or clk"; told tc is an
output). sa no longer needed, long corrections take longer (both
right). Then proposed a double tap on the switch to change the hours.
Told to her, not asked: 08:00 -> 20:00 = 720 / 4 = 180 s; double tap
needs a press counter and the hours mux2 kept.
Verified by GHDL simulation of the design's VHDL (2026-12-25), from
00:00:00 with sb = 0: her version gives 01:04 at 16 s, 12:00 at 180 s,
23:56 at 359 s, 00:04 at 361 s; the sample design keeps hours at 00.
She wants to build it in Quartus (asked 2026-12-25): Save As
clock_idea.bdf, delete sa, inst12, inst21, inst5, inst17, inst18,
inst19, wire inst1.tc to inst.clk; screenshot = Figure 4.
She built clock_idea.bdf (one switch); wiring checked from her
screenshot, correct = Figure 4. Then asked for the double press version.
Plan: Moore FSM press_ctrl (clk = hz64, key = inst14.Q, active low);
sel_min -> inst13.S (NOT inst16 removed), sel_hour -> S of a new mux2
for the hours (A = inst1.tc, B = hz4, Y -> inst.clk). Simulated in GHDL:
short press nothing, hold 5 s +19 min, double press + 3 s hold +12 h,
normal timing still right. Asked her to fill the state table (4 blanks:
GAP pressed -> HOUR, GAP timeout -> IDLE, MIN/HOUR released -> IDLE)
before giving the code:
```vhdl
library ieee; use ieee.std_logic_1164.all; use ieee.std_logic_unsigned.all;
entity press_ctrl is
  port(clk,key:in std_logic; sel_min,sel_hour:out std_logic);
end press_ctrl;
architecture behave of press_ctrl is
  type state_type is (IDLE,PRESS1,GAP,MIN,HOUR);
  signal state:state_type:=IDLE;
  signal t:std_logic_vector(4 downto 0):="00000";
begin
  process(clk)
  begin
    if rising_edge(clk) then
      t<=t+1;
      case state is
        when IDLE   => t<="00000"; if key='0' then state<=PRESS1; end if;
        when PRESS1 => if key='1' then state<=GAP; t<="00000";
                       elsif t=31 then state<=MIN; end if;
        when GAP    => if key='0' then state<=HOUR;
                       elsif t=31 then state<=IDLE; end if;
        when MIN    => if key='1' then state<=IDLE; end if;
        when HOUR   => if key='1' then state<=IDLE; end if;
      end case;
    end if;
  end process;
  sel_min<='1' when state=MIN else '0';
  sel_hour<='1' when state=HOUR else '0';
end behave;
```
Instead of the double press she chose "make 1 and 2" (mute + pause)
from a list. Sent her clock_v2.bdf (2026-12-25), generated from
clock.bdf = one-switch idea plus: mute: AND2 inst24 (OR2 out, pin
mute_n) -> speaker. Pause: pin run -> DFF inst12 clocked by NOT hz1
(inst22), Q AND hz1 (inst23) = hz1_run -> seconds clk. The DFF on the
falling edge is needed: plain AND gave 3 extra seconds in simulation.
Limit: sc cannot clear while paused (no clock edge). Netlist checked
and logic simulated in GHDL; not yet opened in Quartus. Waiting for:
her answers on the two gates, Analysis & Synthesis result, screenshot.
Then rewrite section 4/5 text and add the figure.
She builds it HERSELF in clock_idea.bdf (clock_v2.bdf is only for
comparison). Mute done and checked: OR2 inst4 -> AND2 inst5 (+ mute_n)
-> speaker. Pause: AND2 inst9 -> inst2.clk; inputs NOT hz1 (inst17) and
run_q = Q of DFF inst12 (D = run). Her NOT sits at the AND2, not at the
DFF clock: also right if inst12 clock = hz1 directly (simulated in GHDL,
no extra seconds; without the DFF 2-3 extra). Missing: hz1 on the inst12
clock. A pause takes effect after the current second ends. Then compile,
screenshot = figure, rewrite section 5 text.
2026-12-25: her clock_idea.bdf is finished (inst12 clock = hz1) and full
compilation in Quartus 25.1 was successful: 0 errors, 15 warnings, MAX 10
10M50DAF484C7G, 92 logic elements, 39 registers, 16 pins. Waiting for:
full schematic screenshot (Figure 4) and her answers on mute_n = 0 and
run = 0.
Her answers: mute_n = 0 -> no sound (accepted). run = 0 -> "stops for
correction time" (mixed pause with sb; explained, use both together).
Why the seconds stop (no rising edge on clk): she said "idk, just write
it", so that text is mine, not hers; ask her once before the defence.
FINAL text of sections 5 and 6 as in the report sent 2026-12-25 (replaces
the older text below and in H; figures 4-6 = crops of her screenshots):
5. Other solutions
I made my own version of the clock in the file clock_idea.bdf. It has
three changes. The full compilation in Quartus Prime for the MAX 10
device was successful, with 0 errors.
5.1. One switch for the time correction
In the sample design the hours do not change while the minutes are
corrected. My idea is to let the minutes always push the hours, also
during correction. Then the user holds only one switch, sb. The minutes
run fast, every step from 59 to 00 adds one hour, and after 23:59 the
clock goes back to 00:00.
To do this, I removed the multiplexer of the hours (inst5) and the NAND2
gate before it, and connected the tc output of the minutes counter
directly to the clk input of the hours counter (Figure 4). The switch sa
is not needed any more, so this part of the circuit is simpler.
[Figure 4. The minutes counter (inst1) drives the hours counter (inst)
directly]
The disadvantage is that a big change takes longer. To go from 08:00 to
20:00 the minutes have to make 720 steps, which is 180 seconds at 4 Hz,
while in the sample design the hours correction needs only 3 seconds.
5.2. Sound switch
I added an input mute_n and an AND2 gate before the speaker (Figure 5).
When mute_n is 1, the hourly chime works as usual. When mute_n is 0, the
output of the AND2 gate is always 0, so there is no sound, for example
at night.
[Figure 5. The sound switch mute_n]
5.3. Pause
I added an input run that stops the seconds (Figure 6). When run is 1,
the AND2 gate (inst9) passes the 1 Hz signal to the seconds counter.
When run is 0, the output of the gate stays 0. There are no rising edges
on clk, so the counter keeps its value and the time stands still.
[Figure 6. The pause circuit in front of the seconds counter (inst2)]
The switch can bounce, and without protection every bounce could add an
extra second. For this reason run goes through a D flip-flop (inst12).
It changes run_q only on the rising edge of hz1. At this moment the NOT
gate gives 0 to the AND2 gate, so the change cannot reach the counter.
The pause is also useful for setting the time. The minutes can still be
corrected with sb, because they use hz4 and not the seconds. The user
can stop the clock, set the time, and start it at the right moment.
6. Conclusion
This project is a digital clock that shows the time on a display and
also makes sounds. It gives low sounds at 59:50, 59:52, 59:54, 59:56 and
59:58 and a higher sound when a new hour starts. The clock is built so
that the minutes and the hours can be corrected separately, which is the
fastest way to set the time. In my own version one switch corrects both
the minutes and the hours, the sound can be turned off, and the clock
can be paused.

Older accepted text (superseded):
4. Other solutions. In the sample design the hours do not change while
the minutes are corrected. My idea is to let the minutes always push
the hours, also during correction. Then the user holds only one switch,
sb. The minutes run fast, every step from 59 to 00 adds one hour, and
after 23:59 the clock goes back to 00:00.
To do this, the multiplexer of the hours (inst5) and the NAND2 gate
before it can be removed, and the tc output of the minutes counter can
be connected directly to the clk input of the hours counter. The switch
sa is not needed any more, so the circuit is simpler.
The disadvantage is that a big change takes longer. To go from 08:00 to
20:00 the minutes have to make 720 steps, which is 180 seconds at 4 Hz,
while in the sample design the hours correction needs only 3 seconds.
Another option is to keep the multiplexer of the hours and use a double
press of the same switch to correct the hours. This would need a small
extra circuit that counts the presses.

## H. Conclusion
Status: ACCEPTED (2026-12-25)
Her answer (short): the clock has a display and a sound maker with
sounds at 59:50, 52, 54, 56, 58 and another one at the new hour ("louder",
means higher); minutes and hours can be corrected separately, which is
the fastest way. Did not say what she learned or what was hardest;
not invented in the text.
Report text:
5. Conclusion. This project is a digital clock that shows the time on a
display and also makes sounds. It gives low sounds at 59:50, 59:52,
59:54, 59:56 and 59:58 and a higher sound when a new hour starts. The
clock is built so that the minutes and the hours can be corrected
separately, which is the fastest way to set the time.

## Second "other solution": counters in VHDL (2026-12-28)

"Other solutions" in the task = the same clock done another way. 4.1 fits;
mute and pause are extra features. She asked for another way and asked me
to make it. Sent her cnt60v.vhd, cnt24v.vhd and matching .bsf symbols
(same size and pins as cnt60/cnt24, so they swap in place in a copy
clock_vhdl.bdf). GHDL: full clock compared with the original counters
over about 75 min of clock time incl. sc, sb and 23 -> 00, always equal.
Her laptop cannot be reached from the cloud session (no Remote Control
folder listed), so she got a finished schematic clock_v3.bdf = her
clock_idea.bdf logic with cnt60v/cnt24v already placed (netlist checked).
Compiled by her 2026-12-28, Quartus 25.1: 0 errors, 17 warnings, 94 logic
elements, 39 registers, 16 pins (74160 version: 92, 39, 16). She sent the
full schematic screenshot. "29, which branch?" -> "branch 2, 30" (right at once). In the report as
section 4.2, full schematic = Figure 7. cnt24v is the
same with 2 and 3 and without clr. The code is mine; ask her to explain
the four branches before it goes into the report.

```vhdl
LIBRARY ieee;
USE ieee.std_logic_1164.ALL;
USE ieee.std_logic_unsigned.ALL;

entity cnt60v is
  port(clk,clr:in std_logic;
       ql,qh:out std_logic_vector(3 downto 0);
       tc:out std_logic);
end cnt60v;

architecture behave of cnt60v is
signal low:std_logic_vector(3 downto 0);
signal high:std_logic_vector(3 downto 0);

begin
  process(clk)
    begin
      if rising_edge(clk) then
        if clr='0' then
          low<="0000";
          high<="0000";
        elsif high=5 and low=9 then
          low<="0000";
          high<="0000";
        elsif low=9 then
          low<="0000";
          high<=high+1;
        else
          low<=low+1;
        end if;
      end if;
  end process;

  tc<='0' when high=5 and low=9 else '1';
  ql<=low;
  qh<=high;
end behave;
```

## FINAL report text (2026-12-28)

She asked: no question-answer layout, answers woven into the text, key
answers highlighted (bold), no table for the questions at the end. Then
rewritten with her own humanize-text skill. This replaces all "Report
text" above. ** marks bold.
Section 4 explains her clock (clock_v3.bdf) part by part like section 3; the
paragraph about Cyclone and compilation was removed at her request.

### 1. Introduction

The clock in this project was designed in Quartus Prime. It counts
hours, minutes and seconds and shows them on six digital tubes. The time
can be corrected with switches, and a speaker makes a sound before every
new hour.

I start with the sample design: first the whole circuit, then each part
of it. Section 4 explains my own solution in the same way. The answers
to the ten questions are inside the text in **bold**, and section 6
shows where to find them.

### 2. System overview

Figure 1 on the next page is the top-level schematic, clock.bdf. The
only clock input is clk. It goes into the block freq_divider, which
makes four slower signals from it.

The time is kept by three counters: inst2 for the seconds, inst1 for the
minutes and inst for the hours. The first two are modulo-60 counters
(cnt60) and the last one is modulo-24 (cnt24). When the seconds finish a
round they push the minutes, and the minutes push the hours.

On the right side there is dtsm, the block for the display. At the
bottom there is zdbs, which turns on the sound when a new hour is close.
The user has three switches: sa corrects the hours, sb corrects the
minutes and sc clears the seconds.

[Figure 1. Top-level schematic of the clock (clock.bdf)]

### 3. How the sample design works

#### 3.1 Frequency divider

clk is 1024 Hz, too fast for counting seconds, so the block freq_divider
(inst6) makes slower signals from it. Inside there is a 10-bit binary
counter q that adds 1 on every rising edge of clk. Each bit of a binary
counter is two times slower than the bit before it. For example, q(9) is
1024 times slower than clk, and this gives exactly 1 Hz. **The circuit
uses five clock signals:**

[table: [[Signal,Bit of q,Frequency,Used for],[clk,input,1024 Hz,divider, display, high sound],[hz512,q(0),512 Hz,low sound before a new hour],[hz64,q(3),64 Hz,D flip-flops after the switches],[hz4,q(7),4 Hz,fast time correction],[hz1,q(9),1 Hz,counting the seconds]]]

What if there is no frequency divider? Then only clk is left. If clk
goes straight to the seconds counter, **the clock runs 1024 times too
fast**. There is also no fast correction and no low sound, because hz4
and hz512 come from the divider. The high sound still works, since it
uses clk itself.

#### 3.2 Counting the time

The counters are built like the ones in Lab 3, from two T74LS160 chips
(units and tens) and a NAND gate. The chips cannot be seen in clock.bdf;
you have to double-click cnt60 to open its schematic (Figure 2).
T74LS160 is a VHDL version of the 74160 with other pin names: p and t
are ENP and ENT, ld is LDN, clr is CLRN.

[Figure 2. Inside the modulo-60 counter (cnt60.bdf)]

**The seconds counter counts every second because its clk input gets
hz1.** At 1 Hz there is one rising edge per second, and the counter adds
1 on each rising edge.

After 59 it has to start again. The NAND gate takes the bits that are 1
in the number 59 (0101 for the tens, 1001 for the units), so its output
is 0 only at 59. This output goes to ld of both chips. With ld = 0 they
load 0000 on the next rising edge, and after 59 comes 00. In cnt24 the
gate does the same at 23.

The NAND output has a second use. In the seconds counter it leaves the
block as the wire cs and goes to the minutes. cs is 0 at 59 and goes
back to 1 at 00, and this rising edge adds 1 to the minutes: 10:15:59
becomes 10:16:00.

#### 3.3 Time correction

Normally the minutes move once in 60 seconds, so setting the clock this
way would take very long. **For fast correction the counter gets hz4 as
its clock, and then it makes 4 steps per second.** To go from 10:15 to
10:40 we need 25 steps, about 6 seconds.

The clock of the minutes is chosen by the multiplexer mux2 (inst13). Its
input A is cs, the carry from the seconds, and its input B is hz4. **The
switch sb tells the clock which mode it is in.** When sb is 1, the
select input S is 0 and the minutes get cs, which is normal timing. When
sb is 0, S is 1 and the minutes get hz4. The values of sb and S are
opposite because there is a NOT gate between them.

The hours have their own switch sa and their own multiplexer inst5, so
they are corrected separately. But there is a problem: when the minutes
run fast they pass 59 again and again, and each time they could push the
hours. The NAND2 gate before inst5 stops this. While sb is 0 its output
stays at 1, so the hours get no rising edges from the minutes.

#### 3.4 Clearing the seconds

The seconds have no fast correction. They have the switch sc, which goes
through a D flip-flop (inst15) to the clr input of the counter. **When
sc is 0, both chips are cleared and the seconds go directly to 00**,
without counting up to 59 first. This happens on the next rising edge of
hz1, so it takes one second at most. The seconds stay at 00 until sc is
1 again.

#### 3.5 Hourly chime

The sound is the same every hour, so the block zdbs (inst7) needs only
the minutes and the seconds. **The speaker gives a low sound at 59:50,
59:52, 59:54, 59:56 and 59:58, and a high sound at 00:00.** Each one is
one second long.

zdbs decides when to play. Its output sig500 is 1 at the five moments
before the new hour, and sig1k is 1 at 00:00. The sounds come from the
clock signals: one AND gate lets hz512 through while sig500 is 1, and
another lets clk (1024 Hz) through while sig1k is 1. Both gates go into
an OR gate, and its output is speaker.

#### 3.6 Dynamic scan

All six tubes share the same seven wires, seg[6..0]. If they were all on
together, they would show the same digit six times. So the digits are
shown one after another, and **the component that does it is dtsm
(inst8)**, shown in Figure 3. Its output seg draws the digit and its
output sel turns on one tube.

[Figure 3. The dynamic scan block dtsm (inst8)]

This is one full round when the time is 12:34:56:

[table: [[sel,000,001,010,011,100,101],[Digit taken,h tens,h units,m tens,m units,s tens,s units],[Shown,1,2,3,4,5,6]]]

A round takes 6 rising edges of clk, so there are 1024 / 6 = about 171
rounds per second. Above 25 the eye sees a stable picture, and all six
digits seem to be on at the same time. With a 60 Hz clock there would be
only 10 rounds per second and the display would flicker.

The VHDL code below has three processes. The first, p1, counts sel1 from
0 to 5 again and again. p2 takes the digit that belongs to this value of
sel1, and p3 changes the digit into seven segments. The digit 1, for
example, becomes 0000110, which means that only the segments b and c are
on.

The code of dtsm.vhd:

[code of dtsm.vhd]

#### 3.7 Flip-flops and multiplexers

**There are three D flip-flops in the top-level schematic: inst12,
inst14 and inst15**, one after each switch. They are needed because a
real switch bounces: when we move it, its signal jumps several times in
a few milliseconds. The flip-flop looks at the switch only on the rising
edges of hz64, about every 16 ms, and the jumps between two edges do not
get through.

The counters have flip-flops inside too, one for each bit. The six
T74LS160 chips have 6 × 4 = 24, the frequency divider has 10 and the
counter sel1 in dtsm has 3.

**There are two multiplexers mux2: inst13 chooses the clock of the
minutes and inst5 the clock of the hours. Both are customized.** I
opened mux2 in Quartus and it showed the file mux2.vhd, written by the
developer, with the line y<=A when S='0' else B; in it. One more
multiplexer is written inside dtsm: the process p2, which passes one of
the six digits to the decoder.

### 4. My solution

My clock does the same work as the sample design, but the counting and
the time correction are made in another way. It also has two new
switches: run for a pause and mute_n for the sound. The frequency
divider, the display block dtsm and the block zdbs are the same as in
section 3, so here I explain the other parts. The complete schematic is
on the last page (Figure 7).

#### 4.1 Counting the time

The seconds (inst2) and the minutes (inst1) are counted by the block
cnt60v, and the hours (inst) by cnt24v. There are no T74LS160 chips
inside. Each counter is one VHDL file, and this is the main part of
cnt60v.vhd, where low is the units digit and high is the tens digit:

[process and tc line of cnt60v.vhd]

On every rising edge only one branch is performed. If the counter shows
29, low is 9 but high is 2, so the branch low=9 is performed and the
next number is 30. The branch for 59 has to stand above it, because at
59 low is 9 too, and without this order the counter would go to 60. The
hours counter cnt24v.vhd is written in the same way for 23 and has no
clr.

The output tc is 0 only at the last number, 59, and goes back to 1 at
00. This rising edge pushes the next counter. The tc of the seconds is
the wire cs, which goes through mux2 to the minutes. The tc of the
minutes is the wire cm, and it goes straight to clk of the hours (Figure
4).

[Figure 4. The minutes counter cnt60v pushes the hours counter cnt24v through the wire cm]

This circuit uses 94 logic elements, and with the T74LS160 chips it was
92, so the size is almost the same. But the VHDL counter is easier to
change: for another modulo I only need other numbers in the code.

#### 4.2 Time correction

The time is corrected with one switch, sb. When sb is 1, mux2 (inst13)
gives cs to the minutes and the clock counts normally. When sb is 0, it
gives hz4, and the minutes make 4 steps per second. The hours follow the
minutes: every step from 59 to 00 adds one hour, and after 23:59 the
clock goes back to 00:00.

In the sample design the hours stand still while the minutes are
corrected, so they need their own switch sa, a second multiplexer and a
NAND2 gate. My clock works without these parts. The disadvantage is that
a big change is slow. To go from 08:00 to 20:00 the minutes have to make
720 steps, which is 180 seconds; in the sample design it takes 3
seconds.

The seconds are cleared with the switch sc, the same as before.

#### 4.3 Pause

The switch run stops the clock. The 1 Hz signal does not go directly to
the seconds counter; it goes through the AND2 gate inst9 (Figure 5), and
the output hz1_run is the clock of the seconds. When run is 1, the
signal goes through. When run is 0, the gate gives only 0; there are no
rising edges, and the seconds stand still.

[Figure 5. The pause circuit]

The switch bounces, and every jump could add an extra second. That is
why there is a D flip-flop (inst12) after it. The flip-flop changes
run_q only on the rising edge of hz1, and at this moment the AND2 gate
already has 0 from the NOT gate, so the counter does not see the change.

The pause can also be used for setting the time. The minutes still react
to sb, because in correction they use hz4 and do not need the seconds.
The user can stop the clock, set the time and start it again at the
right moment.

#### 4.4 Sound

The sound is made in the same way as in the sample design, with zdbs,
two AND gates and an OR gate. After the OR gate there is one more AND2
gate with the switch mute_n (Figure 6). When mute_n is 1, the sound goes
to the speaker. When it is 0, the output of the gate is always 0 and the
speaker is silent, for example at night.

[Figure 6. The sound circuit with the switch mute_n]

### 5. Conclusion

This project is a digital clock that shows the time on a display and
also makes sounds: low ones at 59:50, 59:52, 59:54, 59:56 and 59:58 and
a higher one when a new hour starts. The minutes and the hours are
corrected separately, and this is the fastest way to set the time. My
solution needs only one switch for it but is slower (180 seconds against
3 for a change of 12 hours). With the counters in VHDL the clock works
the same way and has almost the same size. It can also be paused, and
its sound can be turned off.

### 6. Where the questions are answered

Questions 5 and 7 (clock signals, frequency divider) are answered in
section 3.1 and question 1 (counting every second) in section 3.2.
Questions 2 and 4 about the time correction are in section 3.3, question
3 about clearing the seconds is in 3.4, and question 6 about the hourly
chime is in 3.5. The dynamic scan with its screenshot and code (question
8) is in section 3.6. The flip-flops and the multiplexers (questions 9
and 10) are in section 3.7.

[Figure 7. Top-level schematic of my clock (clock_v3.bdf)]
