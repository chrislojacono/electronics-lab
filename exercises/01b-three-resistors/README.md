# Exercise 1b: Three resistors in series

Practice for exercise 1: the same method with one more step on the staircase.

```
12 V ── R1 (1k) ── a ── R2 (2k) ── b ── R3 (3k) ── ground
```

Open `three-resistors.asc` and press Alt+R. The `.op` results list `V(a)`, `V(b)` and the currents.

## Problems

1. Total resistance
2. Current
3. Voltage drop across each resistor (they should add up to 12 V)
4. Voltage at node `a` and node `b`, measured from ground: start at 12 V and subtract each drop as you walk down
5. Which resistor gets the warmest? `P = V × I`

## Problem 2: work backwards

You have a 9 V battery and R2 (the bottom resistor of a two-resistor divider) is 10k. You want `out` to read 3 V. What should R1 be? Build it and check.

## My results

| Quantity | Calculated | Simulated | Notes |
|---|---|---|---|
| Total resistance | 6k | | |
| Current | 2 mA | | |
| Drops R1 / R2 / R3 | 2 V / 4 V / 6 V | | |
| V(a) / V(b) | | | |
| Warmest resistor | R3 (3k) | | |
| Problem 2: R1 | | | |
