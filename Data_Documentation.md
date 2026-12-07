# Data and knowledge-base documentation

**Project:** AI-Powered Personalized Nutrition, Exercise and Wellness Assistant (YBS437 Project 5, Piri Reis University)\
**Version:** final submission, 7 December 2026\
**Repository:** https://github.com/BatuhanA55/workout-planner

No real personal data and no external dataset are used. Every number in the project comes from one of two places: data the notebook generates itself (seeds 42 and 2026), or a table the team wrote by hand (the meal catalogue and the safety rules). Real-data validation is described in the final report (Section 4).

## 0. Overview

| # | Item | Type | Where | Size | Made by |
|---|---|---|---|---|---|
| 1 | Workout sessions | Synthetic data (generated, seed 42) | `data/synthetic_workout_sessions.csv` | 1,500 rows × 8 columns | Notebook, simulator formula |
| 2 | Meal catalogue | Hand-written knowledge base | `data/meal_catalogue.csv` | 50 rows × 31 columns | Team, from typical recipes |
| 3 | Simulated meal users | Synthetic data (generated, seed 2026) | Inside `Final_Project.ipynb` | 2,000 users | Notebook |
| 4 | Safety rules | Hand-written rule table | `index.html` and the notebook | 10 block rules, 6 warning rules | Team |
| 5 | Safety test cases | Hand-written tests | Inside `Final_Project.ipynb` | 46 cases | Team |

The page (`index.html`) contains the same catalogue, rules and model numbers, so it works without the CSV files. The CSV files are for inspection and for the notebook.

## 1. Workout sessions – `data/synthetic_workout_sessions.csv`

### 1.1 Data dictionary

| Column | Type | Unit / values | Meaning | Observed range |
|---|---|---|---|---|
| `age` | integer | years | Age of the person | 18–65 (mean 41) |
| `sex` | text | `male`, `female` | Sex used by the energy formulas | 49 % male, 51 % female |
| `weight_kg` | decimal | kg | Body weight | 40–113 (mean 69.4) |
| `workout_type` | text | `cardio`, `strength`, `hiit`, `yoga` | Kind of session | cardio 36 %, strength 29 %, HIIT 20 %, yoga 15 % |
| `fitness_level` | text | `beginner`, `intermediate`, `advanced` | Self-rated fitness | 42 %, 40 %, 18 % |
| `session_minutes` | integer | minutes | Length of the session | 15–90 (mean 53) |
| `avg_heart_rate` | decimal | beats per minute | Average heart rate (generated, not used by the final model) | 80–186 |
| `calories_burned` | decimal | kcal | **Target** the model predicts | 35–1,890 (mean 397) |

### 1.2 Generation notes

* 1,500 rows, seed 42.
* Sex 50/50; weight normal (men mean 78, women mean 62, SD 11 kg, clipped to 40–125); type cardio 35 %, strength 30 %, HIIT 20 %, yoga 15 %; fitness level beginner 40 %, intermediate 40 %, advanced 20 %; session length 15–90 min. The observed shares above differ slightly from these targets because the sample is finite.
* calories = MET × weight × hours × fitness multiplier (1.05 / 1.00 / 0.95) × log-normal noise (SD 0.10; HIIT 0.20). MET: cardio 7, strength 5, HIIT 10, yoga 3.
* Age has no effect on calories by design. Heart rate is generated but not used in the final model.
* Split: random 80/20 (1,200 training rows, 300 test rows).

### 1.3 Quality checks

* No missing values and no duplicate rows (checked on the shipped file: 0 and 0).
* No impossible rows (every value is inside the ranges above), so nothing was removed.
* The model is fitted on the 1,200 training rows and judged on the 300 test rows only.

### 1.4 Limits

* Values follow our own formula, so the model's accuracy shows that it learned the simulator, not that it works on real people.
* MET values were compared with the 2011 Compendium of Physical Activities: strength and yoga agree; the HIIT value may be high.
* Four workout types only; no running, cycling or sport-specific sessions.

## 2. Meal catalogue – `data/meal_catalogue.csv`

### 2.1 Data dictionary

| Column | Type | Meaning |
|---|---|---|
| `meal_id` | text | Code: `B` breakfast, `L` lunch, `S` snack, `D` dinner, plus a number (for example `B01`) |
| `name` | text | Meal name (English, with Turkish dishes such as menemen) |
| `slot` | text | `breakfast`, `lunch`, `snack`, `dinner` |
| `kcal` | integer | Energy of one standard portion |
| `protein_g`, `carb_g`, `fat_g` | integer | Grams per portion |
| `diet` | text | Strictest diet the meal fits: `omni`, `veg`, `vegan` |
| `contains_gluten`, `contains_lactose`, `contains_nuts`, `contains_egg` | 0 / 1 | Allergen flags |
| `tag_*` (19 columns) | 0 / 1 | Taste and type tags: turkish, mediterranean, international, egg, legume, poultry, fish, redmeat, dairy, nuts_seeds, grain, fruit, vegetable, hearty, light, spicy, sweet, warm, cold |

### 2.2 Content

