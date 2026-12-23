# About the Course Project (companion of About_the_Course_Project.docx)

Course project for Digital Logic Circuit. Extracted once from the .docx
(3 pages, text only, no images). Underlined text in the original is
marked _like this_.

## Design of the Multifunctional Digital Clock

### 1. Requirements

1. Function of counting time (hours, minutes & seconds).
2. Time correction by pressing pulse keys or by toggling switches.
3. Hourly chime with a speaker.
4. Time display with digital tubes by means of dynamic scan.

### 2. Design steps

The whole system can be divided into 6 modules (the original lists 5
headings):

1. **Timing module.** Realized by cascading a modulo-24 and two
   modulo-60 counters.
2. **Module of time correction.** Capable of rapidly correcting hours
   and minutes and clearing seconds to 00.
3. **Module of hourly chime.**
4. **Frequency divider.** Several pulse signals with different
   frequencies are needed, such as the high-pitched or low-pitched
   sounds, the 1 Hz reference timing signal, the signal for correcting
   time, etc.
5. **Dynamic scanner.**
   - 6 digital tubes display hours, minutes and seconds; each tube is 7
     LEDs (last section of Ch.3). A _BCD-to-7-segment decoder_ converts
     the counters' BCD output to 7-segment output.
   - _All tubes share one group of 7-segment code to save hardware, so
     all tubes would display the same number_ if there were no extra
     control.
   - Dynamic scan: each tube has an enable input. When the higher digit
     of hours is to be shown, the decoder converts it and only the
     leftmost tube is enabled; then the lower digit of hours with only
     the 2nd tube enabled; and so on. Every digit is shown in turn (a
     scan sequence). Above 25 Hz scan frequency the eye sees a stable
     display.
   - Parts needed besides the decoder: _4 multiplexers_ (time outputs
     of the counters as data inputs, one BCD code as output) and an
     additional _modulo-6 counter_ (clock above 25 Hz) whose outputs
     drive the select inputs. The counter counts 0-5 rapidly; the muxes
     pass the matching digit to the decoder, and the counter's output
     enables the matching tube.
   - The dynamic scan module is the most difficult part; it can be done
     by modular design or completely in VHDL.

The sample design is given to every classmate. Required: finish the
system analysis, and try to find some other solutions yourself.

**A paper report is due to the teacher by Jan 3, 2027.**

### Questions that must be answered in the report

In addition to detailed explanations of how the clock was implemented.
They can be answered ONLY IF the project is inspected and analyzed in
Quartus Prime.

1. Why and how does the second counter count in every second?
2. How is RAPID time correction achieved?
3. How does the second counter get cleared quickly?
4. How is the clock able to distinguish between normal timing and time
   correction?
5. Which clock (pulse) signals, in which frequency, are used, and for
   which objective respectively?
6. Specify how the **Module of hourly chime** functions.
7. What if the project is without the frequency divider?
8. Among all the components, which one implements dynamic scan?
   Specify its name, take a screenshot of it and then display the VHDL
   code.
9. Are there any flip-flops used?
10. Are there any multiplexers used? If so, what role does each of them
    play in this system? Were they customized by the developer, or were
    they built-in modules directly added to the top-level circuit
    diagram?
