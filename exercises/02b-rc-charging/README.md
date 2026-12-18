# Exercise 2b: Capacitor charging, step by step

Input 10 V, R = 2k, C = 1u. The capacitor starts empty (out = 0 V).

## Formulas for this exercise

```
Time constant    tau = R x C                       ohms x farads = seconds
Gap              gap = input - out (from the step before)
Fill             fill = 0.63 x gap
New out          out = out + fill                  repeat once for every tau
Units            1k = 1,000     1u = 0.000001     s x 1,000 = ms
```

## Work it out

On paper, find:
1. tau, in seconds and in ms
2. out at 1 tau, 2 tau and 3 tau, using the rule one step at a time

Then in LTspice, right-click the `My calc:` comment and type your answers there.

## Check it

Open `rc-charging.asc` and press Alt+R, then Ctrl+L. The `out_1tau`, `out_2tau` and `out_3tau` lines are LTspice's answers. They come out a little higher than the 0.63 rule gives, because the exact figure is 63.2%.

If a step is off, check the gap first: it's always the input minus the out from the step before.
