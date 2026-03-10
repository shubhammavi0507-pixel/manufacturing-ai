# AI Manufacturing Intelligence — Optimization Engine

> Hackathon Round 2 Prototype · Track B: Multi-Objective Optimization Engine

Interactive prototype of an AI-driven manufacturing optimization system using NSGA-II Pareto optimization, Golden Signature management, and human-in-the-loop control.

## 🚀 Deploy on Vercel

1. Push this repo to GitHub
2. Go to [vercel.com/new](https://vercel.com/new)
3. Import your GitHub repo → Framework: **Other** (Static) → **Deploy** ✅

Or via CLI:
```bash
npm i -g vercel && vercel
```

## 💻 Run Locally

```bash
open index.html
# or
python3 -m http.server 3000
```

## 📦 Features

- **Overview Dashboard** — live metrics, pipeline animation, ROI table, alerts
- **NSGA-II Optimizer** — adjust weights & parameters, run Pareto optimization, accept/reject/reprioritize recommendations
- **Golden Signature Library** — 6 pre-built optimal parameter sets, click to inspect & apply
- **Batch Monitor** — 20-batch history with trend charts
- **Analytics** — accuracy trends, radar comparison, risk register

## ⚙️ Tech Stack

- Pure HTML + CSS + JavaScript (zero install)
- Chart.js 4.4
- Vercel Static hosting

## 🎯 Why Track B (Optimization Engine)?

More demonstrable than Track A — Pareto fronts, Golden Signatures, and human-in-the-loop controls map directly to an interactive UI prototype without requiring real training data.
