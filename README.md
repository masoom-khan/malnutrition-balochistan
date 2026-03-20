# Malnutrition in Balochistan — District-Level Analysis

Balochistan has some of the worst child malnutrition indicators in South Asia, and the data is usually fragmented across districts and programme databases. I put this analysis together while supporting WFP nutrition programmes at Azat Foundation — the goal was to build a consolidated district-level picture that programme teams could use for targeting decisions.

---

## What this covers

- SAM (Severe Acute Malnutrition) and MAM (Moderate Acute Malnutrition) prevalence by district
- MUAC distribution and classification against WHO thresholds
- Malnutrition rates by age group and gender
- Programme coverage gaps — who's being reached, who isn't

## Data

Synthetic dataset modelled on Pakistan MICS 2019-20 survey structure (4,200+ child records across 26 districts). Real programme data is confidential — the methodology here is identical to the real analysis.

> The WHO emergency threshold for SAM is 2%. Most districts in this dataset are above it.

## Tools

Python, Pandas, Matplotlib, Seaborn

## How to run

```bash
git clone https://github.com/masoom-khan/malnutrition-balochistan.git
cd malnutrition-balochistan
pip install -r requirements.txt
jupyter notebook malnutrition_analysis.ipynb
```

## Key findings

- Overall SAM prevalence: ~6.8% (well above 2% emergency threshold)
- Highest burden districts concentrated in central and northern Balochistan
- Coverage gap: roughly 38% of SAM children not enrolled in any nutrition programme
- SAM rate in poorest wealth quintile is 3x higher than in middle quintile

---

**Muhammad Masoom Khan** — Data Analyst | MSF Holland  
[Portfolio](https://masoom-khan.github.io) · [LinkedIn](https://www.linkedin.com/in/muhammadmasoomkhan/)