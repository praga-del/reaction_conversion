# ⚗️ ReaKin — AI Reaction Kinetics Simulator

> **AI-assisted parameter estimation for chemical reaction engineering** — runs entirely in the browser, zero external dependencies.

![Chemical Engineering](https://img.shields.io/badge/Domain-Chemical%20Engineering-00d4ff?style=for-the-badge)
![AI Optimization](https://img.shields.io/badge/AI-Nelder--Mead%20Optimizer-7c3aed?style=for-the-badge)
![Zero Dependencies](https://img.shields.io/badge/Dependencies-Zero%20External-10b981?style=for-the-badge)
![Browser](https://img.shields.io/badge/Runs-In%20Browser-f59e0b?style=for-the-badge)

---

## 🔬 What is ReaKin?

**ReaKin** is a web-based reaction kinetics simulator that uses AI-based curve fitting and optimization to estimate reaction rate constants and Arrhenius parameters from experimental concentration–time data. It was built as a 3rd-year Chemical Engineering AI project.

### Core ChE Problem Solved
Given experimental C_A vs t data → estimate **k**, **n**, **E_a** → predict **X(t)** at any time.

---

## ⚙️ Features

| Feature | Description |
|---|---|
| **Reaction Orders** | 0th, 0.5th, 1st, 1.5th, 2nd order supported |
| **Synthetic Data** | Generate noisy C vs t profiles via RK4 integration |
| **Custom Data** | Paste your own experimental t, C_A data |
| **AI Optimizer** | Nelder-Mead simplex — gradient-free parameter estimation |
| **Arrhenius** | Compute k(T) = A·exp(−Ea/RT) at any temperature |
| **Statistics** | R², RMSE, residuals, half-life |
| **Conversion** | Predict X(t) at any time using estimated parameters |
| **Charts** | Real-time C_A vs t and X vs t plots |

---

## 📐 Governing Equations

```
Rate Law:          -r_A = k · C_A^n
Mole Balance:      dC_A/dt = -k · C_A^n   (batch reactor)
ODE Solver:        4th-order Runge-Kutta (RK4)
Arrhenius:         k(T) = A · exp(-Ea / RT),  R = 8.314 J/mol·K
Conversion:        X = (C_A0 - C_A) / C_A0
Objective:         SSE = Σ (C_exp - C_model)²  → minimised by AI
```

---

## 🤖 How the AI Optimizer Works

1. **Data Generation**: RK4 integrates the rate law to produce clean concentration profiles; Gaussian noise simulates experimental scatter.
2. **Objective Function**: Sum of squared errors (SSE) between experimental and model concentrations.
3. **Nelder-Mead Simplex**: A gradient-free optimizer iteratively reflects, expands, and contracts a simplex in k-space to minimize SSE — the same algorithm used in `scipy.optimize.minimize`.
4. **Arrhenius Mapping**: Once k is known at temperature T, E_a and A can be identified from multi-temperature experiments.

---

## 🚀 Deploy on GitHub Pages

```bash
# 1. Fork or clone this repo
git clone https://github.com/yourusername/reakin.git
cd reakin

# 2. The entire app is index.html — no build step needed!

# 3. Push to GitHub
git add .
git commit -m "Deploy ReaKin"
git push origin main

# 4. Go to Settings → Pages → Source: main branch / root
#    Your app will be live at:
#    https://yourusername.github.io/reakin/
```

---

## 📁 Project Structure

```
reakin/
├── index.html      ← Entire application (HTML + CSS + JS, self-contained)
└── README.md       ← This file
```

No `npm install`, no build tools, no external CDN calls. Pure browser tech.

---

## 📊 Example Use Cases

- **Lab data analysis**: Paste your batch reactor C vs t data and get k immediately
- **Reactor design**: Use predicted X(t) to find optimal residence time
- **Arrhenius study**: Input E_a and A to simulate how k changes with temperature
- **Teaching tool**: Demonstrate how noise affects parameter estimation

---

## 🎓 Built For

3rd Year B.Tech / B.E. Chemical Engineering — AI in ChE project

**Technologies used:** Vanilla JavaScript · HTML5 Canvas · CSS3 · RK4 ODE Solver · Nelder-Mead Optimizer · Arrhenius Equation

---

## 📄 License

MIT License — free to use, modify, and distribute.

---

*Built with ❤️ for Chemical Engineers who want to see AI do real engineering.*
