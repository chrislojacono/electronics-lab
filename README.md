# Electronics lab

Learning to read schematics, simulate circuits in LTspice, and then build, test and fix them on a real bench.

## How each exercise works

1. **Calculate first.** Work the numbers by hand (or in a notes file) before you open LTspice. This is the part that teaches you.
2. **Simulate.** Open the `.asc` (or draw it yourself from exercise 3 on), run it, and compare with your numbers.
3. **Break it on purpose.** Change one value, predict what happens, run it again. This is how you learn to troubleshoot.
4. **Build it** (when you have parts). Measure with a multimeter and compare against the sim.
5. **Write down results** in the "My results" table at the bottom of the exercise's `README.md`: calculated, simulated, measured, and anything that surprised you.

A row is done when all three numbers agree within a few percent, or you can explain why they don't.

## Progress

| # | Exercise | What it teaches | Calc | Sim | Built | Notes |
|---|----------|-----------------|:----:|:---:|:-----:|-------|
| 1 | [Voltage divider](exercises/01-voltage-divider/) | Ohm's law, series circuits, loading | [ ] | [ ] | [ ] | |
| 2 | [RC low-pass filter](exercises/02-rc-lowpass/) | Capacitors, time constant, cutoff frequency | [ ] | [ ] | [ ] | |
| 3 | LED current limit | Diode forward drop, choosing a resistor | [ ] | [ ] | [ ] | |
| 4 | RC high-pass / coupling cap | Blocking DC, passing AC | [ ] | [ ] | [ ] | |
| 5 | Rectifier and smoothing cap | AC to DC, ripple | [ ] | [ ] | [ ] | |
| 6 | Zener regulator | Simple voltage regulation, power ratings | [ ] | [ ] | [ ] | |
| 7 | Transistor switch | Driving a load from a logic pin | [ ] | [ ] | [ ] | |
| 8 | Common-emitter amplifier | Biasing, gain | [ ] | [ ] | [ ] | |
| 9 | Op-amp amplifiers | Inverting and non-inverting gain | [ ] | [ ] | [ ] | |
| 10 | 555 blinker | Oscillators, putting it all together | [ ] | [ ] | [ ] | |

## Exercises 3 to 10

Exercises 1 and 2 have finished schematics and walkthroughs. From 3 on, draw the schematic yourself: make a folder `exercises/NN-name/`, save your `.asc` there, and add a `README.md` with your calculations and a results table like the one in exercise 1. The target numbers below let you check your work.

### 3. LED current limit
5 V supply, a resistor, and a red LED (`QTLP690C` in LTspice: place a `diode`, right-click, Pick New Diode). Pick R so the LED runs at about 10 mA.
- Formula: `R = (Vsupply - Vled) / I`. Assume a red LED drops about 2 V.
- Check: simulate and plot `I(D1)`. Then work out the resistor's power, `P = I^2 * R`.
- Try: swap to a white LED (`NSPW500BS`). Why does the current drop?

### 4. RC high-pass
Swap R and C from exercise 2 (C in series, R to ground). Same 1 kOhm and 100 nF.
- Formula: same cutoff, `fc = 1 / (2*pi*R*C)`, but now low frequencies are blocked.
- Check: in `.ac`, the output is -3 dB at about 1.59 kHz and flat above it. Feed it a square wave in `.tran` and explain the spikes.

### 5. Rectifier and smoothing cap
`SINE(0 17 60)` source (about 12 V RMS), a `1N4007` diode, a 1000 uF cap, and a 1 kOhm load. Run `.tran 100m`.
- Formula: peak DC is about `Vpeak - 0.7 V`; ripple is about `I_load / (f * C)`.
- Check: you should see roughly 16.3 V with about 0.27 V of ripple.
- Try: drop the cap to 100 uF. Then build a full-wave bridge (4 diodes) and see the ripple halve.

### 6. Zener regulator
12 V supply, a series resistor, a `1N750` zener (4.7 V) to ground, and a load resistor.
- Formula: `R = (Vin - Vz) / (I_load + I_zener_min)`. Aim for about 5 mA through the zener with a 1 kOhm load.
- Check: use `.dc V1 6 15 0.1` and plot the output. Where does regulation stop working?

### 7. Transistor switch
A `2N3904` NPN driving an LED (with its own resistor from exercise 3) from 5 V, controlled by a 0/5 V pulse on the base through a resistor.
- Formula: `Ib = Ic / 10` for a hard switch (forced beta of 10), then `Rb = (Vin - 0.7) / Ib`.
- Check: when on, `V(collector)` should be under about 0.2 V. That's saturation.

### 8. Common-emitter amplifier
`2N3904`, 12 V supply, voltage-divider bias on the base, an emitter resistor, collector resistor, and coupling caps.
- Formula: set the base about 1/10 of the supply; `Ve = Vb - 0.7`; `Ic ~ Ve / Re`; gain is about `-Rc / Re`.
- Check: feed a 10 mV, 1 kHz sine. The output should be inverted and bigger by about Rc/Re. Then push the input up until the output clips.

### 9. Op-amp amplifiers
Use `UniversalOpAmp2` (Component library, OpAmps folder) on +/-12 V.
- Inverting: gain `= -Rf / Rin`. Non-inverting: gain `= 1 + Rf / Rg`.
- Check: build a gain of -10 and a gain of +11. Measure both with a 100 mV sine. Then try to get a gain of 100 out of a 1 V input and see what the supply rails do.

### 10. 555 blinker
`NE555` (Component library, Misc) in astable mode driving an LED at about 1 Hz.
- Formula: `f = 1.44 / ((R1 + 2*R2) * C)`.
- Check: measure the period with `.meas`. Compare duty cycle to `(R1 + R2) / (R1 + 2*R2)`.

## Bench kit (when you're ready to build)
A solderless breadboard, jumper wires, a 5 V or 9 V supply (a USB breadboard supply works), a digital multimeter, and an assortment of resistors, capacitors, LEDs, 2N3904 transistors, 1N4007 diodes, a few op-amps and a 555. An inexpensive oscilloscope becomes worth it around exercise 4.

## LTspice cheat sheet
- `R` resistor, `C` capacitor, `L` inductor, `D` diode, `G` ground, `F2` component library, `F3` draw wire, `F4` net label.
- Values: `k` = 1000, `Meg` = 1,000,000, `m` = 0.001, `u` = micro, `n` = nano, `p` = pico. `1M` is one milli-ohm, so write `1Meg` for a megaohm.
- Click a wire after a run to plot its voltage; click a part to plot its current. Alt+click a part to plot its power.
- Right-click a directive and choose "Comment" or "SPICE directive" to switch analyses on and off. Only one analysis runs at a time.
- `.op` shows DC voltages and currents. `.tran` shows signals over time. `.ac` shows gain and phase against frequency. `.dc` sweeps a source.
