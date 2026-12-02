---
title: "Point of Equal Time"
description: "Calculate the Point of Equal Time (PET) between two landing sites in flight planning."
pubDate: 2026-12-02
---

# Point of Equal Time

The **Point of Equal Time (PET)**—also called the **Critical Point (CP)**—is the spot along your route where reaching either of two landing sites takes the exact same flight time. Use it to pick the faster diversion site during an emergency. Those two sites can be your departure and destination airports, or any two suitable runways.

## Formula

$$
\text{PET} = \frac{d \times v_a}{v_a + v_b}
$$

- $d$: Total distance between Site A and Site B
- $v_a$: Ground speed toward Site A
- $v_b$: Ground speed toward Site B

## Deriving the Formula

Start with the total distance $d$ between the two landing sites:

![Total distance between landing sites A and B](./pet-1.svg)

Place the PET at distance $x$ from Site A (and $d - x$ from Site B):

![Point of Equal Time between landing sites A and B](./pet-2.svg)

Since $\text{time} = \frac{\text{distance}}{\text{speed}}$, set flight time to Site A equal to flight time to Site B:

$$
\frac{x}{v_a} = \frac{d - x}{v_b}
$$

Solve for $x$:

$$
\begin{aligned}
\frac{x}{v_a} &= \frac{d - x}{v_b} \\
x v_b &= v_a(d - x) \\
x v_b &= d v_a - x v_a \\
x v_b + x v_a &= d v_a \\
x(v_a + v_b) &= d v_a \\
x &= \frac{d v_a}{v_a + v_b}
\end{aligned}
$$