# 007: Calibrating Every Gradient and Analyte

- **Status:** done 
- **Created:** 2026-11-22
- **Updated:** 2026-12-10
- **Due:** 2026-12-09 11:59pm

## Goal
Peak areas and calibration slopes for 3 analytes × 5 gradients.

## Steps
1. Choose a detection wavelength for `ome` and `nme2` from each standard's apex spectrum minus the blank, where the analyte absorbs strongly and the blank is low, and check each against a literature UV spectrum.
2. For each gradient, find each analyte's retention time and its width at half height, and check that ±0.05 min still covers the whole peak on the 0.50 min gradient. If it does not, set the window by gradient in Parameters, with the reason.
3. Check the blanks for peaks near each analyte's retention time on every gradient, and check the standards for co-eluting peaks.
4. Change the loading cell to read all 120 standards and 20 blanks, keeping only `time_min` and the detection wavelengths, so memory stays small.
5. Integrate every standard with the same blank subtraction and window, and make a table of area and area per mM, flagging any standard far from the others with the rule decided in task 006.
6. Fit a line of area against concentration for each analyte and gradient, and record the slope ± standard error, intercept, R², and residual SD.
7. Plot the residuals of each fit, to check for curvature or an offset between series.
8. Check that the slopes make chemical sense: at constant flow rate, the area per mM should change little with gradient length, so a large change needs an explanation.

## Done when
There's a table of 15 slopes with standard errors.

## Decisions to record
A detection wavelength for ome and nme2, checked on their spectra the way you did for 249 nm; whether ±0.05 min still fits the peaks on the 0.50 min gradient; and any co-elution.

## Checks to do myself (for the judgment log)
- [x] CHECK 2 in `analysis.ipynb`: the detection wavelengths of `ome` and `nme2`.
- [x] CHECK 4: one percent change per aldehyde, by calculator.
- [x] CHECK 5: the scatter, counted by eye.
- [x] Compare `CONCENTRATIONS_MM` in the notebook with `loaders.py`, lines 159 to 163, of mocca2 0.1.18. Write down how many of the 12 values match.

## Progress log
- 2026-12-09: the assistant added the 15 calibrations to `analysis.ipynb`. From the 0.50 to the 2.50 min gradient, the slopes rise from 272.2 ± 5.5 to 294.6 ± 2.5 (`ba`), 320.5 ± 2.8 to 351.3 ± 3.6 (`ome`) and 596.8 ± 14.2 to 671.4 ± 8.6 mAU s/mM (`nme2`). The widest peak is 0.87 s at half height, so the 6 s window covers it.
- 2026-12-10: compared `CONCENTRATIONS_MM` with lines 159 to 163 of `loaders.py` on GitHub (https://github.com/Bayer-Group/MOCCA/blob/main/src/mocca2/example_data/loaders.py#L159-L163). All 12 values match, so no slope changed. This checks the copying, not how the solutions were made.
- 2026-12-09: wavelengths accepted were 249nm (ba), 283nm (ome), and 347nm (nme2). These were the highest points on the absorbance peaks in which slight shifts of 2-3nm would cause the least difference in results, and matched the values used in Haas et al. (SI p. 26) (248, 283, 347 nm).

## Outcome
Yes, the slope does depend on gradient length as each aldehyde's slope rose (8.3% for ba, 9.6% for ome, and 12.5% for nme2). Each change is about 4-7 times its uncertaity (change/se). Scatter comes from the standards in ome and nme2 (74% and 88%), however it is unclear for ba (13%, p = 0.18). 