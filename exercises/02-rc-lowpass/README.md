# Exercise 2: RC low-pass filter

**Goal:** see how a capacitor behaves over time and across frequency. One resistor and one capacitor make a filter that passes slow signals and blocks fast ones. It shows up in button debouncing, smoothing PWM into an analog voltage, and cleaning noise off a sensor line.

## Formulas for this exercise

```
Time constant    tau = R x C                       ohms x farads = seconds
Charging         1 tau = 63%, 2 tau = 86%, 3 tau = 95%, 5 tau = 99% (full)
Gap rule         each tau closes 63% of the gap between out and the input
Cutoff           fc = 1 / (2 x pi x R x C)         pi = 3.1416
At fc            out = 70.7% of in = -3 dB, phase -45 degrees
Above fc         10x the frequency = -20 dB (one tenth the voltage)
Decibels         dB = 20 x log10(V_out / V_in)
Units            1k = 1,000     1u = 0.000001     1n = 0.000000001
                 s x 1,000 = ms     s x 1,000,000 = us
```

## Reading the schematic

Open `rc-lowpass.asc`.

```
 in ──[R1 1k]──┬── out
 │             │
(V1)          ═╪═ C1 100nF
 │             │
 ⏚             ⏚
```

Same shape as exercise 1, with the bottom resistor swapped for a **capacitor** (the two parallel plates). A capacitor stores charge. It can't change its voltage instantly: it has to be filled or drained through the resistor, and that takes time.

V1 is a **pulse source** this time: `PULSE(0 5 0 1n 1n 1m 2m)`. Reading the fields in order:

| Field | Value | Meaning |
|-------|-------|---------|
| V1 | 0 | low voltage |
| V2 | 5 | high voltage |
| Tdelay | 0 | start right away |
| Trise | 1n | rise time (1 ns, basically instant) |
| Tfall | 1n | fall time |
| Ton | 1m | stay high for 1 ms |
| Tperiod | 2m | repeat every 2 ms |

So it's a 5 V square wave at 500 Hz. The `AC 1` on the end is only used by the frequency sweep in part B.

## Part A: Time constant (how fast does it charge?)

### Calculate it

The **time constant**, τ (tau), is how fast an RC circuit responds:

```
τ = R × C = 1000 Ω × 100 nF = 1000 × 0.0000001 = 0.0001 s = 100 µs
```

When the input jumps from 0 to 5 V, the capacitor charges along this curve:

```
V_out(t) = 5 V × (1 - e^(-t/τ))
```

You don't need to evaluate that by hand. Remember the milestones:

| Time | % of final value | V_out |
|------|------------------|-------|
| 1τ = 100 µs | 63% | 3.16 V |
| 2τ = 200 µs | 86% | 4.32 V |
| 3τ = 300 µs | 95% | 4.75 V |
| 5τ = 500 µs | 99% | 4.97 V, call it "full" |

The pulse stays high for 1 ms, which is 10τ, so the capacitor fully charges and then fully discharges each cycle.

### Simulate it

1. Run it. The active directive is `.tran 4m`, a transient analysis: simulate 4 ms of time.
2. Click the `in` wire and the `out` wire to plot both. You'll see a square wave and a rounded "shark fin" following it.
3. The directive `.meas TRAN tau WHEN V(out)=3.16 RISE=1` makes LTspice find the moment `out` first crosses 3.16 V. To see it: View > SPICE Error Log (Ctrl+L).

I got **tau = 99.97 µs**, against 100 µs by hand.

To check it by eye, zoom into the first rising edge and put a cursor on the `out` trace (click its name at the top of the plot): at 100 µs it should read about 3.16 V.

## Part B: Cutoff frequency (which frequencies get through?)

### Calculate it

A capacitor's opposition to AC, its **reactance**, drops as frequency rises:

```
Xc = 1 / (2π × f × C)
```

At low frequency Xc is huge, the capacitor acts like an open circuit, and `out` follows `in`. At high frequency Xc is tiny, the capacitor shorts `out` to ground, and the signal disappears. The **cutoff frequency** fc is the point where Xc equals R:

```
fc = 1 / (2π × R × C) = 1 / (2π × 1000 × 100e-9) = 1 / 0.000628 = 1592 Hz
```

At fc the output is 1/√2 = 70.7% of the input. In decibels:

```
dB = 20 × log10(V_out / V_in) = 20 × log10(0.707) = -3 dB
```

That's why fc is also called the **-3 dB point**. The phase there is -45°, meaning the output lags the input by an eighth of a cycle. Above fc, the output falls **20 dB per decade**: ten times the frequency gives one tenth the voltage. So at 15.9 kHz expect -20 dB (10%).

### Simulate it

1. Right-click the `.tran 4m` text and change it to a comment. Right-click `;.ac dec 100 10 100k` and change it to a SPICE directive. (Only one analysis can be active.)
2. Run it. `.ac dec 100 10 100k` sweeps from 10 Hz to 100 kHz, 100 points per decade.
3. Plot `out`. The solid line is magnitude in dB, the dashed line is phase.
4. Check the log (Ctrl+L) for the `fc` measurement.

My run:

| Quantity | Hand calc | LTspice |
|----------|-----------|---------|
| fc (-3 dB) | 1592 Hz | 1588 Hz |
| Phase at fc | -45° | -44.9° |
| Gain at 15.9 kHz | -20 dB | -20.0 dB |

The 4 Hz gap isn't an error. The exact corner is at -3.01 dB, and `.meas` looks for exactly -3.00 dB, which happens a hair earlier.

Switch the directives back to `.tran` when you're done.

## Break it on purpose

Predict first, then run.

1. **C1 = 1 µF** (type `1u`). τ becomes 1 ms, the same as the pulse's on-time. The capacitor only reaches 63% before the input drops, so you get a triangle-ish wave that never touches 5 V. fc drops to 159 Hz.
2. **R1 = 10k with C1 back at 100n.** Same τ as #1 (10k × 100n = 1 ms). The waveform should match #1 exactly. Only the product R × C matters for timing.
3. **Change the pulse period to 20 µs** (`PULSE(0 5 0 1n 1n 10u 20u)`, `.tran 1m`). That's 50 kHz, far above fc. The output settles at about 2.5 V with a small ripple: the filter is averaging the square wave. This is how PWM gets turned into an analog voltage.

## On the bench

Without an oscilloscope, slow it down so you can watch with a multimeter: use **R = 10 kΩ and C = 100 µF**, so τ = 1 s. Connect 5 V through the resistor and time how long the capacitor takes to reach 3.16 V. It should take about 1 second, and about 5 seconds to look "full".

Electrolytic capacitors (the can-shaped ones above about 1 µF) are polarized: the stripe marks the **negative** leg, which goes to ground. Backwards, they can fail, sometimes with a pop.

With an oscilloscope and function generator, build the original 1k / 100n circuit, feed a 1 kHz sine, and sweep the frequency up until the output amplitude reaches 70% of the input. That's your measured fc.

## Your answers

Work it out on paper first. Then in LTspice, right-click the `My calc:` comment under the directives and type your answers there, so they stay with the circuit. Compare with the simulation, and if a number is off, find the step where it went wrong.
