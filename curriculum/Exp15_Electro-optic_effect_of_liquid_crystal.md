# Experiment 15 — Electro-optic Effect of Liquid Crystal

Read-optimized companion to `Exp15_Electro-optic_effect_of_liquid_crystal.pdf`
(19 lab slides from the physics experiments course, received 2026-12-16).
`[sN]` = slide number in the PDF. Figures described in words. The cover
slide's institution banner and school name were removed for privacy.
`[slide note: ...]` = an inconsistency between slides, flagged here.

## Background [s2–5]

- **Origin** [s2]: 1877, Otto Lehmann (German physicist) first observed
  liquid crystals with a polarizing microscope. 1883, Friedrich Reinitzer
  (plant physiologist) saw that cholesteryl benzoate has **two melting
  points**.
- **What a liquid crystal is** [s2]: a phase between liquid and solid.
  - Liquid-like: flows, cannot resist shear, forms and merges droplets.
  - Crystal-like: **anisotropic** optical, electrical and magnetic
    properties (depend on direction), and molecules ordered periodically in
    one or more directions.
- **Classification** [s3]: nematic, cholesteric, smectic (A, C), columnar.
  Figure: rod-shaped molecules; nematic = all point roughly the same way
  (director **n**), no layers; cholesteric = the pointing direction twists
  from layer to layer (pitch P); smectic = also arranged in layers (A: rods
  perpendicular to layers, C: tilted); columnar = disc-shaped molecules
  stacked in columns.
- [s4] "Liquid crystalline artwork": colourful polarizing-microscope
  textures of each phase.
- **Applications** [s5]: 1972 first LCD watch; 1973 Sharp EL-805 first LCD
  calculator; LCDs in notebooks, handhelds, projectors; 1981 Epson HX-20
  first portable computer with LCD; 1989 NEC UltraLite first notebook.

## I. Objectives [s6]

1. Measure the **electro-optic curve** (transmittance vs voltage) and get the
   **turn-off voltage** and the **threshold voltage**.
2. Measure the **contrast ratio** at different **viewing angles** of the LCD.
3. Understand how an LCD **displays** images.

## II. Principle [s7–11]

### 1. Electro-optic effect [s7]

- A liquid crystal molecule can be treated as an **electric dipole**. An
  applied electric field turns the dipoles to line up with the field, which
  changes how the molecules are arranged, and so changes the optical
  properties. This is the **electro-optic effect**.
- Figure: a cell between two polarizers P1 (top) and P2 (bottom), with an
  AC source and switch connected to the cell's electrodes.
  - Left, switch open (no voltage): the molecules form a twisted stack
    (labelled "cholesteric mesophase"); natural light → P1 → through the
    twisted layer → P2 → **transmitted polarized light** comes out.
  - Right, switch closed (voltage on): the molecules stand straight along
    the field (labelled "nematic mesophase"); no light comes out of P2.
  - **Turn off (no voltage): translucent (light passes). Turn on (voltage):
    blocks light.**
  - [slide note: in the standard textbook name this is a **twisted nematic
    (TN)** cell; the slide calls the twisted state "cholesteric".]

### 2. Electro-optic curve [s8]

- Graph: transmittance T (%) vs voltage (0–6 V). T ≈ 100% up to about 1 V,
  drops steeply between about 1 V and 2 V, then stays near 0–5% up to 6 V.
- Two dashed lines are marked: **threshold voltage** at T ≈ 90% (where T
  starts to fall) and **turn-off voltage** at T ≈ 10% (where the switch is
  practically off).

### 3. Time response [s9]

- Top trace: square voltage pulse on the electrodes (t in ms). Bottom
  trace: transmittance. When the voltage switches on, T falls with a delay;
  when it switches off, T rises back with a delay.
- **t_d** (fall time, on the falling edge) and **t_u** (rise time, on the
  rising edge) = times the molecules take to respond to the voltage
  switching. Dashed horizontal lines on the figure mark the levels between
  which they are measured (near the top and near the bottom of the T
  trace).
- Shorter response time → better LCD performance for moving images.

### 4. Viewing-angle characteristic [s10]

