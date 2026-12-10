---
name: calibrate-slope
description: Write the notebook cell that fits one HPLC calibration line (one aldehyde on one gradient) in analysis.ipynb, with its slope, standard error and residual plot. Use when asked to calibrate an analyte, get a calibration slope, or check one of the 15 slopes.
---

# Calibration slope of one aldehyde on one gradient

Arguments: $ARGUMENTS, an analyte code and a gradient code, such as `ba 250`.

- Analyte: `ba` (benzaldehyde), `ome` (4-methoxybenzaldehyde) or `nme2` (4-(dimethylamino)benzaldehyde).
- Gradient: `050`, `075`, `100`, `150` or `250`, in hundredths of a minute.

If either is missing or not listed here, say so and stop.

## Method

The cell uses what `analysis.ipynb` already defines. Read the notebook to confirm these names exist. If one is missing, say which and stop. Add no new number.

1. Blank: the mean of the two blanks of the same series and gradient, interpolated onto the standard's time axis (`subtract_blank`).
2. Wavelength: `DETECTION_NM[analyte]`, which is 249 nm for `ba`, 283 nm for `ome` and 347 nm for `nme2`.
3. Peak area: trapezoid rule over the apex ± `HALF_WINDOW_MIN` (0.05 min), in mAU s (`measure_peak`).
4. Left out: the standards in `SLOPE_EXCLUSIONS`.
5. Fit: `calibrate(analyte, gradient)`, a straight line of area against concentration in mM, with `scipy.stats.linregress`.

## Output

Before the code, say in two sentences what the cell does and what to check in it. Then give one code cell, for the student to paste into the notebook, that:

1. calls `fit, points = calibrate(analyte, gradient)`;
2. prints the number of standards, the slope ± standard error (mAU s/mM, 1 decimal), the intercept ± standard error (mAU s, 1 decimal), R² (4 decimals) and the residual standard deviation with n − 2 degrees of freedom (mAU s, 1 decimal);
3. plots `points["residual"]` against `points["conc_mM"]` with `fig, ax = plt.subplots()`, a circle for series 1, a square for series 2, a dashed line at zero, and axis labels with units.

Do not edit the notebook, and do not interpret the result.

## Check

`ba 250` must give 294.6 ± 2.5 mAU s/mM from 7 standards, as in the notebook's first analysis. If it does not, find the step above that differs before using the skill on another combination.
