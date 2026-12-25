# What degrades in a PEM fuel cell?

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Huzaifaahmad001/pemfc-degradation-cross-check/blob/main/pemfc_degradation_colab.ipynb)

Do polarization curves, impedance spectra (EIS) and the long-term voltage
record tell the same ageing story? Two 5-cell PEM fuel-cell stacks
(100 cm2 per cell) ran for about 1,000 h at 0.70 A/cm2: FC1 at constant
current, FC2 with a 5 kHz current ripple.

## Main result

| | FC1 | FC2 |
|---|---|---|
| Voltage lost | 4.0 % in 1,154 h | 5.6 % in 1,021 h |
| Trend per cell | -24 uV/h | -24 uV/h |
| Ohmic resistance (EIS) | +2 % | +5 % |
| Ohmic share of the loss | about 5 % | about 8 % |

- The ohmic resistance is **not** the main cause of the voltage loss.
- The common five-parameter fit misses the data by less than 1 mV, but its
  ohmic resistance falls to zero for FC2. A good fit is not a correct model.
- How the rest splits into kinetic and transport loss depends on an assumed
  exponent. These data cannot settle it.

![Ohmic test](results/fig4_ohmic_test.png)
![Loss budget](results/fig5_loss_budget.png)

## How to run

1. Get FC1_FC2_Excel.zip (47.7 MB) from the data source below.
2. Open the notebook in Google Colab and choose Runtime > Run all.
3. Pick the zip when Cell 2 asks for it.

## A trap in the data

The stack-voltage column of FC2 is about 56 mV below the sum of the five
cells after 505 h. The notebook uses the sum of the cells. With the raw
column the loss would look like 7.4 % instead of 5.6 %.

## Limits

- One stack per condition, so no general claim about current ripple.
- The voltage model is empirical.
- No microscopy, catalyst area or gas-crossover data.
- A straight-line lifetime forecast was tested and failed.

## Data

FCLAB Research Federation (FR CNRS 3539, France), IEEE PHM 2014 Data
Challenge, https://doi.org/10.25666/DATAUBFC-2021-07-19
Data paper: Pahon et al., Data in Brief 45 (2022) 108601.
The raw data are not included here.

## AI assistance

Code, analysis and text were drafted with AI assistance (Claude, Anthropic).
Huzaifa Ahmad ran the notebook in Google Colab.
[HUZAIFA TO FILL IN: your own part, or delete this line]

## Licence

MIT for the code. The data keep their own licence.