- Left figure: angles measured from the normal (perpendicular) to the
  screen: horizontal θ_L, θ_R (left/right), vertical φ_H, φ_L (12 o'clock
  and 6 o'clock directions); 0° = straight on, 90° = along the screen.
- Right figure: polar plot of equal-contrast lines (contours 2, 3, 5, 10,
  20) over directions 0–360°. Contrast is high only in a limited range of
  directions and is not symmetric.
- **Contrast ratio** = "the ratio of transmitted light intensity when the
  optical switch is turned on and off". In the procedure (step 4) this is
  T_max (0 V, bright) ÷ T_min (2 V, dark). It changes with viewing angle →
  the **viewing-angle characteristic**.

### 5. Image display [s11]

- To show the number "2" on a matrix of liquid crystal switches (pixels):
  rows A–E, columns a–f. Each pixel sits at a crossing of a row electrode
  and a column electrode. Lit pixels for "2": A-c, A-d; B-b, B-e; C-d; D-c;
  E-b, E-c, E-d, E-e.
- Left figure: a large grid of row and column electrodes (the dot matrix).

## III. Instruments [s12]

- Liquid crystal testing meter (laser emitter on the left, LCD on a
  rotating turntable with an angle scale, laser receiver on the right,
  dot-matrix key board, two digital displays: voltage and transmittance).
- Digital storage oscilloscope (for the response time; the photo shows a
  square wave on CH1 and a slower falling curve on CH2).

## IV. Steps [s13–15]

1. **Set-up** [s13]: insert the LCD into the slot on the turntable. Power and
   laser on; **preheat the laser 10–20 min**. Mode switch → **static
   full-screen**. Turntable at **0** and fixed. Adjust the laser so it hits
   the LCD **perpendicularly**. Move the receiver until transmittance is
   **maximum at 0 V**; then use the knob to set the display to **100**.
2. **Threshold and turn-off voltage** [s14]: static full-screen mode. Set
   U = 0, 0.5, 0.8, 1.0, 1.2, 1.3, 1.4, 1.5, 1.6, 1.7, 2.0, 3.0, 4.0, 5.0,
   6.0 V in turn; record T at each. **Repeat 3 times.**
3. **Time response** [s14]: in **static flicker** mode, view the response
   curve on the digital storage oscilloscope; measure **rise time Δt1** and
   **fall time Δt2**. [slide note: s9 calls them t_u and t_d.]
4. **Horizontal viewing angle** [s15]: set the transmittance display to 0 and
   100. At **0 V**, turn the LCD from **−85° to +85° in 5° steps**; at each
   angle record the maximum transmittance **T_max**. Then at **2 V**, repeat
   the angles and record the minimum transmittance **T_min**.
5. **Vertical viewing angle** [s15]: power off, take out the LCD, **rotate it
   90°**, put it back, power on, repeat step 4.
6. **Image display** [s16]: mode switch → **image display**. Each key on the
   matrix board = one pixel. At the start every pixel is on (light passes);
   pressing a key toggles that pixel, so dark (or lit) pixels can form a
   character. The key in the upper-right corner clears the screen.

## V. Data tables [s17–18]

**Table I** — transmittance vs voltage:

    U (V) | 0 | 0.5 | 0.8 | 1.0 | 1.2 | 1.3 | 1.4 | 1.5 | 1.6 | 1.7 | 2.0 | 3.0 | 4.0 | 6.0
    T     |   |     |     |     |     |     |     |     |     |     |     |     |     |

[slide note: step 2 also lists 5.0 V, which Table I leaves out.]

**Table II** — contrast ratio vs viewing angle. Rows: Visual angle, T(V1),
T(V2), D. Angles: 0, 5, 10, …, 65 and −5, −10, …, −70.

- T(V1) = transmittance at V1 = 0 V (T_max); T(V2) = transmittance at
  V2 = 2 V (T_min); D = contrast ratio = T(V1)/T(V2) = T_max/T_min.
- [slide note: step 4 says −85° to +85°, the table only has columns to +65°
  and −70°.]

## VI. Thinking questions [s19]

1. Does an LCD display information by emitting light itself?
2. "If the incident light is natural light, the light coming out should also
   be natural light." Is this correct?
3. What happens if the light incident on the liquid crystal is linearly
   polarized?
