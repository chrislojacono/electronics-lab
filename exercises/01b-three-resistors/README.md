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

## Your answers

Work it out on paper first. Then in LTspice, right-click the `My calc:` comment under the directives and type your answers there, so they stay with the circuit. Compare with the simulation, and if a number is off, find the step where it went wrong.
