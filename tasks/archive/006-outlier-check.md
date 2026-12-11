# 006: Series 1 Level 075 Outlier: Solution or Injection?

- **Status:** done
- **Created:** 2026-11-22
- **Updated:** 2026-12-10
- **Due:** 2026-12-09 11:59pm

## Goal
Compute the area per mM of series 1 level 075 on all five gradients and compare it with series 2 and with the other levels (075).

## Steps
1. Find out from Haas et al. (2023) or the MOCCA documentation whether series 1 and 2 injected the same vials or separately prepared solutions, and record which.
2. Look at the raw chromatogram of series 1 level 075 at 249 nm beside series 2 level 075: retention time, peak shape, any extra peaks, and whether the 2443 mAU apex is above the detector's linear range.
3. Compare the spectrum at its apex with the series 2 level 075 apex spectrum, to check it is benzaldehyde and not another compound or a mislabeled vial.
4. Integrate benzaldehyde (249 nm, ±0.05 min, same blank method) for all 4 levels × 2 series on all 5 gradients, and compute the area per mM of each.
5. Make a table and a figure of area per mM against gradient length, with one marker per series and level, so that series 1 level 075 can be compared with the other 7 standards on every gradient.
6. Check the run timestamps for what was injected just before series 1 level 075, in case of carryover.
7. Decide: high on every gradient points to the solution; high on the 2.50 min gradient only points to one injection. Set `EXCLUDED_STANDARDS` to match, and write the reason in cell 18.

## Done when
Recorded whether it's high on every gradient or only on the 2.50 min gradient, and EXCLUDED_STANDARDS follows from that, with a reason written in cell 18.

## Checks to do myself (for the judgment log)
- [ ] CHECK 3 in `analysis.ipynb`: the five benzaldehyde slopes with and without series 1 level 075.
- [x] Look in Haas et al. (2023) for how the two series were prepared, and write down the page or section. (SI section S5, page S23)

## Progress log
- 2026-12-09: the assistant added the comparison to `analysis.ipynb`. Series 1 level 075 is high on all five gradients: 9.3 to 11.8 times series 2 level 075 at 249 nm, and 12.5 to 15.4 times at 281 nm, where the detector is not saturated. The five runs were injected one after another, from 12:43 to 12:57.
- 2026-12-09, Where looked: Haas et al. (2023), SI section S5, p. S23, and section S6, pp. S26 to S27
- 2026-12-09, What it says: each calibration was repeated once, as duplicate experiments
- 2026-12-09, What it doesn't say: whether the solutions were made separately
- 2026-12-10: Check 3 skipped, see cell 42 for the 2.50 min slope before and after

## Outcome
The errors were due to solution because it was about 10 times to high on all 5 gradients and compared with series 2 level 075 (which perfomed as expected). Thus, series 1 level 075 was left out on all five gradients. Slope would be 824.8 ± 1135.0 with it, and is 294.6 ± 2.5 mAU s/mM without it. In reference data, SI doesn't say how the two series were prepared, so I can't prove it was the solution.