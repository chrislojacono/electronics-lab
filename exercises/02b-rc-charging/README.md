# Exercise 2b: Capacitor charging, step by step

Input 10 V, R = 2k, C = 1u. The capacitor starts empty (out = 0 V).

## The rule

```
tau      = R x C
gap      = input - out
fill     = 0.63 x gap
new out  = out + fill        repeat once for every tau
```

## Fill this in first (on paper or right here)

**tau = R x C =** ________ x ________ = ________ seconds = ________ ms

| Time | Gap (input - out) | Fill (0.63 x gap) | out |
|---|---|---|---|
| 0 | - | - | 0 V |
| 1 tau = ____ ms | | | |
| 2 tau = ____ ms | | | |
| 3 tau = ____ ms | | | |

## Then check it in LTspice

Open `rc-charging.asc` and press Alt+R.

- **Quick check:** press Ctrl+L. The `out_1tau`, `out_2tau` and `out_3tau` lines are LTspice's answers for each row. Only look after you've filled in the table.
- **By eye:** click the `out` wire to plot it, click the `V(out)` label at the top of the plot to get a cursor, and drag it to each time.

| Time | My answer | LTspice | Match? |
|---|---|---|---|
| 1 tau | | | |
| 2 tau | | | |
| 3 tau | | | |

If a row is off, check the gap first: it's always input minus the *previous* out.
