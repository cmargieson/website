---
title: "Global Navigation Satellite Systems"
pubDate: 2026-12-02
---

# Global Navigation Satellite Systems

Navigation satellite systems use orbiting satellites to calculate your location. A **Global Navigation Satellite System (GNSS)** provides coverage anywhere on Earth.

Four major GNSS constellations operate globally:

- **GPS** (United States)
- **GLONASS** (Russia)
- **BeiDou (BDS)** (China)
- **Galileo** (European Union)

Each constellation maintains roughly 24 or more operational satellites and works on the same principle. Satellites broadcast their position and the exact transmission time. Your receiver measures how long each signal takes to arrive, converts that travel time into distance, and combines distances from multiple satellites to find your position.

| Satellites | Position Result |
| :---: | :--- |
| **1** | Any point on a sphere centered on the satellite. |
| **2** | Any point on the circle where two spheres intersect. |
| **3** | One of two points where three spheres intersect. One point represents an impossible location or speed. |
| **4** | Your 3D position (including altitude) and a synchronized receiver clock time. Comparing multiple signals corrects receiver clock drift. |

## GNSS Errors

Single-frequency GNSS positions typically fall within about 15 metres of the true location. Errors come from several sources:

- **Signal arrival calculation.** Receivers measure signal travel time to about 10 nanoseconds. At the speed of light, 10 nanoseconds equals roughly 3 metres of error.
- **Atmospheric delays.** Signals slow down or bend as they pass through the atmosphere. Error is lowest directly overhead and rises near the horizon, where the signal travels through more atmosphere. This includes dispersion in the ionosphere and delays from humidity and pressure in the troposphere.
- **Multipath effects.** Signals bounce off nearby surfaces such as buildings and mountains before reaching the receiver. Moving vehicles often show obvious position jumps when reflections dominate.
- **Ephemeris and clock errors.** Orbit predictions (ephemeris data) and satellite clocks can drift slightly from true values.
- **Dilution of precision (DOP).** Satellite geometry shapes accuracy. Satellites clustered close together create high DOP (lower accuracy); satellites spread wide across the sky create low DOP (higher accuracy).

| Error Source | Typical Effect (m) |
| :--- | :---: |
| Signal arrival calculation | 3 |
| Ionospheric dispersion | 5 |
| Tropospheric effects | 0.5 |
| Multipath effects | 1 |
| Ephemeris errors | 2.5 |
| Clock errors | 2 |

## Receiver Autonomous Integrity Monitoring (RAIM)

A receiver needs at least **five satellites** to run RAIM fault detection. RAIM checks consistency by comparing position solutions across different satellite subsets and alerts the user if the results conflict.