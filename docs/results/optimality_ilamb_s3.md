# Optimality-based vegetation in LPJ-EOSIM, with land use: ILAMB

Turning on transient land use raises the ILAMB mean of every run (no optimality changes 0.596 → **0.636**, + optimality 0.622 → **0.643**, + one quantum yield 0.607 → **0.635**). Almost all of the rise comes from one variable, net ecosystem carbon balance. On the other nine variables the optimality changes help by the same amount with land use as without it (+0.022 against +0.024).

[**Open the full ILAMB site →**](ilamb-optimality-s3/index.html) (all six runs: fixed land use as `S2N_*`, transient as `S3N_*`)
· [**Dashboard with absolute scores →**](ilamb-optimality-s3/dashboard.html)

## What was done

The three runs with nitrogen from the [fixed-land-use page](optimality_ilamb.md) were run again with land use changing through time. The three optimality changes are the cover ceiling, stomata that respond to dry air, and seasonal grass leaf area. Each run below has two versions:

- **Fixed land use** (TRENDY S2 style): land use frozen at 1700.
- **Transient land use** (TRENDY S3 style): LUH land use from 1700 to 2026, plus nitrogen fertilizer on cropland.

All versions are global, with nitrogen and the climate-effect fixes, using CRU TS 4.10 climate. Scoring covers 2001–2016.

## Runs

| Run | Optimality changes | Light-use factor | ILAMB mean, fixed land use | ILAMB mean, transient land use |
|---|---|---|---:|---:|
| No optimality changes (`base`) | — | LPJ's (0.5 trees / 1.0 grass) | 0.596 | 0.636 |
| **+ optimality** (`combo`) | all three | LPJ's | **0.622** | **0.643** |
| + optimality, one quantum yield (`combo_phi0082`) | all three | 0.082 for all plants | 0.607 | 0.635 |

The mean is the unweighted average of the ten variable scores below (surface air temperature, a forcing check, left out). All six were scored in one ILAMB comparison.

## Scores by variable

Each pair of columns is fixed land use, then transient land use.

| Variable | No optimality, fixed | No optimality, transient | + optimality, fixed | + optimality, transient | one quantum yield, fixed | one quantum yield, transient |
|---|---:|---:|---:|---:|---:|---:|
| Biomass | 0.536 | 0.596 | 0.669 | 0.633 | **0.694** | 0.681 |
| Gross primary productivity | 0.642 | 0.644 | **0.663** | 0.661 | 0.651 | 0.655 |
| Leaf area index | 0.506 | 0.444 | 0.523 | **0.545** | 0.484 | 0.508 |
| Net ecosystem carbon balance | 0.385 | **0.779** | 0.424 | 0.646 | 0.330 | 0.583 |
| Ecosystem respiration | 0.584 | 0.581 | **0.613** | 0.611 | 0.588 | 0.590 |
| Soil carbon | **0.687** | 0.686 | 0.682 | 0.681 | 0.671 | 0.670 |
| Soil carbon, extended (Koven) | 0.719 | 0.719 | 0.752 | 0.754 | **0.755** | 0.754 |
| Evapotranspiration | 0.696 | 0.697 | 0.698 | 0.698 | **0.705** | 0.703 |
| Runoff | 0.693 | 0.693 | 0.691 | 0.692 | **0.696** | **0.696** |
| Burned area | 0.516 | **0.517** | 0.502 | 0.506 | 0.501 | 0.505 |
| **Mean** | 0.596 | 0.636 | 0.622 | **0.643** | 0.607 | 0.635 |
| Mean without carbon balance | 0.620 | 0.620 | **0.644** | 0.642 | 0.638 | 0.640 |

Scores run 0–1, where 1 is perfect agreement. Global region only.

- **Land use mainly changes the carbon balance score.** It rises for every run, and most for the run without optimality changes (0.39 → 0.78). The likely reason is that clearing adds the carbon source that runs with frozen land use lack.
- **The optimality changes now hurt the carbon balance score** (0.78 → 0.65 → 0.58), where without land use they helped it. That is why their lead in the mean shrinks from 0.026 to 0.007.
- **Biomass and leaf area move in opposite directions.** Land use raises the biomass score of the run without optimality changes (it removes some of that run's excess forest) but lowers the other two. It lowers the leaf area score without optimality changes and raises it with them.
- **Every other variable is within 0.005** between fixed and transient land use.

## Scored against observations on natural land

A separate scoring, 2001–2016, using only cells that are at least 90% natural vegetation. Global totals cover all land.

| Run | Land use | Global GPP (PgC/yr) | Vegetation carbon (PgC) | Leaf area R² / RMSE (m²/m²) | GPP R² / RMSE (gC/m²/yr) | Vegetation carbon RMSE (kgC/m²) | Soil carbon RMSE (kgC/m²) |
|---|---|---:|---:|---:|---:|---:|---:|
| Observed | | 114 (FLUXCOM) | 373 (Xu–Saatchi) | | | | |
| No optimality | fixed | 140 | 869 | 0.32 / 1.86 | 0.82 / 429 | 5.6 | 10.4 |
| No optimality | transient | 137 | 650 | 0.33 / 1.88 | 0.82 / 428 | 5.3 | 10.4 |
| + optimality | fixed | 115 | 454 | 0.75 / 1.07 | 0.87 / 422 | 2.7 | 7.8 |
| + optimality | transient | **114** | **339** | 0.75 / **1.06** | 0.87 / 423 | **2.7** | **7.8** |
| + optimality, one quantum yield | fixed | 140 | 527 | **0.76** / 1.45 | **0.91** / 322 | 2.8 | 8.8 |
| + optimality, one quantum yield | transient | 135 | 396 | **0.76** / 1.43 | **0.91** / **320** | 2.8 | 8.8 |

GPP bias on natural land by zone (gC/m²/yr), fixed / transient land use:

| Zone | No optimality | + optimality | + optimality, one quantum yield |
|---|---:|---:|---:|
| Tropics | −177 / −177 | −432 / −434 | **+47 / +38** |
| Boreal | +445 / +444 | **+204 / +203** | +272 / +271 |
| Arctic | +329 / +329 | **+196 / +196** | +216 / +216 |

- **On natural land, land use changes nothing**, as expected. Every score and zonal bias matches to within rounding.
- **Land use cuts global vegetation carbon by 115–220 PgC.** With it, the optimality changes go from 22% over the observed total to 9% under it.
- **The optimality changes get the global totals right; one quantum yield gets the pattern right.** One quantum yield removes the tropical GPP deficit and has the lowest GPP error, but global GPP is about 135–140 PgC/yr.
- **All runs have too much GPP in the north**, by 200–440 gC/m²/yr, with or without land use.

## Next

1. Explain the northern GPP excess, which every run shares.
2. Find why the optimality changes lower the carbon balance score once land use is on: compare each run's land-use emissions and regrowth sink against the Global Carbon Project budget.
3. Choose between the best totals (optimality changes alone) and the best pattern (one quantum yield).
