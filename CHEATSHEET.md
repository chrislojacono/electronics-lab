# Cheat sheet

## The big four

| Letter | Name | Unit | Think of it as |
|---|---|---|---|
| **V** | Voltage | volt (V) | Height or pressure. Always measured between two points. |
| **I** | Current | amp (A) | Flow. How much charge passes a point per second. |
| **R** | Resistance | ohm (Ω) | How hard a part fights the flow. |
| **P** | Power | watt (W) | How fast energy turns into heat (or light, or motion). |

## Prefixes

| Prefix | Means | Example |
|---|---|---|
| `Meg` (M) | × 1,000,000 | 1 MΩ = 1,000,000 Ω |
| `k` | × 1,000 | 4.7 kΩ = 4,700 Ω |
| `m` | ÷ 1,000 | 20 mA = 0.020 A |
| `u` (µ) | ÷ 1,000,000 | 10 µF = 0.00001 F |
| `n` | ÷ 1,000,000,000 | 100 nF = 0.1 µF |
| `p` | ÷ 1,000,000,000,000 | 22 pF |

In LTspice, `M` and `m` both mean **milli**. Write `Meg` for mega.

## Ohm's law and power

```
V = I × R        I = V / R        R = V / I
P = V × I        P = I² × R       P = V² / R
```

To remember Ohm's law, cover the one you want in this triangle:

```
    V
  -----
  I | R
```

Cover V and you see I beside R, so V = I × R. Cover I and you see V over R, so I = V / R.

**Pick a resistor's power rating** at least double the power you calculate. Common sizes: 1/8 W, 1/4 W, 1/2 W.

## Series and parallel

| | Series (one after another) | Parallel (side by side) |
|---|---|---|
| Current | Same through every part | Splits between the branches |
| Voltage | Splits between the parts | Same across every branch |
| Resistors | `R = R1 + R2 + ...` | `1/R = 1/R1 + 1/R2 + ...` |
| Two resistors | `R1 + R2` | `(R1 × R2) / (R1 + R2)` |
| Capacitors | `1/C = 1/C1 + 1/C2` | `C = C1 + C2` |

Quick checks: series is always **bigger** than the biggest resistor, and parallel is always **smaller** than the smallest. Two equal resistors in parallel give half of one.

## Kirchhoff's laws

- **Voltage law (loops):** around any closed loop, the drops add up to the sources. The battery's 5 V gets used up exactly by the parts.
- **Current law (junctions):** current into a junction = current out. Nothing piles up.

## Voltage divider

Two resistors in series from V_in to ground, output taken from the middle:

```
V_out = V_in × R2 / (R1 + R2)        R2 is the one touching ground
```

The step-by-step way, which works for any series chain:
1. Add up the resistors: R_total.
2. Current: I = V_in / R_total.
3. Each resistor drops I × R. Start at the top voltage and subtract each drop as you walk down to ground.

The bigger resistor takes the bigger share. A divider only holds its voltage if the load draws much less current than the divider does.

## Capacitors and RC circuits

```
τ (time constant) = R × C            seconds = ohms × farads
fc (cutoff)       = 1 / (2π × R × C)
Xc (reactance)    = 1 / (2π × f × C)  how much a capacitor resists AC at frequency f
dB                = 20 × log10(V_out / V_in)
```

| After | Charged to |
|---|---|
| 1τ | 63% |
| 2τ | 86% |
| 3τ | 95% |
| 5τ | 99% ("full") |

- A capacitor blocks DC and passes AC. It can't change its voltage instantly.
- −3 dB = 70.7% of the voltage. −20 dB = 10%. −40 dB = 1%.
- Above fc, an RC filter loses 20 dB for every 10× in frequency.

## Diodes, LEDs and transistors

| Part | Rough voltage drop when on |
|---|---|
| Silicon diode (1N4148, 1N4007) | 0.7 V |
| Schottky diode | 0.3 V |
| Red / yellow / green LED | about 2 V |
| Blue / white LED | about 3 V |
| Transistor base to emitter (Vbe) | 0.7 V |

```
LED resistor:  R = (V_supply − V_LED) / I_LED      typical I_LED = 5 to 20 mA
```

Current only flows one way through a diode: into the anode (+), out of the cathode (−). The **stripe** on a diode marks the cathode. On an LED the **long leg** is the anode (+).

