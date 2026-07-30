# 2026-world-cup-mvp-analysis
# ⚽ Quantifying the Snub: Why Kylian Mbappé Deserved the 2026 World Cup Golden Ball

[![Tableau Dashboard](https://img.shields.io/badge/Tableau-Interactive_Dashboard-orange?style=for-the-badge&logo=tableau)]https://public.tableau.com/app/profile/nathan.eppelman/viz/2026FIFAWORLDCUPMVPInteractiveDashboard/InteractiveDashboard
[![Python](https://img.shields.io/badge/Python-Pandas-blue?style=for-the-badge&logo=python)](notebooks_2026%20WC%20MVP.ipynb)

## 📌 Executive Summary
While Spain's Rodri was awarded the official FIFA Golden Ball for the 2026 World Cup, objective performance models tell a different story. This project constructs a weighted **Composite MVP Index** evaluating top tournament candidates across offensive, playmaking, and defensive contributions to test whether narrative voting aligned with empirical impact.

* **Key Finding:** Data-driven evaluation confirms **Kylian Mbappé** was the clear tournament MVP (**58.9 MVP Score**), outscoring official Golden Ball winner Rodri (**40.6 MVP Score**) by over 45%. Mbappé's historic offensive production (10 goals, 4 assists) created a performance ceiling that defensive and passing volume alone could not bridge.
* **Interactive Visuals:** [View the Full Interactive Tableau Dashboard Here]https://public.tableau.com/app/profile/nathan.eppelman/viz/2026FIFAWORLDCUPMVPInteractiveDashboard/InteractiveDashboard

---

## 🎯 Business Task & Problem Statement
* **The Problem:** Subjective awards like the FIFA Golden Ball often lean heavily on team outcomes (e.g., winning the final) rather than individual empirical value. 
* **The Solution:** Develop a normalized, multi-variable performance index in Python (`pandas`) to evaluate player impact objectively, using Tableau to visualize where official award decisions diverge from data-backed performance.

---

## 🛠️ Data Pipeline & Methodology

### 1. Data Normalization & Cleaning
* Raw performance stats for 10 key tournament players were collected and structured in Python.
* Metrics were normalized per 90 minutes to ensure fair evaluations across varying playing times and tournament runs.

### 2. The Empirical MVP Score Formula
To test true holistic value without narrative bias, the composite model weights attacking output, playmaking, ball progression, and defensive work rate:

$$\text{MVP Score} = (\text{Goals} \times 3.0) + (\text{Assists} \times 2.0) + (\text{Dribbles} \times 0.5) + (\text{Defensive Actions} \times 0.8) + \left(\frac{\text{Passes Completed}}{50}\right)$$

---

## 📊 Key Insights & Visual Findings

1. **The Golden Ball Divergence:** Mbappé dominated the overall rankings, generating $38.0$ points from direct goal contributions alone—nearly matching Rodri's entire multi-category score ($40.6$).
2. **Value Matrix Quadrant:** Scatter plot analysis mapping Goals against Passes Completed isolates Mbappé in the high-leverage "Match Winner" quadrant, proving that high-volume central passing cannot offset elite final-third conversion.

---

## 📂 Repository Structure

* [`notebooks_2026 WC MVP.ipynb`](notebooks_2026%20WC%20MVP.ipynb) — Python notebook containing data cleaning, per-90 transformations, and MVP calculation logic.
* [`notebooks_world_cup_2026_mvp_dataset.csv`](notebooks_world_cup_2026_mvp_dataset.csv) — Clean dataset backing the Tableau analysis.

---

## 👤 Author
**Nathan Eppelman**
* **Tableau Public:** [My Tableau Profile]https://public.tableau.com/app/profile/nathan.eppelman/vizzes
* **LinkedIn:** [My LinkedIn Profile]https://www.linkedin.com/in/nathan-eppelman-729375353/
feedback from Larry: 
