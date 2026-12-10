# Final exam review (teacher's scope list)

Reformatted companion for `Review.pptx` (7 slides, slide 7 hidden in the
original). See CLAUDE.md "Curriculum file formats": read this file, not
the `.pptx`. Received 2026-12-10. Author metadata was stripped from the
`.pptx` before committing. Speaker notes contain only slide numbers.
Emphasis (colour/italic) from the slides is kept as **bold** or *italic*.

This is the scope of the final exam, chapter by chapter. Chapter numbers
match the slide decks in `curriculum/slides/` (CH4 = `04_chapterB_vhdl`).

## Slide 1 — CH1

1. Conversions between B, D, O, H
2. Conversions between true value, S&M, 1's complement & 2's complement
3. Conversions between decimal, BCD & Excess-3 code
4. Conversion between binary string & gray code

## Slide 2 — CH2

1. Graphical symbols & truth table of basic logic gates (**AND, OR, NOT,
   XOR**) [slide writes "true table"]
2. Truth table
3. Canonical SoP
4. Function simplification (simplest SOP)
5. K-map

## Slide 3 — CH3

1. Steps of analyzing combinational circuit
2. Steps of designing combinational circuit
3. Implementation with building blocks

## Slide 4 — CH4

1. Components of a VHDL file (**entity** required at least)
2. Typical examples of circuit design in VHDL (adder, flip-flop, counter)

## Slide 5 — CH5

1. *Latches not involved*
2. Expressions for edge-triggered flip-flops (D, T, JK)
3. **Implementation of a modulo-N counter**

## Slide 6 — CH6

1. Steps of designing synchronous sequential circuits (focus on design of
   sequence detector, but not "11" detector necessarily, e.g. "101",
   "1010", "1011")

## Slide 7 — Estimated Question Types and Score Distribution (hidden slide)

| Section | Share |
|---|---|
| Conversions | 22% |
| True or false [slide writes "True of false"] | 10% |
| Function simplifications | 20% |
| Analysis & Design of combinational circuits | 24% |
| Counter design | 12% |
| Construction of state diagram for sequential circuit | 12% |

The class announcement Wifey forwarded on 2026-12-09 names the first
section "Fill in blanks (22%)" instead of "Conversions"; both say 22%,
so the fill-in-blank section is most likely conversion questions (CH1).

## Notes for tutoring (what this scope rules in and out)

- CH5: latches (5.1-5.3: basic SR, gated SR, gated D latch) are out.
  In: characteristic equations of edge-triggered D, T, JK flip-flops
  (Q⁺ = D; Q⁺ = TQ̄ + T̄Q; Q⁺ = JQ̄ + K̄Q) and modulo-N counters (5.7.7).
- CH6: the slides work the "11" detector; the exam may ask "101",
  "1010", "1011" detectors, so practise building state diagrams for
  new sequences, not only the slide's one.
- CH4: VHDL file structure (entity, architecture) and the adder,
  flip-flop and counter code examples (CH4 deck, CH5 section 5.8).
- CH3: "building blocks" = adders, multiplexers, decoders (3.5-3.8).
