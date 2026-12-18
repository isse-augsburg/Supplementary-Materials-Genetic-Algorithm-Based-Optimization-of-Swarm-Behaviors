# Supplementary results for Ring-of-Fliers and Line-of-Fliers

Run IDs match the paper. Each training plot comes with a CSV, a PDF and a standalone TikZ source file.

## Experimental setup

The [execution environments](experimental-setup/execution-environments.csv) table lists the hardware, operating system and worker count for each system.

## Best weight vectors

The [weight tables](best-weight-vectors/) report the best individual in each run’s final generation. A different individual may have achieved the overall minimum. For ring runs, `flat_urge_weight` records the candidate value and `applied_flat_urge_weight` was fixed at 1.0.

## Lowest penalty development

The [curves](lowest-penalty-development/) show the lowest penalty observed through each generation. The [minimum tables](lowest-penalty-development/minimum-penalties/) give each run’s minimum and the first generation that reached it.

## Search-space coverage

[Coverage](search-space-coverage/) spans all generations. Each weight axis has 32 equal bins numbered 0–31 over [0, 1].

- **1D** records exact evaluation counts per bin.
- **2D** marks each weight pair’s cells as occupied (1) or empty (0).
- **3D** lists only occupied regions. [Overall coverage](search-space-coverage/overall-coverage/) is the percentage of 32,768 regions visited.

Each projected 3D point matched a unique grid cell, and all pairwise projections matched the 2D data. The original candidate logs were unavailable. The 2D and 3D plots use rounded, independently scaled colors, so only the 1D files give exact counts per bin.

Use LuaLaTeX for 3D plots R3, R7, R8 and L1, and pdfLaTeX for the others.

## Variation in the number of agents and formation size

[Ring flights S1–S6](formation-variation/ring-of-fliers.csv) used R3 weights. [Line flights M1–M6](formation-variation/line-of-fliers.csv) used L2 weights. Each configuration was flown twice. Agent count and formation size varied together.

`rows_per_agent` counts aligned 10 Hz samples per agent. The original coordinate logs are unavailable.

`adjusted_penalty = original_penalty / (agents × rows_per_agent)²`

## Numerical precision

Import candidate weights as text to preserve all 20 decimal places. Penalty curves retain up to 10 significant digits. The minimum and flight tables preserve the source values. To reproduce the paper’s flight means, round each adjusted penalty to four decimal places before averaging.
