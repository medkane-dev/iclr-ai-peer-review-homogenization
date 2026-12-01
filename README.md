# 02 | AI Peer-Review Homogenization & Diagnostic Attenuation Benchmark

## Research Question
How does widespread LLM assistance in scientific peer review alter the lexical structure, within-paper diagnostic signal, and predictive transportability of reviewer evaluations?

## Dataset & Scope
- **Corpus:** Over `150,000` peer reviews nested inside `38,214` ICLR conference submissions spanning `2020–2026` (pre-ChatGPT baseline through post-ChatGPT cohorts).
- **Identification Strategy:** Within-paper fixed effects + reviewer confidence-category fixed effects + paper-clustered standard errors + multiplicity correction across `12` diagnostic-profile tests.
- **Validation & Confounding Checks:** Held-out `2022` pre-ChatGPT baseline false-positive rate (`0.86%`) and geographic invariance test comparing US/EU vs. East Asian cohorts (`p = 0.866`, no statistically detectable regional artifact).

## Key Quantitative Findings

| Dimension | Pre-ChatGPT Baseline (2020–2022) | Post-ChatGPT Era (2024–2026) | Change / Diagnostic |
| :--- | :---: | :---: | :--- |
| **AI Lexical Marker Intensity** | `0.98 – 1.06` / 1,000 words | `2.09 – 2.36` / 1,000 words | **~2.2x surge** in template-like phrasing |
| **High-Shift Review Cohort Share** | `0.00% – 0.86%` (`0.86%` held-out 2022) | `15.50% – 19.71%` | Rapid post-2023 diffusion |
| **Text-to-Rating Predictive `R²`** | `0.4002` | `0.2724` (Low-Shift) / `0.2381` (High-Shift) | **`-31.9%` to `-40.5%`** loss of predictive transportability |
| **Geographic Confounding (US/EU vs. East Asia)** | — | `p = 0.866` | Statistically indistinguishable across regions |

## Visualizations

### 1. Longitudinal Lexical Marker Intensity & High-Shift Cohort Diffusion
![ICLR Lexical Shift and Cohort Share](charts/01_lexical_shift_cohort.png)

### 2. Declining Text-to-Rating Predictive Transportability (`R²`)
![ICLR Predictive Transportability](charts/02_predictive_transportability.png)

## Three Core Empirical Mechanisms
1. **Diagnostic-Profile Category-Composition Homogenization:** Post-ChatGPT reviews converge on uniform evaluative templates across otherwise distinct papers.
2. **Within-Paper Diagnostic Attenuation:** Comparing reviewers evaluating the *exact same manuscript* (paper FE + confidence FE), high-shift reviews flatten discriminative criticism across 12 multiplicity-corrected tests.
3. **Declining Predictive Transportability:** Text-to-rating models trained on pre-ChatGPT evaluative prose lose over `40%` of explanatory variance (`R² = 0.4002 → 0.2381`) when applied to high-shift post-ChatGPT reviews.
