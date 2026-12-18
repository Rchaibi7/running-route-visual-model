# Study Protocol: Running Route Visual Model

**Version:** 0.1  · **Status:** Pre-data-collection
Author: Rayane Chaibi

> This protocol is written before any analysis code. Changes after this point are logged in Section 12 with a date and a reason.

---

## 1. Background and rationale

Wearable sensors are increasingly used in drug development to measure how patients function in daily life. A landmark example is stride velocity 95th centile (SV95C), the first wearable-derived digital endpoint qualified by the European Medicines Agency for Duchenne muscular dystrophy trials (secondary endpoint in 2019, primary endpoint in 2023).

This project applies the same pipeline, from raw sensor data to a validated metric to a prediction, to a single runner on a fixed 8.51-mile urban course. The goal is to practice endpoint definition, cohort separation, pre-registration and honest validation on a small, fully controllable problem.

## 2. Objectives

| Level | Question |
|---|---|
| **Primary** | Can partial runs predict the runner's finish time and sector times on the full course? |
| **Secondary** | Can a heart-rate model trained on an external cohort predict heart rate on this course? |
| **Exploratory** | How do pace-based training load and modeled fitness/fatigue change over time? |

## 3. Study design

Single-subject (n-of-1), prospective prediction study with an external training cohort for the secondary objective.

## 4. Data sources

| Source | Role | Contents | Notes |
|---|---|---|---|
| Subject's Strava runs | Primary analysis data | GPS, time, distance, elevation (no heart rate yet) | Partial coverage: at least one run per sector; some runs cover 1.5+ sectors |
| FitRec / Endomondo dataset (UC San Diego) | External cohort, secondary objective | ~253k workouts, ~1.1k users: heart rate, speed, GPS, altitude | Academic use only. **Never committed to this repository.** |
| Validation run | Primary endpoint ground truth | One full-course run recorded on Strava | Run only after the prediction is committed (Section 8) |

## 5. Course definition

- **Course:** Davis Square → Somerville Community Path → Lechmere → First St → Binney St → Moderna → path beside the tracks → MIT Building 35 → Mass Ave → Memorial Drive sidewalk → Western Ave bridge → Western Ave → Everett St → Guest St → New Balance
- **Length:** 8.51 mi (319 hand-placed points; reference file `data/course.json`)
- **Sectors:**

| Sector | Stretch | Distance |
|---|---|---|
| S1 | Davis Square → Lechmere | 3.03 mi |
| S2 | Lechmere → BU Bridge | 2.83 mi |
| S3 | BU Bridge → New Balance | 2.65 mi |

## 6. Endpoints

**Primary endpoint:** absolute error, in seconds, between the predicted and observed total finish time on the validation run.
- *Key secondary measures:* absolute error for each sector time, and whether the observed time falls inside the pre-registered 80% prediction interval.

**Secondary endpoint:** heart-rate prediction error (RMSE, beats per minute) on held-out users from the external cohort.
- Tested on the subject later, once runs with heart rate are available.

**Exploratory:** per-run training load from pace and duration, and a fitness-fatigue (impulse-response) model fitted to the subject's history.

## 7. Analysis plan

1. **Ingestion.** Parse GPX/Strava data into a SQLite database: runs, samples and sector efforts.
2. **Map matching.** For each run, find the portions that follow the course (within a distance tolerance) and time every sector, or part of a sector, that the run covers.
3. **Fatigue adjustment.** Sector efforts from short runs are run on fresh legs, but in the full course S3 starts after 5.86 miles. Pace drift will be estimated from the subject's longer runs and checked against the external cohort.
4. **Prediction.** Combine the adjusted sector paces into a full-course prediction. Uncertainty is estimated by bootstrap (resampling the runs) and reported as an 80% prediction interval.
5. **Secondary model.** Train on the external cohort with a **split by user, not by workout**: no person appears in both training and test data. The test set is evaluated once, at the end.

## 8. Pre-registration procedure

- The final prediction (total time, sector times and interval) is written to `predictions/prediction-v1.md`.
- It is committed and tagged `prediction-v1` **before** the validation run. The commit timestamp is the proof.
- No model changes after tagging. Any later model is a new version (`v2`) and is reported separately.

## 9. Validation run conditions

- Run the full course as defined in Section 5, recorded on Strava.
- Log conditions: date, start time, temperature, wind, sleep the night before, and how you felt.
- Note any deviations, such as a stop at a light, a detour or a GPS dropout. Deviations are reported, not edited out.

## 10. Data privacy

- **Privacy zones:** the first and last 400 m of every run are removed before any GPS data is stored in the repository.
- Raw GPX files stay local and are listed in `.gitignore`.
- External-cohort data is downloaded by script and never committed.

## 11. Limitations

- n-of-1 with few runs per sector, so prediction intervals will be wide.
- Day-to-day variation: weather, sleep, traffic lights and crossings.
- GPS error on city streets, especially near tall buildings in Kendall Square.
- The external cohort differs from the subject in fitness, terrain and devices.

## 12. Deviations and amendments log

| Date | Change | Reason |
|---|---|---|
| | | |
