# BMSTU: Time Series Analysis

My solutions to hands-on assignments from the Time Series Analysis course (Bauman Moscow State Technical University).

## Assignments

| # | Topic | What was done |
|---|-------|---------------|
| [1](hw1/hw1.ipynb) | Epidemic wave analysis | Automatic estimation of the high-frequency periodicity in daily new cases: finding the period and formulating hypotheses about its origin. Automatic detection of the dates of the peak of each infection wave. |
| [2](hw2/hw2.ipynb) | Systolic peak detection in VPG | Implementation of a systolic peak detection algorithms for photoplethysmography (PPG), based on a published paper, applied to a videoplethysmography (VPG) signal. |
| [3](hw3/hw3.ipynb) | Granger causality: COVID-19 vaccination and tweets | Testing in both directions whether the dynamics of worldwide daily vaccinations Granger-cause the daily number of vaccine-related tweets. Includes the Dickey-Fuller stationarity test, VAR lag selection by AIC and the Granger test. No Granger causality was found in either direction. |
| [4](hw4/hw4.ipynb) | Kalman filter for ECG denoising and gap filling| VAR(30) with a Kalman smoother on 8-lead ECG. Noise was reduced (RMSE 0.045 → 0.011), but the QRS peak inside the long gap was not recovered. |