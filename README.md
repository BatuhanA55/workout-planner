# AI-Powered Personalized Nutrition, Exercise and Wellness Assistant

YBS437 Introduction to AI – Project 5 – Final submission
Team: Batuhan Algan, İpek Kayar, Mina Özgül, Teoman Çelik

An educational web page with two halves that share one profile:

* **Workouts** – predicts the calories of each planned session (linear regression) and picks the session lengths so the week matches a calorie goal; re-plans after Done / Skip.
* **Meals** – builds a 7-day meal plan sized to a daily energy target, ranks meals by taste similarity (content-based recommender), explains each meal, learns from 👍 / 👎, and refuses unsafe requests (fixed safety rules).

It is not medical advice. No real personal data is used; no data leaves the browser.

## Run it (nothing to install)

1. **Online:** https://batuhana55.github.io/workout-planner/
2. **Locally:** download `index.html` and double-click it. It is one self-contained file and needs no internet.
3. **Your own copy online:** create a GitHub repository, upload `index.html`, then Settings → Pages → Deploy from branch → `main` / root.

## Re-run the evaluation (Google Colab)

1. Upload `Final_Project.ipynb` to Colab (or open the link in the report).
2. Runtime → Run all. It needs no files and no network; it generates all data itself (seeds 42 and 2026) and takes about a minute.
3. The last cell prints the headline numbers used in the report.

## Repository contents

| Path | What it is |
|---|---|
| `index.html` | The whole application (page, model numbers, meal catalogue, planner, safety rules) |
| `Final_Project.ipynb` | All data generation, models, baselines, evaluation, error analysis, JS-parity proof |
| `data/synthetic_workout_sessions.csv` | 1,500 synthetic workout sessions (seed 42) |
| `data/meal_catalogue.csv` | The 50-meal catalogue (hand-made, approximate values) |
| `docs/Final_Report.pdf`, `.docx` | Final report |
| `Data_Documentation.md` | How every dataset was made, limits, privacy |
| `Demo_Backup_Video.mp4` | Recorded demonstration (about 2 min) |

## Main results (synthetic data)

Calorie predictor MAE 40 kcal (baselines 147 / 156) · weekly plan miss 87 kcal (old rule 315) · meal Precision@5 0.68 (stronger baseline 0.53) · days within 5 % of calorie target 99.8 % (generic template 14.8 %) · 0 diet/exclusion violations · 46 of 46 safety test cases as expected. See the report for what these numbers do and do not show.
