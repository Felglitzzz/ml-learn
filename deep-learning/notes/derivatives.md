# Derivatives, secants and tangents (notes from a tutoring session)

Written for: a teenager learning the idea for the first time, with the micrograd notebook as context.

## The function

`f(x) = x**2 + 2*x + 1` (also written `(x + 1)**2`)

In the notebook: `f(xs)` with `xs = np.arange(-2, 2, 1)` gives `[1, 0, 1, 4]`, because NumPy applies the formula to every element.

## The problem

The derivative answers: **if I nudge the input a tiny bit, how much does the output move?**
Car analogy: position is the output, time is the input, and the derivative is the speedometer.

## The point f(3)

`f(3) = 9 + 6 + 1 = 16`, so the point is (3, 16).

## Secant

A line through two points on the curve: (x, f(x)) and (x + h, f(x + h)).

Slope = `(f(x+h) - f(x)) / h` = rise / run.

- Easy to compute from the function alone, no calculus.
- It is an *average* slope over the gap `h`.
- Car analogy: average speed over a trip (40 km/h over the last hour).
- With `h = 1`, from x = 3 to x = 4: `(25 - 16) / 1 = 9`.

## Tangent

A straight line that touches the curve at one point and goes in the same direction as the curve there.

- Slope = the exact derivative. For this function, `f'(x) = 2x + 2`, so at x = 3 the slope is **8**.
- Car analogy: the speedometer reading at one instant (60 km/h).

## What the slope means

Slope 8 at x = 3 means: for a tiny step to the right, the output rises about 8 times as much.

- A step of 1 along the tangent gives a rise of 8. The curve itself rises 9 (from 16 to 25), because it bends.
- A tiny step of 0.1 gives a real rise of 0.81, which is a rate of 8.1.

## Steepness

- Steeper = more vertical. A bigger absolute slope number means a steeper line.
- Slope 0 = flat. Negative slope = going downhill.
- Slope 9 (secant) is steeper than slope 8 (tangent).

## Secant approaches tangent

As `h` shrinks, the secant's slope approaches 8. With h = 2, 1, 0.25 the secant slopes are 10, 9, and 8.25.

Short time windows behave the same way: the average over a 1-minute trip is close to the speedometer reading.

## Graphs

Images are in `notes/images/`.

### Secant vs tangent
![Secant vs tangent](images/secant_derivative.png)

### Shrinking h
![Shrinking h](images/shrinking_h.png)

### Secant turns into tangent
![Tangent zoom](images/tangent_zoom.png)

### What slope 8 means
![Slope meaning](images/slope_meaning.png)

## Why it matters

The derivative tells us how the output changes when an input changes. Training a neural network (gradient descent) uses these slopes to decide which way to adjust each weight. Micrograd computes them automatically. The secant formula is a check on those results.

## Open thread

The notebook cell that contained `(f(x+h) - f(x)) / h` was not in the saved file when checked, so the version open in the editor may have unsaved edits.
