# Does Tamp Pressure Affect Espresso Shot Duration?

Final project for PSTAT 122 (Design and Analysis of Experiments) at UC Santa Barbara, Spring 2026, completed as a group of four.

**[Read the full report](https://gmundaden.github.io/espresso-tamp-pressure-experiment/)**

## Overview

When making espresso, a barista presses the coffee grounds into a puck with a tamper. Conventional wisdom says a firmer tamp slows the water and lengthens the shot. We tested whether tamp pressure (Light, Medium or Firm, applied by feel) changes shot duration on a Breville Bambino espresso machine, which regulates water pressure internally at 9 bars.

## Experimental design

- **Design:** Randomized Complete Block Design (RCBD)
- **Treatment factor:** tamp pressure, fixed, 3 levels (Light, Medium, Firm)
- **Blocking factor:** barista, random, 4 levels, so each person pulled all three treatments
- **Response:** shot duration in seconds, timed with a stopwatch
- **Sample size:** 12 shots (3 treatments x 4 baristas) in a single session
- **Controls:** same beans, a single grind batch, 18 g dose weighed for every shot, and the same person dosing and leveling each portafilter
- **Randomization:** treatment order within each barista was randomized with R's `sample()`

## Main findings

- Mean shot duration was similar across tamp levels: about 31.2 seconds (Light), 30.3 seconds (Medium) and 32.5 seconds (Firm).
- The ANOVA found **no significant effect of tamp pressure** (F = 0.279, p = 0.766).
- Differences between baristas accounted for far more variation than tamp pressure (block sum of squares 136.2 vs 10.0 for tamp), although the barista effect was also not statistically significant (p = 0.153).
- Residual diagnostics showed no serious violations of the ANOVA assumptions.
- A plausible explanation is the machine's built-in pressure regulation, which keeps extraction pressure steady regardless of how tightly the puck is packed. With only 12 shots and force applied by feel, the study has limited power, so the result applies to this machine and these conditions.

## Methods

- Randomized complete block design and randomization in R
- Exploratory plots (boxplot, block profile plot)
- Two-factor ANOVA with a block term and an F-test for the treatment effect
- Residual diagnostics (residuals vs fitted, Q-Q, scale-location, residuals vs factor levels)

## Files

| File | Description |
|---|---|
| `index.html` | Rendered report with code, tables and plots |
| `Espresso_Tamp_Pressure_Experiment.qmd` | Quarto source |

The 12 observations are entered directly in the code, so the Quarto file runs on its own with no separate data file.

## Tools

R, Quarto, ggplot2, dplyr
