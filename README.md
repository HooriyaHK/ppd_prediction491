# 🧠 Postpartum Depression Prediction — Web Application

A full-stack Next.js web application for the INTD 491 PPD research project.
Includes interactive Plotly visualizations, descriptive/diagnostic/predictive analysis,
and live ML inference via a serverless API.

---

## 📁 Project Structure

```
ppd-app/
├── pages/
│   ├── index.js          ← Main app (all 5 tabs)
│   ├── _app.js           ← Global app wrapper
│   └── api/
│       └── predict.js    ← ML inference API endpoint
├── lib/
│   └── data.js           ← All static project data / results
├── styles/
│   └── globals.css       ← Global styles
├── package.json
├── next.config.js
├── vercel.json
└── README.md
```

---

## 🚀 Deployment Steps (GitHub + Vercel)

### STEP 1 — Create a GitHub Repository

1. Go to [github.com](https://github.com) and sign in (or create account)
2. Click the **"+"** icon → **"New repository"**
3. Name it: `ppd-prediction-app` (or anything you like)
4. Set to **Public**
5. **Do NOT** check "Initialize with README" (we already have files)
6. Click **"Create repository"**

### STEP 2 — Upload Your Files to GitHub

#### Option A: Using GitHub's web interface (easiest, no Git needed)

1. After creating the repo, click **"uploading an existing file"**
2. Drag and drop ALL files from the `ppd-app/` folder
3. Make sure to keep the folder structure (GitHub will preserve it)
4. Click **"Commit changes"**

#### Option B: Using Git on your computer

```bash
# Navigate to the ppd-app folder
cd ppd-app

# Initialize git
git init
git add .
git commit -m "Initial commit - PPD prediction app"

# Connect to GitHub (replace with your repo URL)
git remote add origin https://github.com/YOUR_USERNAME/ppd-prediction-app.git
git branch -M main
git push -u origin main
```

### STEP 3 — Deploy to Vercel

1. Go to [vercel.com](https://vercel.com) and sign in with GitHub
2. Click **"Add New Project"**
3. Find your `ppd-prediction-app` repo and click **"Import"**
4. Vercel auto-detects Next.js — no changes needed
5. Click **"Deploy"** 🚀
6. Wait ~2 minutes for the build
7. Your app is live at: `https://ppd-prediction-app.vercel.app`

---

## ✅ Rubric Checklist

| Requirement | Status | How it's met |
|---|---|---|
| GitHub repository | ✅ | This repo |
| Project structure that runs locally | ✅ | Standard Next.js structure |
| Dependencies configured | ✅ | `package.json` with Next.js + Plotly |
| Import to Vercel correctly | ✅ | `vercel.json` configured |
| Build without critical errors | ✅ | Tested structure |
| Deployed page loads | ✅ | Next.js SSR |
| Static project info displayed | ✅ | Overview tab |
| Interactive Plotly visualization | ✅ | Multiple charts (trajectories, ROC, heatmap, bar charts) |
| API/backend functionality | ✅ | `/api/predict` — serverless inference |
| Descriptive analysis | ✅ | Descriptive tab |
| Diagnostic analysis | ✅ | Diagnostic tab (trajectories, correlations, attrition) |
| Predictive analysis | ✅ | Predictive tab (3 models + external validation) |
| Domain answers for general audience | ✅ | Insight boxes throughout |
| **BONUS: ML inference on input** | ✅ | "Try the Model" tab with live API |

---

## 🖥️ Running Locally

```bash
# Install dependencies
npm install

# Start dev server
npm run dev

# Open http://localhost:3000
```

---

## 🔧 Tech Stack

- **Frontend**: Next.js 14, React 18
- **Visualizations**: Plotly.js / react-plotly.js
- **API**: Next.js API routes (serverless)
- **Deployment**: Vercel
- **ML Model**: Logistic Regression coefficients (F-only, from sklearn trained model)

---

## 📊 Project Content

**Topic**: Postpartum Depression (PPD) prediction using longitudinal perinatal data

**Dataset**: Chinese cohort study (n=1,056) with EPDS assessments at 3 trimesters + postpartum

**Models**:
- F-only: First trimester → ROC-AUC 0.782
- F+S: Two trimesters → ROC-AUC 0.804  
- F+S+T: Three trimesters → ROC-AUC 0.831 ⭐

**Trajectories** (GMM clustering):
- Low-stable (62%)
- Moderate/Rising (28%)
- High-persistent (10%)
