# Predator-Prey Population Dynamics — Lotka-Volterra Simulation

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/avinash-chauhan-oss/Lotka-Volterra-Simulation/blob/main/Predator_Prey_Dynamics_.ipynb)
[![Python 3.8+](https://img.shields.io/badge/Python-3.8+-blue.svg)](https://www.python.org/)
[![SciPy](https://img.shields.io/badge/Library-SciPy-8CAAE6.svg)](https://scipy.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Status](https://img.shields.io/badge/Status-Completed-success.svg)]()

Mathematical modelling and parameter fitting of the famous **Hudson Bay Lynx–Hare population data (1900–1920)** using the Lotka-Volterra system of differential equations.

---

![Fitted model and data](img/fit.png)

## Overview

The **Lotka-Volterra equations** are a nonlinear ODE system for a predator and its prey. This project fits them to 21 years of Hudson Bay hare and lynx data, and then studies the equilibrium and the closed orbits of the fitted model.

The data comes from the [Stan example models](https://github.com/stan-dev/example-models/tree/master/knitr/lotka-volterra).

---

## The Mathematics

The system of two coupled ODEs governing predator-prey dynamics:

$$\frac{dH}{dt} = \alpha H - \beta H L$$

$$\frac{dL}{dt} = \delta H L - \gamma L$$

| Parameter | Ecological Meaning | Fitted value |
|-----------|-------------------|-----------------|
| $\alpha$ | Hare birth rate | 0.481 per year |
| $\beta$ | Predation rate | 0.0248 |
| $\delta$ | Lynx growth from predation | 0.0275 |
| $\gamma$ | Lynx death rate | 0.926 per year |

**Equilibrium point:**
$$H^* = \frac{\gamma}{\delta}, \quad L^* = \frac{\alpha}{\beta}$$

---

## Methodology

1. **ODE integration** with `scipy.integrate.odeint`
2. **Parameter fitting** with `scipy.optimize.minimize` (Nelder-Mead), minimising the RMSE over both species. The two starting populations are fitted as well.
3. **Sensitivity** of the hare population to the predation rate
4. **Equilibrium and stability** from the eigenvalues of the Jacobian
5. **Phase portrait** of the fitted model with the data

---

## Results

- The RMSE falls from 5.26 thousand with hand-chosen parameters to **3.76 thousand** after fitting.
- The equilibrium is about 33.6 thousand hares and 19.4 thousand lynx.
- The eigenvalues there are purely imaginary, so the equilibrium is a neutrally stable centre. The period near it is about **9.4 years**, close to the roughly 10-year cycle seen in nature.
- The model is fitted and compared on the same 21 years, so this shows how well it describes the data, not how well it predicts new years.

![Phase portrait](img/phase_portrait.png)

---

## Tech Stack

`Python` · `NumPy` · `SciPy` · `Matplotlib`

---

## Repository Structure

```
Lotka-Volterra-Simulation/
├── Predator_Prey_Dynamics_.ipynb   # Full analysis notebook
├── img/                            # Fitted curves and phase portrait
├── preview.jpg                     # Preview image
├── LICENSE
└── README.md
```

---

## Quickstart

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/avinash-chauhan-oss/Lotka-Volterra-Simulation/blob/main/Predator_Prey_Dynamics_.ipynb)

---

## Author

**Avinash Chauhan** — BS-MS Mathematics, IISER Thiruvananthapuram
🌐 [Portfolio](https://avinash-chauhan-oss.github.io)
