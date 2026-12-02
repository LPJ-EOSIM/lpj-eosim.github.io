# Optimality-based vegetation in LPJ-EOSIM: ILAMB

LPJ with the three optimality changes and nitrogen scores **0.62** on ILAMB (mean over ten variables), against **0.58** for LPJ with the climate-effect fixes alone: the optimality changes help.

[**Open the full ILAMB site →**](ilamb-optimality-s2/index.html)
· [**Dashboard with absolute scores →**](ilamb-optimality-s2/dashboard.html)

## What was done

Every run starts from the same LPJ: `main` with the climate-effect fixes on. Three ideas from eco-evolutionary optimality theory were added on top:

| Change | What it replaces in LPJ | Source |
|---|---|---|
| **Cover ceiling** | The fixed 95% tree-cover limit. Each year the climate sets the most light a canopy can usefully absorb (limited by water or by the cost of leaves), and cover is capped there. | Cai et al. 2025, *Commun. Earth Environ.* 6:19 |
| **Stomata respond to dry air** | The fixed ratio of leaf-internal to outside CO₂ (0.8). It now falls as the air gets drier. | P-model (Wang et al. 2017) |
| **Grass seasonal leaf area** | Grass that keeps full leaf all year. Grass leaf area now follows the season's growing potential, with a lag. | Zhou et al. 2025 |

Two more variants replace LPJ's per-plant-type light-use factor (`alphaa`: 0.5 for trees, 1.0 for grass) with one quantum yield for all plants, either the flux-tower-calibrated value or the theoretical maximum.

All runs are global, CRU TS 4.10 climate, land use fixed at 1700 (TRENDY S2 style), 2001–2016 for scoring.

## Runs

| Run | Optimality changes | Nitrogen | Light-use factor | ILAMB mean |
|---|---|---|---|---:|
| Climate-effect fixes only (`base`) | — | no | LPJ's (0.5 / 1.0) | 0.580 |
| + nitrogen (`base_N`) | — | yes | LPJ's | 0.596 |
| + optimality (`combo`) | all three | no | LPJ's | 0.609 |
| **+ optimality + nitrogen** (`combo_N`) | all three | yes | LPJ's | **0.622** |
| + optimality, one calibrated quantum yield (`combo_phi0082`) | all three | no | 0.082 × temperature curve | 0.591 |
| + optimality, theoretical quantum yield (`combo_phi0125`) | all three | no | 1/8 × temperature curve | 0.539 |

The mean is the unweighted average of the ten variable scores below (surface air temperature, a forcing check, left out).

## Scores by variable

| Variable | fixes only | + nitrogen | + optimality | **+ optimality + nitrogen** | one quantum yield, calibrated | one quantum yield, theory |
|---|---:|---:|---:|---:|---:|---:|
| Biomass | 0.463 | 0.536 | 0.682 | 0.669 | **0.693** | 0.632 |
| Gross primary productivity | 0.612 | 0.642 | 0.644 | **0.663** | 0.612 | 0.460 |
| Leaf area index | 0.472 | 0.506 | 0.495 | **0.523** | 0.456 | 0.404 |
| Net ecosystem carbon balance | 0.316 | 0.385 | 0.346 | **0.424** | 0.257 | 0.146 |
| Ecosystem respiration | 0.557 | 0.584 | 0.602 | **0.613** | 0.554 | 0.430 |
| Soil carbon | **0.707** | 0.687 | 0.682 | 0.682 | 0.683 | 0.668 |
| Soil carbon, extended (Koven) | **0.758** | 0.719 | 0.750 | 0.752 | 0.750 | 0.750 |
| Evapotranspiration | 0.696 | 0.696 | 0.699 | 0.698 | 0.705 | **0.708** |
| Runoff | 0.694 | 0.693 | 0.691 | 0.691 | 0.696 | **0.699** |
| Burned area | **0.521** | 0.516 | 0.500 | 0.502 | 0.500 | 0.499 |

Scores run 0–1, where 1 is perfect agreement. Global region only.

## Where the gains and losses are

| | Fixes only | + optimality + nitrogen | Observed |
|---|---:|---:|---:|
| Global GPP (PgC/yr) | 155 | 115 | 114 (FLUXCOM) |
| Global vegetation carbon (PgC) | 1,065 | 454 | 373 (Xu–Saatchi) |

- **Biomass gains most** (0.46 → 0.67): without the ceiling, LPJ holds about three times the observed vegetation carbon.
- **Northern peat soil carbon gets worse** (NCSCD benchmark 0.76 → 0.58): lower northern productivity builds less soil carbon there.
- **Tropical GPP is now too low** (about 20% under FLUXCOM): the ceiling cuts tropical tree cover from 0.95 to about 0.85.
- **One quantum yield for all plants** gives the best GPP pattern but about 40% too much GPP without nitrogen, which costs it on GPP, respiration and carbon balance.

## Next

1. Run the one-quantum-yield variants with nitrogen, which should pull their GPP back down.
2. Find why tropical GPP drops: the ceiling's energy limit, or the way excess cover is removed (whole trees go to litter).
3. Check the northern soil-carbon loss against the boreal productivity drop.
