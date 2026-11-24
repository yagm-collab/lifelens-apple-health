# LifeLens: Decoding Personal Behavior Through Apple Health Data

A personal data science project analyzing my own iPhone Health data spanning 2018-2026 (with a data gap in 2021-2023): physical activity, walking biomechanics and headphone audio exposure.

## Motivation
My phone has been recording how I move since 2018. Beyond step counts, it also measures *how* I walk (speed, step length, asymmetry, double support time) and how loud I listen to music. LifeLens uses this record to explore how my lifestyle changed over the years, what shapes the way I walk, and whether my behavior is predictable.

## Data
| Variable | Period | Notes |
|---|---|---|
| Steps, walking distance, floors climbed | Nov 2018 to Jan 2021, Oct 2023 to Nov 2026 | ~1,960 days with records (see data gap below) |
| Headphone audio level (dB) | Oct 2019 to Nov 2026 | ~45k measurements |
| Walking speed, step length, asymmetry, double support | Oct 2023 to Nov 2026 | Measured while walking |
| Active / basal energy | Oct 2023 to Nov 2026 | Phone estimates |

- **Source:** My own Apple Health export (iPhone).
- **Privacy:** Raw exports are **not** included in this repository. Only anonymized, aggregated tables are shared. Personal attributes (height, weight, device details) are removed.

## Pre-registered Hypotheses
These hypotheses were defined **before** any testing was performed.

### Main hypotheses

**H1: Lifestyle evolution from 2018 to 2026**
Have my physical activity patterns undergone significant structural changes over time (e.g., during the 2020 pandemic)?
- H₀: There are no structural changes in my daily step count over time.
- H₁: There is at least one structural change in my daily step count over time.
- *Method:* Time series analysis, change point detection. Because of the 2021-2023 data gap, change points are searched separately within two periods (Nov 2018 to Jan 2021 and Oct 2023 to Nov 2026), and the two periods are then compared. Missing days are not imputed.

**H2: The sound of movement**
Do I walk faster or slower when I am listening to something on headphones?
- H₀: My walking speed is the same whether or not I am listening to something on headphones.
- H₁: My walking speed is different when I am listening to something on headphones.
- *Method:* Matching each walking speed measurement with the times I was using headphones, then comparing the two groups while accounting for time of day and weekday/weekend.

**H3: What drives my walking asymmetry?**
Is walking asymmetry associated with walking speed, time of day, the number of steps I have taken so far that day, and the number of floors climbed?
- H₀: None of these factors are associated with walking asymmetry.
- H₁: At least one of these factors is associated with walking asymmetry.
- *Method:* A single multivariable model. Since most asymmetry values are zero, a two-part model is used (presence of asymmetry, then its magnitude).

**H4: Predicting tomorrow's activity**
Can my past activity predict next-day step count better than simple baselines?
- H₀: Machine learning models do not outperform baseline models (e.g., "same as yesterday", weekly average).
- H₁: Machine learning models outperform baseline models.
- *Method:* Linear Regression, Random Forest, gradient boosting; chronological train/test split; MAE and RMSE.

### Supporting analyses
- **S1 (Weekday vs. weekend):** Does my mean daily step count differ between weekdays and weekends? (also used as a feature in H4)
- **S2 (Hidden daily profiles):** Can distinct types of days be identified with unsupervised learning? (K-Means, PCA, silhouette score)

### Statistical notes
- Multiple testing is corrected using the Holm method.
- Results describe associations only; no causal claims are made.
- Findings belong to a single person and are not generalized to a population.

## Limitations
- **Data gap (Feb 2021 to Sep 2023):** Recording stopped across all metrics (steps and headphone audio alike), apart from a short period in May-June 2022. This points to a device/data transfer issue rather than inactivity. These days are treated as missing, not as zero activity.
- Only H1 uses data from before the gap; H2, H3, H4 and S2 use data from October 2023 onward, when gait metrics became available.
- Steps and gait are only recorded when the phone is carried.
- Phone-based measurements may contain sensor and algorithm noise.

## Repository Structure
*(will be updated as the project progresses)*

---
*This is an independent personal project and is not affiliated with Apple Inc.*
