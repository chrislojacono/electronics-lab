# Exercise 1: Voltage divider

**Goal:** turn 5 V into about 3.3 V with two resistors. This is how a 5 V signal gets knocked down for a 3.3 V microcontroller pin, and it's the circuit you'll see inside almost everything else.

## Formulas for this exercise

```
Ohm's law        I = V / R        V = I x R
Series total     R = R1 + R2
Divider          V_out = V_in x R2 / (R1 + R2)     R2 = the one touching ground
Check            drop R1 + drop R2 = V_in
Power            P = I x I x R    (or V x I)
Parallel (2)     R = (R1 x R2) / (R1 + R2)         for the load step
Units            1k = 1,000 ohms     A x 1,000 = mA
```

## Reading the schematic

Open `divider.asc` in LTspice.

```
 in ──[R1 1k]──┬── out
 │             │
(V1 5V)      [R2 2k]
 │             │
 ⏚             ⏚
```

- **V1** is the circle with + and -. It's a 5 V battery: the `in` node sits 5 V above ground.
- **R1, R2** are the zig-zags. R1 runs left to right on the top wire, R2 runs down to ground.
- **The triangle-ish symbols at the bottom are ground** (node `0`). Every voltage is measured relative to ground. All ground symbols are the same node, even if no wire joins them.
- **`in` and `out` are net labels.** Any two wires with the same label are connected.
- A dot (or a wire corner) is a connection. Two wires crossing without a dot are not connected.

Follow the current: out of V1's + terminal, through R1, through R2, into ground, back to V1's - terminal. One loop, so R1 and R2 are **in series** and the same current flows through both.

## Calculate it by hand

**Ohm's law** is the whole toolkit here: `V = I × R` (volts = amps × ohms).

**Step 1. Total resistance.** Resistors in series add:

```
R_total = R1 + R2 = 1k + 2k = 3 kΩ
```

**Step 2. Current.** The battery sees 3 kΩ across 5 V:

```
I = V / R = 5 V / 3000 Ω = 0.001667 A = 1.667 mA
```

**Step 3. Voltage across R2** (that's `out`, since R2's bottom is ground):

```
V_out = I × R2 = 1.667 mA × 2000 Ω = 3.333 V
```

Steps 1 to 3 squash into the **divider formula**, which is worth memorizing:

```
V_out = V_in × R2 / (R1 + R2) = 5 × 2k / 3k = 3.333 V
```

**Step 4. Check with Kirchhoff's voltage law.** Around any loop, the voltage drops add up to the source:

```
V_R1 = 1.667 mA × 1k = 1.667 V
V_R1 + V_R2 = 1.667 + 3.333 = 5.000 V  ✓
```

**Step 5. Power** (so you pick resistors that won't cook). `P = I² × R`:

```
P_R1 = (0.001667)² × 1000 = 2.8 mW
P_R2 = (0.001667)² × 2000 = 5.6 mW
```

A common 1/4 W (250 mW) resistor is fine with lots of margin.

## Simulate it

1. Open `divider.asc` and press the Run button (the running man), or Simulate > Run.
2. The directive `.op` means "find the DC operating point". LTspice pops up a table of every node voltage and branch current.
3. Compare with your numbers. I ran it and got:

| Quantity | Hand calc | LTspice |
|----------|-----------|---------|
| V(out) | 3.333 V | 3.3333 V |
| Current | 1.667 mA | 1.6667 mA |

You'll see `I(R1)` as **-1.667 mA**. The minus sign only says which way R1 was drawn: LTspice measures current from a resistor's pin 1 to pin 2, and R1 was rotated so pin 1 sits on the `out` side. `I(V1)` is negative too, because LTspice counts current flowing into a source's + terminal as positive, and a battery that's powering something pushes current out of it. When a current's sign looks wrong, check which way the part is drawn before doubting the circuit.

## Break it on purpose

Predict each answer before you run it.

1. **Change R2 to 4.7k.** (Right-click R2, type the new value.) Formula says `5 × 4.7 / 5.7 = 4.12 V`.
2. **Add a load.** Put a 2k resistor from `out` to ground (press `R` to place it, `W` to wire it). This stands in for whatever you'd plug into the divider. Now R2 and the load are **in parallel**:

   ```
   R_parallel = (R2 × RL) / (R2 + RL) = (2k × 2k) / 4k = 1 kΩ
   V_out = 5 × 1k / (1k + 1k) = 2.5 V
   ```

   The output sagged from 3.33 V to 2.5 V. **This is the big lesson of the divider:** it only holds its voltage when the load draws much less current than the divider itself. That's why you use dividers for signals and reference voltages, and a regulator to power things.
3. **Delete R2 entirely.** With no current flowing, R1 drops no voltage, so `out` reads the full 5 V. A resistor that's burned open shows up exactly like this on a real board.

## On the bench

1. Measure both resistors with the multimeter (ohms mode) **before** putting them in the circuit. Real resistors have a tolerance: a 5% 1k part can be anywhere from 950 to 1050 Ω.
2. Build it on a breadboard and measure `out` to ground in DC volts mode.
3. Recalculate with your measured resistor values and see if that closes the gap. With 5% parts, `out` could land anywhere from about 3.22 V to 3.44 V and still be "correct".

## Your answers

Work it out on paper first. Then in LTspice, right-click the `My calc:` comment under the directives and type your answers there, so they stay with the circuit. Compare with the simulation, and if a number is off, find the step where it went wrong.
