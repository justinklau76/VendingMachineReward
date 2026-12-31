# EEG Alpha Oscillations: Eyes Open vs. Eyes Closed

**Justin Lau | Computational Neuroscience Project**

## Overview

I used publicly available electroencephalography (EEG) recordings to investigate how closing the eyes affects alpha oscillations. I wanted to understand how a change in sensory input relates to measurable patterns of brain activity and learn how to process and analyze real EEG data using Python.

This exploratory project attempts to reproduce a well-known neuroscience finding: alpha activity often becomes stronger over the back of the scalp when the eyes are closed. I also compared changes across four scalp regions and examined differences between individual participants.

## Research questions and hypotheses

1. Does occipital alpha power increase when participants close their eyes?
2. Is the relative increase larger at occipital electrodes than at frontal electrodes?

I expected alpha power to increase when the eyes were closed, with a larger increase in the occipital region.

## Background

EEG measures electrical voltage differences using electrodes placed on the scalp. Alpha oscillations are rhythmic patterns of activity in the 8–13 Hz frequency range. They are commonly associated with relaxed wakefulness and tend to be especially noticeable over the back of the scalp when visual input is reduced.

To measure alpha activity, I used power spectral density (PSD), which describes how the power of a signal is distributed across frequencies. The area under the PSD curve between 8 and 13 Hz estimates alpha-band power.

## Dataset

I used the [PhysioNet EEG Motor Movement/Imagery Dataset](https://physionet.org/content/eegmmidb/1.0.0/), which contains EEG recordings from 109 participants collected using 64 scalp electrodes at a sampling rate of 160 Hz.

For this pilot analysis, I selected participants 1–5 and used their approximately one-minute baseline recordings:

- Run 1: eyes open
- Run 2: eyes closed

Three participants (2, 4 and 5) had sufficient usable data in both conditions. Participants 1 and 3 were excluded because at least one recording contained fewer than five usable four-second windows.

## Methods

I performed the analysis in Python using MNE, NumPy, pandas, SciPy and Matplotlib.

### Signal processing

1. Downloaded and loaded the EEG recordings through MNE.
2. Applied a 1–40 Hz bandpass filter to reduce slow drift and high-frequency noise.
3. Applied an average EEG reference by subtracting the average electrode voltage at each time point.
4. Selected 12 electrodes grouped into four scalp regions:

   | Region | Electrodes |
   |---|---|
   | Occipital | O1, Oz, O2 |
   | Parietal | P3, Pz, P4 |
   | Central | C3, Cz, C4 |
   | Frontal | F3, Fz, F4 |

5. Split each recording into nonoverlapping four-second windows. Rejected any window with a peak-to-peak voltage above 300 µV or below 1 µV in any selected channel. Required at least five usable windows per recording.
6. Estimated PSD using Welch's method with 640-sample segments, giving frequency bins spaced 0.25 Hz apart.
7. Integrated the PSD from 8 to 13 Hz to calculate absolute alpha power in µV². Averaged the three electrode values for each region.

### Statistical analysis

Because each participant completed both conditions, I used a paired comparison. For every participant and region, I calculated the natural logarithm of the closed/open alpha-power ratio. This expresses change relative to each participant's starting alpha level and reduces the influence of differences in baseline power.

I used two-sided one-sample t-tests to determine whether the mean log change differed from zero. The primary test examined occipital power, while the second test compared the occipital and frontal log changes within each participant.

I converted the mean log changes and their 95% confidence intervals back to ratios for easier interpretation. I also calculated Cohen's d_z, a standardized effect size for paired measurements.

## Results

| Comparison | Ratio | 95% confidence interval | p-value | Cohen's d_z |
|---|---:|---:|---:|---:|
| Occipital: eyes closed / eyes open | 9.32 | 0.11–772.34 | 0.162 | 1.25 |
| Occipital change / frontal change | 2.27 | 0.78–6.63 | 0.081 | 1.91 |

All three included participants showed increased occipital alpha power when their eyes were closed. On average, the geometric mean closed/open ratio was 9.32 for occipital power, compared with 6.25 for parietal, 3.22 for central and 4.09 for frontal power.

![Average occipital power spectrum for eyes-open and eyes-closed recordings](figures/power_spectrum.png)

The average occipital power spectrum shows a prominent peak within the alpha frequency band in the eyes-closed condition.

![Individual changes in occipital alpha power](figures/participant_responses.png)

The size of the response differed substantially between participants.

![Closed/open alpha-power ratios by scalp region](figures/regional_comparison.png)

Although the observed changes were consistent with my hypotheses, neither statistical test reached the conventional significance threshold of p < 0.05. Both confidence intervals include a ratio of 1, which represents no difference. Therefore, the results suggest a pattern but do not establish a reliable population-level effect.

## Limitations and next steps

- Only three participants passed the quality checks, so the estimates are highly uncertain and may not represent the full dataset.
- Eye movements, muscle activity and other artifacts may still affect EEG readings even after filtering and window rejection.
- The recordings were collected in a fixed order, so the eyes-open and eyes-closed comparison may also reflect changes over time.
- Scalp electrodes reflect electrical activity measured at the scalp; they cannot precisely identify the brain structures generating it.

My next step would be to extend the same analysis to all available participants, review the reasons for exclusions, and test whether different artifact-rejection thresholds produce similar findings.

## Reproducing the analysis

1. Open [EEG_Alpha_Analysis.ipynb](EEG_Alpha_Analysis.ipynb) in Google Colab.
2. Use a fresh Python runtime and install the package versions listed in [requirements.txt](requirements.txt) for the closest match to the original analysis. The notebook's first cell installs MNE.
3. Run the remaining cells in order. Internet access is required because MNE downloads the EEG recordings from PhysioNet.
4. Review the generated figures and CSV files. The final cell creates a ZIP archive of the results and figures for download in Colab.

The notebook currently analyzes participants 1–5. The original package versions are recorded in requirements.txt.

## Repository contents

| File or folder | Description |
|---|---|
| `EEG_Alpha_Analysis.ipynb` | EEG processing, statistical analysis and visualization |
| `requirements.txt` | Python package versions |
| `figures/` | Raw EEG example, power spectrum, individual responses and regional comparison |
| `results/participant_alpha_power.csv` | Alpha power for each included participant and condition |
| `results/exclusions.csv` | Excluded participants and reasons |
| `results/statistical_summary.csv` | Effect estimates, confidence intervals, p-values and effect sizes |
| `LICENSE` | MIT license for repository code |

## References

- [PhysioNet: EEG Motor Movement/Imagery Dataset](https://physionet.org/content/eegmmidb/1.0.0/)
- [MNE-Python: EEGBCI dataset loader](https://mne.tools/stable/generated/mne.datasets.eegbci.load_data.html)
- [MNE-Python: Frequency and time-frequency analysis](https://mne.tools/stable/auto_tutorials/time-freq/index.html)
- [SciPy: One-sample t-test](https://docs.scipy.org/doc/scipy/reference/generated/scipy.stats.ttest_1samp.html)

This project uses existing public data; the original EEG recordings are available from PhysioNet.
