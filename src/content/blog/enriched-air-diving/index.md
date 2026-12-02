---
title: "Enriched Air Diving"
description: "Enriched air extends no-decompression limits by lowering nitrogen content, but reduces maximum operating depth due to oxygen partial pressure limits."
pubDate: 2025-01-30
---

# Enriched Air Diving

Enriched air (nitrox) is breathing gas with more than 21% oxygen, commonly EANx32 or EANx36. This extends no-decompression limits by reducing the proportion of nitrogen you breathe, while lowering your maximum safe depth due to oxygen toxicity limits.

At sea level, standard atmospheric pressure is $1013.25\text{ hPa}$ ($1\text{ atm}$). In recreational diving, every $10\text{ metres}$ of seawater adds roughly $1\text{ atm}$ of hydrostatic pressure.

Divers measure ambient pressure in atmospheres (`atm`). Total pressure underwater equals the pressure of the water column plus $1\text{ atm}$ of surface air. At $30\text{ metres}$ depth, total pressure is $4\text{ atm}$ ($3\text{ atm}$ from water plus $1\text{ atm}$ from the atmosphere above).

By Dalton's law, the total pressure of a gas mixture equals the sum of the partial pressures of its component gases. At the surface ($1\text{ atm}$), air is roughly 21% oxygen ($0.21\text{ atm}$) and 79% nitrogen ($0.79\text{ atm}$). At $20\text{ metres}$ ($3\text{ atm}$), partial pressures triple to $0.63\text{ atm}$ for oxygen and $2.37\text{ atm}$ for nitrogen.

| Mixture | Oxygen ($FO_2$) | Nitrogen |
| ------- | --------------- | -------- |
| Air     | 21%             | 79%      |
| EANx32  | 32%             | 68%      |
| EANx36  | 36%             | 64%      |

Breathing gases under pressure increases the risk of decompression sickness, oxygen toxicity, and nitrogen narcosis.

## Decompression Sickness

During a dive, nitrogen dissolves into body tissues until partial pressures approach equilibrium with the breathing gas. Because nitrogen is inert, dissolved nitrogen does not cause harm while at depth. During ascent, ambient pressure drops and excess nitrogen must off-gas safely. A rapid pressure drop can cause bubbles to form, leading to decompression sickness.

At $10\text{ metres}$ ($2\text{ atm}$), nitrogen partial pressure on air doubles from $0.79\text{ atm}$ to $1.58\text{ atm}$. Using an enriched air blend lowers the nitrogen fraction, reducing nitrogen uptake at a given depth and extending no-decompression limits on dive tables or computers.

Oxygen does not cause decompression sickness because the body metabolizes it rather than retaining it as an inert gas across recreational partial pressure ranges.

## Oxygen Toxicity

High oxygen partial pressures can cause pulmonary or central nervous system (CNS) toxicity.

### Pulmonary Toxicity

Prolonged exposure to elevated oxygen partial pressures can irritate airways and cause chest burning or coughing. Onset typically requires longer exposures than standard single recreational dives.

### Central Nervous System Toxicity

CNS oxygen toxicity can occur abruptly without warning, causing seizures, convulsions, and loss of consciousness underwater. Recreational guidelines commonly treat $1.4\text{ atm}$ as a conservative maximum partial pressure limit for working/bottom phases, with $1.6\text{ atm}$ cited as an upper ceiling in specific protocols.

On 21% air, a $1.4\text{ atm}$ oxygen partial pressure is not reached until roughly $6.67\text{ atm}$ ($\approx 56.7\text{ metres}$), well past recreational limits. On 100% oxygen, $1.4\text{ atm}$ is reached at just $4\text{ metres}$ depth, which is why enriched air blends retain nitrogen as a diluent.

Calculate Maximum Operating Depth (MOD) for your exact oxygen fraction ($FO_2$) and chosen $PO_2$ limit (such as $1.4\text{ atm}$):

$$
\text{MOD (m)} = \left(\frac{PO_{2,\text{max}}}{FO_2} - 1\right) \times 10
$$

For EANx32 ($FO_2 = 0.32$) at a $1.4\text{ atm}$ limit:

$$
\text{MOD} = \left(\frac{1.4}{0.32} - 1\right) \times 10 = 33.75\text{ m}
$$

## Nitrogen Narcosis

Nitrogen narcosis impairs judgment, motor control, and decision-making—similar to mild intoxication—and can cause divers to miss depth limits or decompression obligations. Symptoms clear quickly upon ascending to shallower water and are rarely noticeable shallower than $30\text{ metres}$.

Lower nitrogen partial pressure reduces narcosis risk at a given depth. At $10\text{ metres}$ ($2\text{ atm}$), nitrogen partial pressure is $1.36\text{ atm}$ on EANx32 versus $1.58\text{ atm}$ on air.

## Pre-dive Checks

Blending tolerances vary between fills, so always measure the exact oxygen percentage in your cylinder with a calibrated oxygen analyzer before diving. Enter the measured $FO_2$ into your dive computer and record the reading, MOD, and check details on the cylinder tag:

![EANx Tank Tag](./tank-tag.svg)