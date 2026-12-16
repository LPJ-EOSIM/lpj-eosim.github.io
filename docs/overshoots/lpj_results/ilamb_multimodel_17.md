# ILAMB: WIEMIP multi-model historical, 17 models

LPJ-EOSIM scores above the median WIEMIP model on **8 of 10** ILAMB variables (Biomass, GPP, Carbon balance, Soil C turnover (Koven), Soil C, ET, Burned area, Runoff).

[**Open the full ILAMB site →**](../../results/ilamb-wiemip-hist-17models/index.html) · [**Dashboard with absolute scores →**](../../results/ilamb-wiemip-hist-17models/dashboard.html)

## What was done

The overshoot historical run (1850–2023, CRUJRA climate) of all 17 models that have uploaded one was scored in one ILAMB comparison. JSBACH and JULES each have a second run with processes turned off, so there are 19 columns. The data are the uploads as of 16 December 2026, read through the WIEMIP registry, which applies each model's unit fixes. The ILAMB settings and scored years are those of the [TRENDY v14 comparison](../../results/optimality_ilamb_trendy.md). This updates the [September page](ilamb_multimodel.md), which had fewer models and older uploads.

## LPJ-EOSIM against the other models

One run per model, global models only.

| Variable | LPJ-EOSIM | Rank | Median model | Best model |
|---|---:|---:|---:|---|
| Biomass | 0.696 | 5 of 16 | 0.651 | ORCHIDEE-MICT (0.711) |
| GPP | 0.658 | 5 of 16 | 0.633 | ORCHIDEE-MICT (0.675) |
| LAI | 0.381 | 14 of 15 | 0.515 | CLM-FATES (0.580) |
| Carbon balance | 0.602 | 2 of 15 | 0.360 | LPX-Bern (0.624) |
| Soil C turnover (Koven) | 0.790 | 2 of 7 | 0.735 | LPX-Bern (0.845) |
| Ecosystem respiration | 0.589 | 8 of 15 | 0.589 | ORCHIDEE-MICT (0.629) |
| Soil C | 0.683 | 4 of 16 | 0.591 | LPJ-GUESS (0.701) |
| ET | 0.683 | 5 of 14 | 0.661 | CLM-FATES (0.701) |
| Burned area | 0.640 | 1 of 12 | 0.549 | LPJ-EOSIM (0.640) |
| Runoff | 0.711 | 2 of 15 | 0.699 | CARDAMOM (0.720) |

## All scores

Bold is the best global model for that variable. — means not uploaded or not scored. There is no overall mean, because models are missing different variables.

| Model | Biomass | GPP | LAI | Carbon balance | Soil C turnover (Koven) | Ecosystem respiration | Soil C | ET | Burned area | Runoff |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| BEPS | 0.62 | 0.60 | 0.52 | 0.31 | — | 0.52 | 0.41 | 0.49 | 0.49 | 0.60 |
| BiomeE | 0.60 | 0.63 | 0.49 | 0.14 | — | 0.59 | 0.68 | 0.65 | 0.56 | 0.67 |
| CARDAMOM | 0.70 | 0.65 | 0.57 | 0.49 | — | 0.59 | 0.17 | 0.66 | — | **0.72** |
| CLM | 0.59 | 0.67 | 0.51 | 0.43 | 0.73 | 0.59 | 0.35 | 0.70 | 0.59 | 0.71 |
| CLM-FATES | 0.67 | 0.67 | **0.58** | 0.35 | — | 0.61 | 0.69 | **0.70** | 0.56 | 0.70 |
| CoLM | 0.46 | 0.66 | 0.42 | 0.31 | 0.74 | 0.63 | 0.65 | 0.68 | 0.51 | 0.67 |
| DLEM | 0.61 | 0.58 | — | 0.36 | — | 0.57 | 0.59 | — | — | 0.66 |
| DVM-DOS-TEM (north of 29°N only) | — | 0.59 | 0.32 | — | — | 0.63 | 0.69 | 0.69 | — | — |
| EDv3 | 0.68 | 0.58 | 0.49 | 0.33 | 0.68 | 0.53 | 0.39 | 0.66 | 0.54 | 0.68 |
| JSBACH | 0.65 | 0.59 | 0.54 | 0.31 | 0.65 | 0.58 | 0.53 | 0.64 | 0.47 | 0.61 |
| JSBACH, no dynamic vegetation, wetlands or permafrost | 0.66 | 0.62 | 0.56 | 0.31 | 0.67 | 0.60 | 0.51 | 0.64 | 0.51 | 0.61 |
| JULES | 0.65 | 0.60 | 0.57 | 0.47 | — | — | 0.60 | 0.69 | 0.60 | — |
| JULES, fire off | 0.64 | 0.59 | 0.54 | 0.42 | — | — | 0.55 | 0.68 | — | — |
| LPJ-EOSIM | 0.70 | 0.66 | 0.38 | 0.60 | 0.79 | 0.59 | 0.68 | 0.68 | **0.64** | 0.71 |
| LPJ-GUESS | 0.70 | 0.66 | 0.55 | — | — | 0.61 | **0.70** | 0.65 | 0.54 | 0.71 |
| LPX-Bern | 0.70 | 0.60 | 0.33 | **0.62** | **0.84** | 0.54 | 0.67 | 0.66 | 0.47 | 0.70 |
| ORCHIDEE-MICT | **0.71** | **0.67** | 0.57 | 0.17 | — | **0.63** | 0.58 | 0.68 | — | 0.56 |
| TEM | 0.57 | 0.64 | 0.57 | 0.43 | — | 0.61 | 0.57 | — | — | 0.70 |
| VISIT-UT | 0.61 | 0.62 | 0.47 | 0.58 | 0.71 | 0.61 | 0.61 | 0.65 | 0.56 | 0.70 |

## Read the scores with these in mind

- **Carbon balance:** land use is fixed at 2023 in these runs, while the observed balance includes land-use emissions. The scores are not a clean test of the models.
- **DVM-DOS-TEM** covers only land north of about 29°N, so its scores are not comparable with the global models. It has no biomass score because one of the biomass maps is tropical.
- **Burned area** as uploaded runs from 11 Mha/yr (CoLM) to 800 Mha/yr (BiomeE), against about 480 observed (GFED4.1s). CoLM's value may be a units problem. CoLM is annual, spread evenly over the months.
- **CLM and CLM-FATES runoff** totals about 200,000 km³/yr, around five times the other models. Most of CLM's comes from Antarctica.
- **Soil carbon** is the top metre where a model uploaded it, and the whole column otherwise.
- **LPJ-GUESS:** GPP is net primary production plus autotrophic respiration, because its GPP file holds the per-plant-type values instead. Its carbon balance is left out as provisional.
- **JULES:** evapotranspiration is derived from latent heat. Its soil respiration and runoff are annual, so it has no ecosystem respiration or runoff score.
- **ORCHIDEE-MICT:** autotrophic respiration is GPP minus net primary production.
- **Soil carbon turnover** needs a model's own temperature and precipitation, which only some models uploaded.
- **DLEM and TEM** uploaded no total evapotranspiration, and DLEM no leaf area index.

## Files

On Hellgate, `/mnt/beegfs/scratch/tc229954e/wiemip_ilamb`: `code/` has the scripts, `check_all.tsv` the global total of every input.
