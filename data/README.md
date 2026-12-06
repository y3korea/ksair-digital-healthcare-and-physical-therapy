# Input data for *Digital Healthcare and Physical Therapy*

**All files in this folder are simulated. They contain no real patient, staff or athlete data.**

Each chapter notebook generates these data itself from a fixed random seed (`SEED = 2026`), so the notebooks do not need this folder to run. The files are provided so that you can open the same data in Excel, R, SPSS, jamovi or another tool, check a result by hand, or reuse the data in class. Each file was written by running the notebook from top to bottom and saving the data at the point where it is created, before any analysis. Some numbers are rounded to 2-4 decimals, so a re-analysis of the CSV can differ from the book in the last decimal place.

Load a file in Python:

```python
import pandas as pd
url = "https://raw.githubusercontent.com/y3korea/ksair-digital-healthcare-and-physical-therapy/main/data/ch02_tka_telerehab_noninferiority.csv"
df = pd.read_csv(url)
```

## Files

| File | Rows x columns | Description |
|---|---|---|
| `ch01_decision_matrix_ratings.csv` | 6 x 6 | Example panel ratings (1-5) of four digital tools on six criteria, with criterion weights. Replace with your own panel ratings. |
| `ch02_tka_telerehab_noninferiority.csv` | 130 x 4 | 130 patients after TKA: arm (telerehab vs in-person), baseline KOOS function and 8-week change. |
| `ch03_true_step_times.csv` | 54 x 2 | True heel-strike times (s) for the 30-s walk, used to check the step-detection algorithm. |
| `ch03_trunk_accelerometer_30s.csv` | 3,000 x 2 | 30 s of vertical trunk acceleration (g) sampled at 100 Hz during walking. |
| `ch04_exercise_app_logs.csv` | 1,870 x 5 | Weekly session logs for 300 users of a home-exercise programme (a row exists only in weeks with use). |
| `ch04_users.csv` | 300 x 3 | One row per user: group and cohort start week (needed to compute retention denominators). |
| `ch05_pose_keypoints_squat.csv` | 600 x 8 | Hip, knee and ankle keypoints (pixels, with 3-px detector jitter) at 30 fps for five squats, plus the true knee flexion angle. |
| `ch06_fmaue_test_retest.csv` | 40 x 3 | FMA-UE measured twice one week apart in 40 stable patients (ICC, SEM, MDC). |
| `ch06_vr_upper_limb_trial.csv` | 120 x 5 | 120 stroke patients, conventional vs VR + conventional: baseline, post and change in FMA-UE (0-66). |
| `ch07_cost_qaly.csv` | 300 x 3 | Per-patient cost and QALY for 150 patients per arm (bootstrap cost-effectiveness analysis). |
| `ch07_pain_longitudinal.csv` | 600 x 4 | Pain (0-10) at weeks 0, 2, 4, 8, 12 for 120 patients, digital programme vs usual physiotherapy (long format, mixed model). |
| `ch08_dose_response.csv` | 90 x 5 | 90 stroke patients: therapy minutes, baseline score, gain and adherence (%) for the dose-response analysis. |
| `ch08_use_ratio_daily.csv` | 112 x 3 | Daily paretic/non-paretic wrist use ratio over 8 weeks for two example patients. |
| `ch09_hr_session.csv` | 480 x 3 | Heart rate sampled every 5 s during a 40-min cardiac rehabilitation session (planned profile and measured HR). |
| `ch09_tug_falls.csv` | 400 x 3 | 400 older adults: Timed Up and Go time (s) and faller status. |
| `ch10_competency_survey_items.csv` | 350 x 12 | 12-item digital competency survey, 350 respondents (continuous item scores) for exploratory factor analysis. |
| `ch10_population_reid.csv` | 2,000 x 4 | 2,000 rehabilitation patients with quasi-identifiers (age, sex, city, diagnosis) for re-identification risk. |
| `ch11_epro_weekly_pain.csv` | 3,200 x 7 | Weekly ePRO pain for 200 patients x 16 weeks: true pain, completion flag, observed pain (blank = not completed), flare week (-1 = none), age. |
| `ch11_lbp_disability_grc.csv` | 300 x 5 | 300 patients with low back pain: disability at baseline and 12 weeks, improvement and global rating of change (-3 to +3). |
| `ch12_ai_programme_rubric.csv` | 40 x 9 | 40 AI-generated home programmes audited against 8 rubric items (1 = item met). |
| `ch12_rater_scores.csv` | 70 x 4 | Accuracy ratings (1-5) of 70 AI answers by two physical therapists, with the simulated true quality. |
| `ch13_return_to_sport.csv` | 106 x 7 | 106 athletes: quadriceps and three hop-test limb symmetry indices, months to return, reinjury. |
| `ch13_session_rpe_load.csv` | 8,400 x 3 | Daily session-RPE load (AU) for 60 athletes over 140 days (long format). |
| `ch13_weekly_loads_coupling.csv` | 2,000 x 4 | 2,000 sets of four independent weekly loads (week 4 = acute) used to show mathematical coupling in the ACWR. |
| `ch14_hip_fracture_development.csv` | 600 x 7 | Development cohort (n = 600) after hip fracture: predictors and walking at 3 months (walk_3m). |
| `ch14_hip_fracture_external.csv` | 5,000 x 7 | External validation cohort (n = 5,000) generated from the same model. |

