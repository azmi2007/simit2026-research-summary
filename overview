# From Neutrality to Relief: Assessing Generative AI Chatbot Interactions for Youth Well-Being and SDG 3

- **Authors:** M. Azmi¹, Vito Hafizh Cahaya Putra¹\*
- **Affiliation:** ¹Department of Computer Science, Satu University, Bandung, Indonesia
- **Corresponding Author:** `vito.putra@univ.satu.ac.id`
- **Venue:** The 4th International Student Symposium in Turkiye (SIMIT), 2026
- **Keywords:** Generative AI chatbots; human-computer interaction (HCI); youth mental health; SDG 3

## Abstract

This study examines whether generative AI chatbot interactions foster genuine emotional relief or engender subtle psychological risks among youth aged 18–30 in Indonesia in relation to Sustainable Development Goal (SDG) Target 3.4. Adopting a convergent parallel mixed-methods design with 67 validated participants, quantitative human-computer interaction (HCI) parameters—User Engagement (`UE`) and Conversational Responsiveness (`CR`)—were evaluated as predictors of Psychological Well-Being (`PWB`) via ordinary least squares (OLS) multiple linear regression in RStudio, triangulated with NVivo 14 thematic analysis of qualitative narratives. Inferential results show that `CR` is a highly significant positive predictor of well-being (`B = 0.8363, p < 0.001`), whereas `UE` yields a positive but marginally non-significant association (`B = 0.2490, p = 0.0587`). Qualitative triangulation reveals a dual pattern: generative AI offers immediate, stigma-free emotional relief while posing latent risks of parasocial over-reliance and diminished real-world social seeking behaviors.

## OLS Regression Results (Table 1)

Model: $Y_i = \beta_0 + \beta_1 \mathrm{UE}_i + \beta_2 \mathrm{CR}_i + \epsilon_i$

| Predictor Variable | Unstandardized Coefficient (B) | Standard Error (SE) | t-value | p-value | VIF |
| :--- | :---: | :---: | :---: | :---: | :---: |
| Constant (Intercept) | -0.2973 | 0.5122 | -0.580 | 0.5636 | - |
| User Engagement (`UE`) | 0.2490 | 0.1293 | 1.925 | 0.0587 | 1.737 |
| Conversational Responsiveness (`CR`) | 0.8363 | 0.1463 | 5.715 | < 0.001\*\*\* | 1.737 |

- Multiple $R^2$ = `0.5791`; Adjusted $R^2$ = `0.5660`; $F(2, 64) = 44.03, p < 0.001$; Cohen's $f^2 \approx 1.38$
- `CR`: 95% CI `[0.544, 1.129]`, unique $f^2 \approx 0.51$, partial $R^2 \approx 0.34$
- `UE`: 95% CI `[-0.009, 0.507]`, unique $f^2 \approx 0.06$
- Residual normality (Shapiro-Wilk): $W = 0.913, p < 0.001$
- Multicollinearity: `VIF = 1.737` (tolerance $\approx 0.576$, threshold `< 5.0`)
- Homoscedasticity (Breusch-Pagan): `BP = 6.06, df = 2, p = 0.048`

## Repository Structure

```text
data/
  README_data.md             # Privacy policy for original data & synthetic sample note
  synthetic_sample.csv       # Synthetic dummy dataset (n = 67) for script testing
scripts/
  01_regression_analysis.R   # Cleaning, reliability, diagnostics, OLS regression, & Cohen's f^2
docs/
  codebook.md                # Variable definitions (UE, CR, PWB) & 5-point Likert scale
.gitignore                   # Prevents raw/private data and local artifacts from being tracked
LICENSE                      # MIT License
CITATION.cff                 # Paper citation metadata
README.md
```

## Software & Required R Packages

- **R / RStudio version:** `v4.x` (qualitative thematic analysis performed in NVivo 14)
- **Required R packages:**
  - `readr`
  - `dplyr`
  - `psych`
  - `car`
  - `lmtest`

Install the required packages in R:

```r
install.packages(c("readr", "dplyr", "psych", "car", "lmtest"))
```

## Running the Script

```bash
Rscript scripts/01_regression_analysis.R
```

or inside RStudio:

```r
source("scripts/01_regression_analysis.R")
```

The script runs in order: duplicate removal (`duplicated()`) and listwise deletion, Cronbach's alpha reliability (`≥ 0.70`), diagnostic tests (Shapiro-Wilk, VIF and tolerance, Breusch-Pagan, Durbin-Watson, and Harman's single-factor test), multiple linear regression (`lm(PWB ~ UE + CR)`), and Cohen's $f^2$ effect sizes (overall and per-predictor) with partial $R^2$.
 
