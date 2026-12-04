# Optimality-based vegetation against the TRENDY v14 models: ILAMB

LPJ-EOSIM with the optimality changes and land use scores **0.666** on the ILAMB variables every model reports, rank **16 of 31**. The TRENDY v14 median is 0.675, the best TRENDY model (CARDAMOM) scores 0.733, and our own TRENDY v14 submission scores 0.666 (rank 15).

With respiration acclimation added (as in the TRENDY v14 submission), the optimality run scores **0.663** (rank 19) and the run without optimality changes scores 0.678 (rank 11).

[**Open the full ILAMB site →**](ilamb-optimality-trendy/index.html) · [**Dashboard with absolute scores →**](ilamb-optimality-trendy/dashboard.html)

## What was done

All 23 models that submitted TRENDY v14 (Global Carbon Budget 2025) S3 output were scored in one ILAMB comparison together with our optimality runs from the [S3 page](optimality_ilamb_s3.md). S3 means all drivers on: climate, CO2 and land use. Each TRENDY model was scored on the same years as our runs (for example GPP 1980–2014, LAI 1982–2020), using the same ILAMB settings as the S3 page.

The headline mean averages the 5 variables every model has: Biomass, Gross Primary Productivity, Global Net Ecosystem Carbon Balance, Evapotranspiration, Runoff. The "all" column averages every variable the model has, so it is not comparable between models with different counts. Surface air temperature, a forcing check, is left out of both.

## Scores

Sorted by the shared-variable mean. Bold = this work.

