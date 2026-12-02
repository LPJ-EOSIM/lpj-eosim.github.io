# Optimality-based vegetation in LPJ-EOSIM, with land use: ILAMB

With transient land use and nitrogen, LPJ with the three optimality changes scores **0.643** on ILAMB (mean over ten variables), against **0.636** without them and **0.635** with one quantum yield added: on ILAMB the three are nearly tied, far closer than without land use (0.62 against 0.58).

[**Open the full ILAMB site →**](ilamb-optimality-s3/index.html)
· [**Dashboard with absolute scores →**](ilamb-optimality-s3/dashboard.html)

## What was done

The same three optimality changes as on the [fixed-land-use page](optimality_ilamb.md) (cover ceiling, stomata that respond to dry air, seasonal grass leaf area) were run again with land use changing through time.

All three runs are global, with nitrogen and nitrogen fertilizer, the climate-effect fixes, CRU TS 4.10 climate, and LUH land use from 1700 to 2026 (TRENDY S3 style). Scoring covers 2001–2016.

## Runs

| Run | Optimality changes | Light-use factor | ILAMB mean |
|---|---|---|---:|
| No optimality changes (`S3N_base`) | — | LPJ's (0.5 trees / 1.0 grass) | 0.636 |
| **+ optimality** (`S3N_combo`) | all three | LPJ's | **0.643** |
| + optimality, one quantum yield (`S3N_combo_phi0082`) | all three | 0.082 for all plants | 0.635 |

The mean is the unweighted average of the ten variable scores below (surface air temperature, a forcing check, left out).

## Scores by variable

| Variable | No optimality | + optimality | + optimality, one quantum yield |
|---|---:|---:|---:|
| Biomass | 0.596 | 0.633 | **0.681** |
| Gross primary productivity | 0.644 | **0.661** | 0.655 |
| Leaf area index | 0.444 | **0.545** | 0.508 |
| Net ecosystem carbon balance | **0.779** | 0.646 | 0.583 |
| Ecosystem respiration | 0.581 | **0.611** | 0.590 |
| Soil carbon | **0.686** | 0.681 | 0.670 |
| Soil carbon, extended (Koven) | 0.719 | **0.754** | **0.754** |
| Evapotranspiration | 0.697 | 0.698 | **0.703** |
| Runoff | 0.693 | 0.692 | **0.696** |
| Burned area | **0.517** | 0.506 | 0.505 |

Scores run 0–1, where 1 is perfect agreement. Global region only.

- **Leaf area and biomass gain most** from the optimality changes (leaf area 0.44 → 0.55, biomass 0.60 → 0.63, or 0.68 with one quantum yield).
- **Net ecosystem carbon balance loses most** (0.78 → 0.65 → 0.58). This one variable cancels most of the gain in the mean: over the other nine variables the means are 0.620, 0.642 and 0.640.

## Scored against observations on natural land

A separate scoring, 2001–2016, using only cells that are at least 90% natural vegetation.

| Run | Global GPP (PgC/yr) | Vegetation carbon (PgC) | Leaf area R² / RMSE (m²/m²) | GPP R² / RMSE (gC/m²/yr) | Vegetation carbon RMSE (kgC/m²) | Soil carbon RMSE (kgC/m²) |
|---|---:|---:|---:|---:|---:|---:|
| Observed | 114 (FLUXCOM) | 373 (Xu–Saatchi) | | | | |
| No optimality | 137 | 650 | 0.33 / 1.88 | 0.83 / 428 | 5.3 | 10.4 |
| + optimality | **114** | **339** | 0.75 / **1.06** | 0.87 / 423 | **2.7** | **7.8** |
| + optimality, one quantum yield | 135 | 396 | **0.76** / 1.43 | **0.91** / **320** | 2.8 | 8.8 |

GPP bias by zone (gC/m²/yr):

| Zone | No optimality | + optimality | + optimality, one quantum yield |
|---|---:|---:|---:|
| Tropics | −177 | −434 | **+38** |
| Boreal | +444 | **+203** | +271 |
| Arctic | +329 | **+196** | +216 |

- **The optimality changes get the global totals right**: GPP matches FLUXCOM and vegetation carbon falls from 650 to 339 PgC, against 373 observed.
- **One quantum yield gets the pattern right**: it removes the tropical GPP deficit and has the lowest GPP error, but global GPP is back to 135 PgC/yr.
- **All three runs have too much GPP in the north**, by 200–440 gC/m²/yr.

## Next

1. Explain the northern GPP excess, which every run shares.
2. Choose between the best totals (optimality changes alone) and the best pattern (one quantum yield).
3. Find why the optimality changes lower the net ecosystem carbon balance score once land use is on.
