# Wildfire
# Empirical Analysis of Forestry Fire Prevention Statistics

This repository provides the Stata implementation for the empirical analysis of forestry fire prevention statistics.
The analysis data (in Excel format) can be obtained from Appendix 2 of the supplementary materials of the paper.

### Key Features and Analytical Workflow:
* **Data Pre-processing**: Includes variable construction, log-transformation, and the generation of lagged terms to address potential endogeneity.
* **Empirical Regression**: Utilizes a four-stage stepwise panel fixed-effects regression, sequentially incorporating governance factors and economic control variables.
* **Statistical Rigor**: The script standardizes the reporting of Within $R^2$ and cluster-robust standard errors at the provincial level. It also reports 95% confidence intervals directly below the coefficients.
* **Robustness Checks**: Includes dynamic panel effect controls (incorporating lagged dependent variables) and unweighted sensitivity analysis to ensure the reliability of empirical findings.

### Instructions for Use:
1. **Software Requirements**: Stata 15.0 or higher is recommended.
2. **Package Dependencies**: The script automatically detects and installs the `estout` package required for exporting result tables.
3. **Data Format**: The analysis is based on panel data. Ensure that the imported CSV file contains core identification fields such as "Region" and "Year."

---
```stata
* ==============================================================================
* Empirical Analysis of Forestry Fire Prevention Statistics: Revised Version
* Enhancements: Standardized Within R2, 10% Significance Levels, and 95% CIs
* ==============================================================================
clear all
capture log close
set more off

* 0. Environment Setup: Ensure the 'estout' package is installed for table export
cap ssc install estout, replace

* 1. Data Import
* Ensure the file path is correct. Filtering out national-level aggregate data.
import delimited "C:\Users\gjj20\Desktop\林业统计汇总 - 副本_已插值.csv", encoding("utf-8") clear
drop if 地区名称 == "全国"

* 2. Variable Construction and Log-transformation
* Fire density is calculated as fires per 10,000 hectares of forest area.
gen fire_density = modis野火总数 / (森林面积万公顷 + 1)
gen ln_y = log(fire_density + 1)
gen ln_inv = log(森林防火投资额万元 + 1)
gen ln_pro_ranger = log(专职护林员人数 + 1)
gen ln_aviation = log(航空护林飞行时间小时 + 1)
gen ln_highway = log(高速公路里程公里 + 1)
gen ln_gdp = log(gdp亿元 + 1)
gen ln_farmland = log(耕地面积公顷 + 1)
gen ln_rural_pop = log(乡村人口总数万人 + 1)
gen w = 森林面积万公顷 + 1

* Declare the dataset as panel data
encode 地区名称, gen(id)
xtset id 年份

* Generating Lagged Variables
* Using L1 (1-year lag) and L2 (2-year lag) to address potential endogeneity.
gen L2_ln_inv = L2.ln_inv
gen L1_ln_pro_ranger = L1.ln_pro_ranger
gen L1_ln_aviation = L1.ln_aviation
gen L1_ln_highway = L1.ln_highway

* Calculate mean provincial weights (Within-group constant weights required for xtreg Within R2)
bysort id: egen w_mean = mean(w)

* Define global macros for independent variables
global x_vars L2_ln_inv fwi均值 L1_ln_pro_ranger L1_ln_aviation L1_ln_highway ln_gdp ln_farmland ln_rural_pop

* ------------------------------------------------------------------------------
* 3. Descriptive Statistics
* ------------------------------------------------------------------------------
di _n(2) "{title: I. Descriptive Statistics Table}"
estpost summarize ln_y $x_vars, listwise
esttab ., cells("count mean(fmt(3)) sd(fmt(3)) min(fmt(3)) max(fmt(3))") noobs title("Table 1: Descriptive Statistics") plain

* ------------------------------------------------------------------------------
* 4. Multicollinearity and Correlation Analysis
* ------------------------------------------------------------------------------
di _n(2) "{title: II. Correlation Matrix and Collinearity Diagnostics (VIF)}"
pwcorr ln_y $x_vars, sig

* Ordinary Least Squares (OLS) to calculate Variance Inflation Factor (VIF)
quietly reg ln_y $x_vars
vif

* ------------------------------------------------------------------------------
* 5. Main Empirical Results: Stepwise Panel Fixed Effects Regression
* ------------------------------------------------------------------------------
di _n(2) "{title: III. Stepwise Regression Results (Reporting Within R-squared)}"

* Define regression options: Fixed Effects (FE) with Cluster-Robust Standard Errors at the provincial level
local opts "fe vce(cluster id)"

* Sequential model estimation for robustness across specifications
quietly xtreg ln_y L2_ln_inv fwi均值 [aw=w_mean], `opts'
estimates store m1

quietly xtreg ln_y L2_ln_inv fwi均值 L1_ln_pro_ranger L1_ln_aviation L1_ln_highway [aw=w_mean], `opts'
estimates store m2

quietly xtreg ln_y L2_ln_inv fwi均值 L1_ln_pro_ranger L1_ln_aviation L1_ln_highway ln_gdp [aw=w_mean], `opts'
estimates store m3

quietly xtreg ln_y L2_ln_inv fwi均值 L1_ln_pro_ranger L1_ln_aviation L1_ln_highway ln_gdp ln_farmland ln_rural_pop [aw=w_mean], `opts'
estimates store m4

* Display Table 2: 95% Confidence Intervals and Significance Levels (including 10%)
* Standardizing table output for academic manuscripts
esttab m1 m2 m3 m4, b(3) ci(3) star(* 0.1 ** 0.05 *** 0.01) stats(r2_w N, fmt(3 0) labels("Within R-squared" "Observations")) nogap compress plain mtitle("Basic" "Governance" "Economic" "Full") title("Table 2: Stepwise Regression with 95% CI")

* ------------------------------------------------------------------------------
* 6. Robustness Checks: Dynamic Effects and Unweighted Estimation
* ------------------------------------------------------------------------------
di _n(2) "{title: IV. Robustness Checks}"

* A: Controlling for Dynamic Effects (Including lagged dependent variable)
cap gen L1_ln_y = L1.ln_y
quietly reg ln_y L1_ln_y $x_vars i.id [aw=w], vce(cluster id)
estimates store robust_lag

* B: Unweighted Regression (Assessing the sensitivity of weight specifications)
quietly xtreg ln_y $x_vars, `opts'
estimates store robust_noweight

* Display Table 3: Summary of Robustness Checks
esttab robust_lag robust_noweight, b(3) ci(3) star(* 0.1 ** 0.05 *** 0.01) stats(r2 r2_w N, fmt(3 3 0) labels("Overall R2" "Within R2" "Observations")) indicate("Province FE = *id") nogap compress plain mtitle("Dynamic_Lag" "No_Weight") title("Table 3: Robustness Checks with 95% CI")

di _n(2) "===================================================="
di "Empirical analysis successfully completed."
di "1. Table 2 reports Within R-squared, adhering to panel data standards."
di "2. 95% Confidence Intervals are reported below the coefficients."
di "3. Star levels (* 0.1) are enabled to display marginal significance."
di "===================================================="
```