| Rank | Model | Group | Shared mean | All (n) | Biomass | GPP | LAI | Carbon balance | Soil C (ext.) | Resp. | Soil C | ET | Burned area | Runoff |
|---:|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | CARDAMOM | TRENDY v14 | 0.733 | 0.695 (8) | 0.74 | 0.67 | 0.61 | 0.94 | — | 0.63 | — | 0.68 | 0.66 | 0.63 |
| 2 | CABLE-POP | TRENDY v14 | 0.700 | 0.676 (8) | 0.70 | 0.66 | 0.56 | 0.73 | — | 0.64 | 0.71 | 0.68 | — | 0.73 |
| 3 | ORCHIDEE | TRENDY v14 | 0.698 | 0.655 (8) | 0.69 | 0.63 | 0.57 | 0.75 | — | 0.61 | 0.57 | 0.70 | — | 0.72 |
| 4 | JULES-ES | TRENDY v14 | 0.692 | 0.632 (9) | 0.65 | 0.61 | 0.53 | 0.76 | — | 0.56 | 0.59 | 0.70 | 0.54 | 0.74 |
| 5 | LPX-Bern | LPJ family, TRENDY v14 | 0.692 | 0.628 (8) | 0.71 | 0.62 | 0.33 | 0.75 | — | 0.58 | 0.66 | 0.67 | — | 0.70 |
| 6 | LPJmL | LPJ family, TRENDY v14 | 0.691 | 0.573 (9) | 0.71 | 0.58 | 0.31 | 0.80 | — | 0.57 | 0.33 | 0.66 | 0.50 | 0.71 |
| 7 | LPJ-GUESS | LPJ family, TRENDY v14 | 0.690 | 0.655 (8) | 0.69 | 0.63 | 0.55 | 0.75 | — | — | 0.73 | 0.68 | 0.50 | 0.70 |
| 8 | VISIT | TRENDY v14 | 0.687 | 0.617 (9) | 0.58 | 0.63 | 0.33 | 0.86 | — | 0.61 | 0.63 | 0.66 | 0.55 | 0.71 |
| 9 | **LPJ-EOSIM, no optimality changes, with land use** | this work | 0.682 | 0.635 (10) | 0.60 | 0.64 | 0.44 | 0.78 | 0.72 | 0.58 | 0.68 | 0.70 | 0.52 | 0.69 |
| 10 | CLM | TRENDY v14 | 0.680 | 0.614 (9) | 0.49 | 0.62 | 0.52 | 0.88 | — | 0.59 | 0.42 | 0.69 | 0.60 | 0.72 |
| 11 | **LPJ-EOSIM + respiration acclimation, no optimality changes, with land use** | this work | 0.678 | 0.632 (10) | 0.57 | 0.64 | 0.42 | 0.79 | 0.73 | 0.59 | 0.67 | 0.70 | 0.52 | 0.69 |
| 12 | SDGVM | TRENDY v14 | 0.677 | 0.618 (9) | 0.67 | 0.66 | 0.42 | 0.75 | — | 0.53 | 0.68 | 0.63 | 0.56 | 0.68 |
| 13 | ELM-FATES | TRENDY v14 | 0.675 | 0.588 (9) | 0.63 | 0.61 | 0.52 | 0.74 | — | 0.55 | 0.32 | 0.68 | 0.53 | 0.71 |
| 14 | iMAPLE | TRENDY v14 | 0.675 | 0.645 (8) | 0.69 | 0.62 | 0.60 | 0.68 | — | 0.58 | 0.60 | 0.67 | — | 0.72 |
| 15 | LPJ-EOSIM (our TRENDY v14 submission) | LPJ family, TRENDY v14 | 0.666 | 0.606 (9) | 0.66 | 0.62 | 0.39 | 0.73 | — | 0.58 | 0.62 | 0.64 | 0.53 | 0.69 |
| 16 | **LPJ-EOSIM + optimality, with land use** | this work | 0.666 | 0.642 (10) | 0.63 | 0.66 | 0.54 | 0.65 | 0.75 | 0.61 | 0.68 | 0.70 | 0.51 | 0.69 |
| 17 | ELM | TRENDY v14 | 0.665 | 0.594 (9) | 0.57 | 0.63 | 0.52 | 0.71 | — | 0.62 | 0.37 | 0.69 | 0.52 | 0.72 |
| 18 | **LPJ-EOSIM + optimality, one quantum yield, with land use** | this work | 0.663 | 0.634 (10) | 0.68 | 0.66 | 0.51 | 0.58 | 0.75 | 0.59 | 0.67 | 0.70 | 0.50 | 0.70 |
| 19 | **LPJ-EOSIM + optimality + respiration acclimation, with land use** | this work | 0.663 | 0.640 (10) | 0.66 | 0.66 | 0.53 | 0.60 | 0.76 | 0.62 | 0.68 | 0.70 | 0.51 | 0.69 |
| 20 | ED | TRENDY v14 | 0.663 | 0.585 (9) | 0.67 | 0.57 | 0.49 | 0.74 | — | 0.51 | 0.40 | 0.66 | 0.56 | 0.68 |
| 21 | ISAM | TRENDY v14 | 0.660 | 0.659 (7) | 0.52 | 0.66 | — | 0.75 | — | 0.61 | 0.71 | 0.67 | — | 0.69 |
| 22 | CLASSIC | TRENDY v14 | 0.660 | 0.612 (9) | 0.65 | 0.65 | 0.56 | 0.59 | — | 0.61 | 0.44 | 0.69 | 0.60 | 0.71 |
| 23 | CLM-FATES | TRENDY v14 | 0.652 | 0.582 (9) | 0.61 | 0.59 | 0.58 | 0.70 | — | 0.53 | 0.27 | 0.69 | 0.60 | 0.68 |
| 24 | IBIS | TRENDY v14 | 0.649 | 0.626 (8) | 0.66 | 0.63 | 0.57 | 0.67 | — | 0.58 | 0.61 | 0.63 | — | 0.66 |
| 25 | DLEM | TRENDY v14 | 0.646 | 0.618 (8) | 0.67 | 0.59 | 0.51 | 0.58 | — | 0.57 | 0.63 | 0.69 | — | 0.70 |
| 26 | TEM | TRENDY v14 | 0.644 | 0.595 (8) | 0.63 | 0.63 | 0.55 | 0.53 | — | 0.56 | 0.43 | 0.69 | — | 0.75 |
| 27 | **LPJ-EOSIM + optimality, fixed land use** | this work | 0.629 | 0.622 (10) | 0.67 | 0.66 | 0.52 | 0.42 | 0.75 | 0.61 | 0.68 | 0.70 | 0.50 | 0.69 |
| 28 | JSBACH | TRENDY v14 | 0.624 | 0.593 (9) | 0.68 | 0.59 | 0.57 | 0.60 | — | 0.59 | 0.51 | 0.64 | 0.56 | 0.62 |
| 29 | VISIT-UT | TRENDY v14 | 0.616 | 0.584 (9) | 0.58 | 0.60 | 0.46 | 0.57 | — | 0.60 | 0.58 | 0.64 | 0.53 | 0.69 |
| 30 | **LPJ-EOSIM + optimality, one quantum yield, fixed land use** | this work | 0.615 | 0.607 (10) | 0.69 | 0.65 | 0.48 | 0.33 | 0.76 | 0.59 | 0.67 | 0.70 | 0.50 | 0.70 |
| 31 | **LPJ-EOSIM, no optimality changes, fixed land use** | this work | 0.590 | 0.596 (10) | 0.54 | 0.64 | 0.51 | 0.38 | 0.72 | 0.58 | 0.69 | 0.70 | 0.52 | 0.69 |

## Caveats

- **The optimality + respiration acclimation run is missing 312 of about 62,000 cells** (one of its 200 tasks). That task ran about 40 times slower than the rest and was stopped, so those cells are empty in its maps and totals.
- **Burned area units differ between models.** Global burned area as submitted runs from about 30 Mha/yr (LPJ-GUESS, LPJmL) to 1,600 Mha/yr (SDGVM), against about 480 for GFED4.1s. Nothing was rescaled, so a low burned-area score can be a unit problem rather than a fire model problem. LPJ-GUESS only gave yearly values, which were spread evenly over the months.
- **CLM runoff** is about five times the other models, as submitted.
- **Missing variables** show as —: eight models have no burned area, ISAM has no LAI, LPJ-GUESS has no soil respiration (so no ecosystem respiration), and CARDAMOM starts in 2003 so it misses the year-2000 soil carbon map.
- TRENDY files were taken as submitted; only names, time axes and units labels were made readable for ILAMB.

## Next

- Check the burned-area units with each modelling group's TRENDY notes and rescale where the label is wrong.