## Columns

- `ch01_decision_matrix_ratings.csv`: `Criterion`, `Tele-video platform`, `IMU sensor kit`, `Pose-estimation app`, `VR system`, `Weight`
- `ch02_tka_telerehab_noninferiority.csv`: `arm`, `baseline`, `change`, `patient_id`
- `ch03_true_step_times.csv`: `step`, `time_s`
- `ch03_trunk_accelerometer_30s.csv`: `time_s`, `acc_g`
- `ch04_exercise_app_logs.csv`: `user`, `group`, `cohort`, `week_since_start`, `sessions`
- `ch04_users.csv`: `user`, `group`, `cohort_start_week`
- `ch05_pose_keypoints_squat.csv`: `time_s`, `hip_x`, `hip_y`, `knee_x`, `knee_y`, `ankle_x`, `ankle_y`, `true_knee_flexion_deg`
- `ch06_fmaue_test_retest.csv`: `patient_id`, `test1`, `test2`
- `ch06_vr_upper_limb_trial.csv`: `group`, `base`, `post`, `change`, `patient_id`
- `ch07_cost_qaly.csv`: `group`, `cost`, `qaly`
- `ch07_pain_longitudinal.csv`: `id`, `group`, `week`, `pain`
- `ch08_dose_response.csv`: `minutes`, `base`, `gain`, `adherence`, `patient_id`
- `ch08_use_ratio_daily.csv`: `patient`, `day`, `use_ratio`
- `ch09_hr_session.csv`: `time_min`, `planned_hr`, `hr_bpm`
- `ch09_tug_falls.csv`: `patient_id`, `faller`, `tug_s`
- `ch10_competency_survey_items.csv`: `Item1`, `Item2`, `Item3`, `Item4`, `Item5`, `Item6`, `Item7`, `Item8`, `Item9`, `Item10`, `Item11`, `Item12`
- `ch10_population_reid.csv`: `age`, `sex`, `city`, `dx`
- `ch11_epro_weekly_pain.csv`: `patient_id`, `week`, `pain_true`, `completed`, `pain_observed`, `flare_week`, `age`
- `ch11_lbp_disability_grc.csv`: `base`, `follow`, `improve`, `grc`, `patient_id`
- `ch12_ai_programme_rubric.csv`: `Exercise type matches the condition`, `Dose specified (sets, reps, frequency)`, `Progression rule given`, `Pain-monitoring rule given`, `Red flags / when to stop`, `Contraindications checked (e.g. recent surgery)`, `Patient goals incorporated`, `Advice consistent with guidelines`, `programme_id`
- `ch12_rater_scores.csv`: `answer_id`, `true_quality`, `rater1`, `rater2`
- `ch13_return_to_sport.csv`: `athlete_id`, `quad_lsi`, `hop1_lsi`, `hop2_lsi`, `hop3_lsi`, `months_to_rts`, `reinjury`
- `ch13_session_rpe_load.csv`: `athlete_id`, `day`, `load_au`
- `ch13_weekly_loads_coupling.csv`: `week1`, `week2`, `week3`, `week4_acute`
- `ch14_hip_fracture_development.csv`: `age`, `prewalk`, `cognitive_impairment`, `gait_speed`, `grip`, `female`, `walk_3m`
- `ch14_hip_fracture_external.csv`: `age`, `prewalk`, `cognitive_impairment`, `gait_speed`, `grip`, `female`, `walk_3m`

Licence: same as the repository. If you use these data, cite the book (see `CITATION.cff`).
