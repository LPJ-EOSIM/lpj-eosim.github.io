# NMIP: corrected maintenance respiration (PR #447), ILAMB

**The respiration fix raises the ILAMB biomass score from 0.54 to 0.65 and leaves every other score within 0.02.** Mean of the seven scores: main 0.627, fix 0.646, fix with central nitrogen fixation 0.646. The fix works for carbon. Its cost is nitrogen: soil N2O goes up 19% on its own (see [PR #447](https://github.com/LPJ-EOSIM/LPJ/pull/447)).

[**Open the full ILAMB site →**](../results/ilamb-nmip-resp-k/index.html) · [**Dashboard →**](../results/ilamb-nmip-resp-k/dashboard.html)

## What was done

In nitrogen runs, sapwood and fine-root maintenance respiration used the rate constant for 0 °C as the rate at 10 °C. PR #447 puts in the 10 °C value (0.0548 → 0.095218 gC/gN/day, as LPJ-GUESS has since 2008). Plants respire more, so they hold less carbon.

Three global runs, identical except for the rows below:

| Run | Respiration constant | Nitrogen fixation |
|---|---|---|
| **main** | old (0.0548) | high setting |
| **respiration fix** | corrected (0.095218) | high setting |
| **respiration fix + central fixation** | corrected (0.095218) | central setting |

All three are NMIP setup, S3 (climate, CO2, land use and nitrogen inputs all change over time), CRUJRA climate, SPITFIRE fire, each spun up from scratch at 0.5°, 1850–2024. main is LPJ 13d042f4. The ILAMB settings are the same as in the ERA5 v4 comparison.

## Scores

| Variable | main | respiration fix | fix + central fixation |
|---|---:|---:|---:|
| **Biomass** | 0.543 | **0.648** | 0.647 |
| Gross primary productivity | 0.643 | 0.644 | 0.645 |
| Ecosystem respiration | 0.608 | 0.605 | 0.606 |
| Soil carbon | 0.635 | 0.649 | 0.655 |
| Evapotranspiration | 0.684 | 0.684 | 0.684 |
| Burned area | 0.556 | 0.575 | 0.571 |
| Runoff | 0.715 | 0.715 | 0.715 |
| **Mean of the seven** | 0.627 | 0.646 | 0.646 |

Central fixation changes no score by more than 0.006. Its job is nitrogen (N2O 9.5 → 8.6 TgN/yr), which ILAMB does not score here.

## Where the biomass gain comes from

Vegetation carbon over each dataset's own area, PgC, 2005–2024:

| Dataset (area) | Observed | main | respiration fix | fix + central fixation |
|---|---:|---:|---:|---:|
| ESA CCI (global) | 392 | 646 | 490 | 485 |
| Xu & Saatchi (global) | 475 | 646 | 489 | 484 |
| Thurner (northern and temperate forest) | 164 | 268 | 166 | 165 |
| Saatchi (tropics) | 344 | 374 | 319 | 316 |

- **Outside the tropics, main had about 60% too much vegetation carbon; the fix lands on the observations.** Against Thurner the score goes 0.42 → 0.65.
- **In the tropics the fix overshoots a little:** 374 → 319 PgC against 344 observed.
- **Globally the model is now within 3% of Xu & Saatchi and 25% above ESA CCI.**

## Global carbon and nitrogen, 1850–2024

![Global carbon stocks](../img/nmip/resp_k/carbon_stocks.png)
![Global carbon fluxes](../img/nmip/resp_k/carbon_fluxes.png)
![Global nitrogen stocks](../img/nmip/resp_k/nitrogen_stocks.png)
![Global nitrogen fluxes](../img/nmip/resp_k/nitrogen_fluxes.png)

Annual global totals. In the legends, "k fix" is the respiration fix and "MID_BNF" the central fixation setting. Net land uptake (NBP) is positive into the land.


## What still limits the scores

| Variable | Model | Observed | Problem |
|---|---:|---:|---|
| Gross primary productivity (FLUXCOM, PgC/yr) | 133 | 114 | 17% too high in all three runs |
| Ecosystem respiration (FLUXCOM, PgC/yr) | 123 | 96 | 29% too high in all three runs |
| Burned area (GFED4.1s, % of land) | 0.68 | 0.33 | twice the observed area |
| Soil carbon (HWSD, PgC) | 2111 | 1234 | model counts all depths, HWSD only the top metre |

- The fix moves gross productivity and ecosystem respiration by 2–3 PgC/yr, so neither score changes.
- Leaf area, net land uptake and atmospheric CO2 are not scored: this ILAMB setup does not take them.

## Next

1. Land PR #447 together with the central fixation setting, which takes back about half of the N2O rise and costs no ILAMB score.
2. Add leaf area and net land uptake to this ILAMB setup: the fix cuts leaf area 13%, and that has not been checked against observations.
3. Look at tropical biomass, now 7% below Saatchi after the fix.

Run folders: `NMIP/nmip_ncomp/nmip_ncomp_{A,K,J2}` on Hellgate scratch; ILAMB in `NMIP/nmip_ncomp/ilamb/`.
