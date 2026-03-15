# Decision Making with Business Statistics

Applying statistical inference and probability theory to solve 4 independent real-world business problems — from sports injury analysis to pharmaceutical quality control.

---

## Problem Statement

Four companies across different industries needed data-driven answers to operational questions. This project demonstrates how classical statistics — probability, normal distribution, hypothesis testing, and ANOVA — can directly inform business decisions.

---

## Problems Solved

### Problem 1 — Football Injury Risk by Playing Position
**Business context:** A professional football team wants to understand whether certain playing positions are more injury-prone, to plan better training and rotation strategies.

| Question | Answer |
|----------|--------|
| Probability a random player is injured | **61.7%** |
| Probability player is Forward or Winger | **52.3%** |
| Probability player is Striker AND injured | **19.1%** |
| Given injured, probability they're a Striker | **31.0%** |

**Insight:** Strikers and forwards show disproportionately high injury exposure. Position-specific prevention programs are warranted.

---

### Problem 2 — Gunny Bag Breaking Strength (Cement Company)
**Business context:** A cement manufacturer needs to evaluate whether their packaging material meets operational strength standards. Breaking strength follows a Normal Distribution (μ=5, σ=1.5 kg/sq.cm).

| Question | Result |
|----------|--------|
| Bags with strength < 3.17 kg/sq.cm | **11.1%** |
| Bags with strength ≥ 3.6 kg/sq.cm | **82.4%** |
| Bags between 5 and 5.5 kg/sq.cm | **12.9%** |
| Bags outside acceptable range (3–7.5) | **16.1%** |

**Insight:** 16.1% of bags fall outside acceptable range — tighter QC during production is needed to reduce transportation losses.

---

### Problem 3 — Stone Hardness for Printing (Zingaro Company)
**Business context:** Zingaro Stone Printing requires stones to meet a minimum hardness of 150 to ensure print quality.

- **One-sample t-test** on unpolished stones → p-value ≈ 0.00004 → **Reject H₀** — unpolished stones do NOT meet the hardness threshold
- **Two-sample t-test** comparing polished vs unpolished → p-value ≈ 0.0016 → **Significant difference** — polished stones are harder

**Insight:** Polishing is mandatory before use. Unpolished stones should not be used directly for printing operations.

---

### Problem 4 — Dental Implant Hardness Analysis
**Business context:** A dental implant manufacturer wants to know whether the dentist performing the procedure or the method used significantly affects implant hardness — for two alloy types.

- **One-way ANOVA (Dentist effect):** p > 0.05 for both alloys → **No significant effect**
- **One-way ANOVA (Method effect):** p > 0.05 for both alloys → **No significant effect**
- **Two-way ANOVA with interaction:** No significant interaction for either alloy
- **Post-hoc Tukey HSD:** No significant pairwise differences

**Insight:** Implant hardness is stable and consistent regardless of dentist or method. The current process is robust — no changes needed.

---

## Statistical Methods Used

- Probability (classical and conditional)
- Normal Distribution & Z-scores
- One-sample t-test
- Two-sample t-test
- One-way ANOVA
- Two-way ANOVA with interaction
- Post-hoc Tukey HSD
- All tests at **5% significance level**

---

## Tech Stack

`Python` · `SciPy` · `Statsmodels` · `Pandas` · `NumPy` · `Matplotlib` · `Jupyter Notebook`

---

## Author

**Vishal Shaw** · Data Scientist  
[Portfolio](https://shaw-vishal.github.io) · [LinkedIn](https://linkedin.com/in/your-linkedin) · [Email](mailto:vishshaw6@gmail.com)
