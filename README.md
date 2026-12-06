# Green Plate

A single-file lacto-vegetarian fitness, calorie deficit, and macro tracker (`index.html`) with local persistence and optional Google Drive sync.

## Features
- **Calorie Deficit & Goal Tracking**: Mifflin-St Jeor BMR/TDEE, deficit pace selector (`-300` / `-500` / `-750` kcal/day), `-10 kg` weight-loss progress bar, weight trend chart, and live daily deficit coach.
- **Evidence-Based Macro Targets**: Calculates daily Protein (g), Carbs (g), Fat (g), and Fiber (g) targets and tracks remaining grams per day.
- **2-Meal & Daily Staples Workflow**: Built for 2-meal/day schedules (standard breakfast + variable dinner) or 4-meal schedules, with 1-tap standard breakfast logging and reusable meal templates.
- **Photo Scan & Barcode Lookup**:
  - **Label / Meal Photo Scan**: Uses your own Gemini API key (saved only in browser `localStorage`) to extract calories and macros from nutrition labels or meal photos.
  - **Open Food Facts Lookup**: Search packaged brands or barcodes with no API key required.
- **Exercise & Incline Cardio Estimator**: Natural-language parser (`"treadmill 35 min 10% incline 3.2 mph"`, `"weights 45m"`, `"watch 380 kcal"`) and detailed builder using ACSM incline equations and Compendium METs.
- **Google Drive Sync**: Optional client-side sync to `greenplate-data.json` via Google Identity Services.