## Reading a schematic

| You see | It means |
|---|---|
| Zig-zag or small rectangle | Resistor (R) |
| Two parallel lines | Capacitor (C). One curved or a + sign means polarized. |
| Coil or bumps | Inductor (L) |
| Triangle with a bar | Diode (D). The current arrow points toward the bar. |
| Circle with + and − | Voltage source (V) |
| Downward triangle or stacked lines | Ground (0 V), the reference for every voltage |
| Circle with three legs | Transistor (Q) |
| Big triangle with + and − inputs | Op-amp (U) |
| Dot where wires meet | Connected |
| Wires crossing, no dot | **Not** connected |
| Same label on two wires | Connected, even with no wire drawn between them |

Part names: R = resistor, C = capacitor, L = inductor, D = diode, Q = transistor, U = chip, V = voltage source, SW = switch, J = connector. The number only tells parts apart.

## Resistor color code

| Color | Digit | Color | Digit |
|---|---|---|---|
| Black | 0 | Green | 5 |
| Brown | 1 | Blue | 6 |
| Red | 2 | Violet | 7 |
| Orange | 3 | Gray | 8 |
| Yellow | 4 | White | 9 |

Four-band resistor: digit, digit, number of zeros, tolerance. Brown-black-red-gold = 1, 0, two zeros = 1,000 Ω (1k), 5%. Gold band = 5%, silver = 10%. When in doubt, measure it.

**Ceramic capacitor codes:** two digits then the number of zeros, in pF. `104` = 10 followed by 4 zeros = 100,000 pF = 100 nF.

## LTspice basics

**Placing and editing**

| Do this | How |
|---|---|
| Place a resistor / capacitor / inductor / diode | `R` / `C` / `L` / `D` |
| Place any other part (sources, transistors, op-amps) | `P` (component library) |
| Place ground | `G` |
| Draw a wire | `W`, click to start, click to end |
| Name a wire (net label) | `N` |
| Add a directive (.op, .tran...) | `.` (period key) |
| Add a text comment (like `My calc:`) | `T`; right-click it later to edit |
| Rotate / mirror while placing | `Ctrl+R` / `Ctrl+E` |
| Move / delete | `M` / `Delete`, then click the part |
| Stop the current tool | `Esc` or right-click |
| Undo | `Ctrl+Z` |
| Zoom to fit | `Space` |
| **Change a part's value** | Right-click the part (or its value text), type the new value, OK |

**Values:** `1k`, `4.7k`, `2.2u`, `100n`, `1Meg`. No units needed (`1k`, not `1kΩ`).

**Running and reading results**

| Do this | How |
|---|---|
| Run the simulation | Running-man button, or `Alt+R` |
| Plot a node's voltage | Click the wire (after a run) |
| Plot a part's current | Click the part's body |
| Plot a part's power | `Alt+click` the part's body |
| Voltage between two nodes | Click one wire, drag to the other |
| See .meas results and errors | `Ctrl+L` (SPICE Output Log) |

**Analysis directives** (only one active at a time; right-click to switch between "Comment" and "SPICE directive"):

| Directive | Answers |
|---|---|
| `.op` | What are the DC voltages and currents right now? |
| `.tran 10m` | What happens over time (here, 10 ms)? |
| `.ac dec 100 10 100k` | How does gain and phase change with frequency (10 Hz to 100 kHz)? |
| `.dc V1 0 12 0.1` | What happens as I sweep V1 from 0 to 12 V? |

## Multimeter basics

- **Voltage:** probes **across** the part (one on each side), circuit powered. Black probe on ground to read a node's voltage.
- **Current:** the meter goes **in series**, so break the circuit and let the current flow through the meter. Move the red lead to the A or mA jack, and move it back afterward. Measuring voltage with the lead in the A jack is a short circuit.
- **Resistance:** power **off**, and ideally with the part out of the circuit. Other parts in parallel throw the reading off.
- **Continuity (beep):** power off. Checks for broken wires and bad solder joints.

## Safety

- Stay with batteries and low-voltage supplies (under about 24 V). Wall power is off-limits until you really know what you're doing.
- Large capacitors can stay charged after power is removed.
- Electrolytic capacitors are polarized (stripe = negative). Backwards, they can fail, sometimes with a pop.
- If something gets hot or smells, cut the power and then find out why.
