# Beyond the Wage-Collapse Narrative: LLM Exposure, Inflation-Beating Reversals & Pay Inequality (2022–2025)

**Author:** Lewis Liu (Michigan State University)  
**Tools:** R (`readxl`, `dplyr`, `ggplot2`, `knitr`), R Markdown  
**Data:** U.S. BLS OEWS (May 2022–May 2025) & Language Modeling AIOE (`N = 670` detailed 6-digit SOC occupations)

## Overview
This independent honor project examines two common claims about generative AI and the U.S. labor market: (1) whether LLM exposure erodes cognitive workers' real wages relative to manual jobs, and (2) whether wider pay dispersion inside AI-exposed occupations is driven by falling entry-level pay.

## Key Findings
* **Cognitive Concentration (Q1):** High-income occupations face higher LLM exposure than low-income occupations (mean `0.468` vs. `-0.497`; 1,000-shuffle permutation test diff = `0.9654`, `p < 0.001`).
* **2024–2025 Inflation-Beating Reversal (Q2):** Blue-Collar occupations led in beating U.S. CPI-U inflation in 2022–2023 (`66.25%`) and 2023–2024 (`65.33%`). In 2024–2025 (`2.4%` CPI), Gold-Collar (`69.83%`, `n = 179` with 2024 wage data) and White-Collar (`63.03%`) rebounded past Blue-Collar (`52.94%`; Gold vs. Blue diff = `16.89` pp, `p < 0.001`).
* **Structural Pay Gaps (Q3):** Raw P90/P10 ratios are higher in High-AI occupations (`2.697` vs. `2.280`), but controlling for collar tier shows occupational structure drives most of the gap (`AI_Exposure` `p = 0.799`).
* **Ceiling Dynamics vs. Floor Resilience (Q4):** Wider internal dispersion reflects higher historical P90 ceilings (`$142,023` vs. `$88,593` mean) rather than collapsing nominal P10 wages (`$52,123` vs. `$38,518` mean). Between 2022 and 2025 (`n = 650`), nominal P10 pay in High-AI roles grew `+15.35%`, outpacing P90 growth (`+9.19%`; controlled P10 growth slope on `AI_Exposure` = `-1.4641`, `p = 0.00186`).

## Repository Contents
All project files, code, PDF outputs, and BLS spreadsheets are inside `Honor_Project/`:
* `STT180 Honor Project.Rmd` – Reproducible R Markdown script (reads Excel files from the same directory)
* `STT180-Honor-Project.pdf` – Rendered code, tables, and visualizations
* `Honor_Project_Report.pdf` – Final written report (if exported from `.docx`)
* `national_M2022_dl.xlsx` – `national_M2025_dl.xlsx` – U.S. BLS OEWS datasets

## Data Sources & Reproducibility
To re-knit `STT180 Honor Project.Rmd`, ensure the following Excel files are placed in the same directory as the `.Rmd` file:
1. **U.S. Bureau of Labor Statistics (OEWS, May 2022–May 2025):** https://www.bls.gov/oes/tables.htm
2. **Language Modeling AIOE (`sheet = "LM AIOE"`):** Felten, E., Raj, M., & Seamans, R. (2023). *How will language modelers like ChatGPT affect occupations and industries?* SSRN / arXiv.
