# Digitizing the curves

I am converting the curves in a published figure into numerical data for analysis. Using WebPlotDigitizer, I select points along each curve and export their coordinates as CSV files. These are approximate values read from the image, rather than the authors' original data.

Source: Figure 1 in [arXiv:1904.07855](https://arxiv.org/pdf/1904.07855).

## Steps

1. Load the reference image into [WebPlotDigitizer](https://automeris.io/WebPlotDigitizer/) and choose a **2D X–Y plot**.
2. Calibrate both axes using labeled ticks. Set **both axes to logarithmic**: for example, use 10 and 100 on the x-axis, and 0.00001 and 0.01 on the y-axis.
3. Trace one rising curve at a time: PICO, S4, Simons, or LiteBIRD. Avoid the thin horizontal lines, which represent different quantities. Add more points where a curve bends.
4. Export each curve to its own CSV, such as `PICO.csv`. The first column is the multipole L; the second is the plotted value, L(L+1)C_L^α / (2π), in degrees squared.
5. Plot the exported points on logarithmic axes and compare them with the image to check the calibration and tracing.
6. Use the checked points for analysis. If a smooth curve is needed, interpolate between them in log–log space. Interpolation connects sampled points; a fitted model is a separate step.

## Notes for analysis

- The rising curves show forecast statistical uncertainty, as described in the figure caption. Check the paper's Eq. (21) before interpreting them as reconstruction noise.
- The current `PICO.csv` has no header. Read every row as data, and check its calibration before using it.
- Keep interpolation within the digitized range; values beyond that range require additional assumptions.
- The reference image is kept locally and ignored by Git, so it will not display in this document on GitHub.