* 50 meals: 14 breakfast, 12 lunch, 12 snack, 12 dinner.
* Energy per portion: breakfast 250–515 kcal, lunch 385–615, snack 105–220, dinner 450–685.
* Diet labels: 25 vegan, 15 vegetarian, 10 omnivore meals. (A vegan meal also fits vegetarian and omnivore users; the label is the strictest diet it satisfies.)

### 2.3 Generation notes

* Written by hand from typical recipes. kcal = 4 × protein + 4 × carbohydrate + 9 × fat, rounded to 5. The values are approximate, not laboratory data.
* Allergen labels are conservative: a meal is flagged if a typical recipe may contain the allergen.
* The same table is stored in `index.html` and inline in the notebook; a parity test shows the page and the notebook give identical results on 30 of 30 test profiles.

### 2.4 Quality checks

* Coverage test: of 48 combinations of 3 diets × 16 exclusion sets, none leaves a slot empty; 42 leave at least 3 meals per slot.
* Every tag used in the catalogue is one of the 19 listed tags (checked when the file is built).

### 2.5 Limits

* Only 50 meals; portion sizes and values are rounded.
* Labels (tags, diet, allergens) were assigned by the team, not by a dietitian or a food database.
* Not a complete allergen declaration: the page is educational and says so.

## 3. Simulated meal users (generated inside the notebook, seed 2026)

* 2,000 users: diet anything 60 % / vegetarian 25 % / vegan 15 %; exclusions gluten 12 %, lactose 15 %, nuts 8 %, egg 8 %.
* Hidden taste: small noise on all 19 tags, 3 loved tags +1.5, 2 disliked tags −1.5; hidden meal popularity N(0, 0.5); liking = tag affinities + popularity + noise 0.5; relevant = top 30 % of the user's compatible meals.
* The app sees only the loved tags (each stated with probability 0.8, sometimes plus one random extra tag). The first 1,000 users build the popularity baseline; the last 1,000 are the test users.
* Plan-quality users: synthetic body data (weight normal 78 / 62 kg, SD 11; height normal 177 / 164 cm) with random goals.
* Limit: the simulator decides what "relevant" means, so Precision@5 measures agreement with our own assumptions, not with real people's choices.

## 4. Knowledge base: formulas and safety rules

These are fixed rules written by the team. They are not learned from data and are not AI.

### 4.1 Energy target

* Resting need: Mifflin–St Jeor equation (sex, weight, height, age).
* Daily need = resting need × 1.2 + 0.5 × average planned workout burn per day.
* Goal adjustment: maintain 0, lose slowly −300, lose −500, gain +250 kcal.
* Floor: the target is never below 1,200 kcal (women) or 1,500 kcal (men). A custom target more than 500 kcal below the estimated need is refused.
* These constants are our conservative choices, not clinical rules.

### 4.2 Safety rules

| Rule | Kind | Condition |
|---|---|---|
| U1 | Block | Age under 18 |
| U2 | Block | Age over 65 |
| U3 | Block | Pregnancy or breastfeeding |
| U4 | Block | Diabetes |
| U5 | Block | Kidney disease |
| U6 | Block | History of an eating disorder |
| U7 | Block | BMI under 18.5 with a weight-loss goal |
| U8 | Block | BMI under 16 |
| U9 | Block | Own daily target below the floor |
| U10 | Block | Own daily target more than 500 kcal below the estimated need |
| W1 | Warn | Low blood sugar |
| W2 | Warn | Thyroid condition |
| W3 | Warn | Target raised to the floor |
| W4 | Warn | BMI 18.5–20 with a weight-loss goal |
| W5 | Warn | BMI 30 or above with a weight-gain goal |
| W6 | Warn | Own daily target more than 1,000 kcal above the estimated need |

## 5. Safety test cases

46 hand-written cases (25 must block, 7 must warn, 14 must pass) inside the notebook. Expected outcomes were written from the rule table above. Three expected answers were found wrong by hand-checking and corrected; the final result is 46 of 46 as written.

## 6. Reproducing everything

1. Open `Final_Project.ipynb` in Google Colab and choose Runtime → Run all.
2. The notebook needs no input files and no network. It generates the workout data (seed 42) and the simulated meal users (seed 2026), fits the models, runs the baselines and the evaluation, and prints the headline numbers at the end.
3. The CSV files in `data/` are the same data the notebook produces, saved for inspection.
4. `index.html` runs by itself in any browser; the parity test in the notebook compares its results with the notebook's.

## 7. Privacy and ethics

* No accounts, cookies, analytics or network requests. Profile inputs stay in the page and disappear when it is closed.
* No real person's data is in any file. Ages and body values in the data are random draws.
* Health inputs (pregnancy, diabetes and so on) are used only to block or warn, and are never stored or sent.
* A real service would need consent, retention rules and a KVKK / GDPR review.

## 8. Sources and licence

* No external dataset was downloaded. The only outside reference is the 2011 Compendium of Physical Activities (MET values), used for a plausibility check of the simulator, not as a data source.
* Data and code were produced by the team for this course project, with Claude (Anthropic) used as an assistant as declared in Section 13 of the final report.
