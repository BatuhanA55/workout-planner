# Data documentation

No real personal data is used. Everything is synthetic or written by the team. Real-data validation is described in the report (Section 4).

## 1. Workout sessions – `data/synthetic_workout_sessions.csv`
* 1,500 rows, seed 42; columns: age, sex, weight_kg, workout_type, fitness_level, session_minutes, avg_heart_rate, calories_burned.
* Generation: sex 50/50; weight normal (men 78, women 62, SD 11 kg, clipped 40–125); type cardio 35 %, strength 30 %, HIIT 20 %, yoga 15 %; fitness level beginner 40 %, intermediate 40 %, advanced 20 %; session length 15–90 min.
* calories = MET × weight × hours × fitness multiplier (1.05 / 1.00 / 0.95) × log-normal noise (SD 0.10; HIIT 0.20). MET: cardio 7, strength 5, HIIT 10, yoga 3. Age has no effect by design; heart rate is generated but not used in the final model.
* Split: random 80/20 (1,200 train, 300 test). No missing, duplicate or impossible rows, so nothing was removed.
* Limits: values follow our own formula, so model accuracy shows it learned the simulator. MET values were compared with the 2011 Compendium of Physical Activities (strength and yoga agree; HIIT may be high).

## 2. Meal catalogue – `data/meal_catalogue.csv`
* 50 meals: 14 breakfast, 12 lunch, 12 snack, 12 dinner. Columns: id, name, slot, kcal, protein_g, carb_g, fat_g, diet (omni / veg / vegan), four allergen flags (gluten, lactose, nuts, egg), 19 tags.
* Written by hand from typical recipes; kcal = 4 × protein + 4 × carbohydrate + 9 × fat, rounded to 5. Approximate, not laboratory data. Allergen labels are conservative (marked if a typical recipe may contain it).
* Coverage test: of 48 combinations of 3 diets × 16 exclusion sets, none leaves a slot empty; 42 leave at least 3 meals per slot.

## 3. Simulated meal users (generated inside the notebook, seed 2026)
* 2,000 users: diet anything 60 % / vegetarian 25 % / vegan 15 %; exclusions gluten 12 %, lactose 15 %, nuts 8 %, egg 8 %.
* Hidden taste: small noise on all 19 tags, 3 loved tags +1.5, 2 disliked −1.5; hidden meal popularity N(0, 0.5); liking = tag affinities + popularity + noise 0.5; relevant = top 30 % of compatible meals.
* The app sees only the loved tags (each stated with probability 0.8, sometimes plus one random extra). First 1,000 users build the popularity baseline; last 1,000 are test users.
* Plan-quality users: synthetic body data (weight normal 78 / 62 kg, SD 11; height normal 177 / 164 cm) with random goals.

## 4. Safety test cases
46 hand-written cases (25 must block, 7 must warn, 14 must pass) inside the notebook, with expected outcomes written from the rule table.

## 5. Privacy
No accounts, cookies, analytics or network requests. Profile inputs stay in the page and disappear when it is closed. A real service would need consent, retention rules and a KVKK / GDPR review.
