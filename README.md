# Pre-COVID-19 Unemployment Rates vs Housing Prices Time Series Analysis
An econometric investigation into the correlation between the U.S. House Price Index and Unemployment Rates (1991–2025), with a specific focus on the structural shifts caused by the COVID-19 pandemic.

## 📋 Project Overview
Seeks to answer th question: does a rising housing market signal lower unemployment? If so, how strong is the correlation? This project uses **ARIMA modeling** and **Cross-Correlation Functions (CCF)** to analyze the lead-lag relationship between these two economic indicators. 

A key finding of this study is the "Pandemic Shock"—where the extreme volatility of 2020–2022 obscured long-standing historical correlations, necessitating a split-sample approach to uncover the true underlying economic signals.

## 📊 Key Findings

### 1. The Pandemic "Overshadowing"
Initial analysis of the full 1991–2025 dataset showed a highly localized correlation (1-month lag). However, by filtering for **pre-COVID data (1991–2019)**, a much broader and more significant correlation structure was revealed, spanning lags of up to $\pm 1.5$ years.

### 2. Significant Time Lags
The study identifies that housing prices most significantly impact unemployment rates at lags of **2 and 6 months**. 
* **Inverse Relationship**: There is a statistically significant negative correlation; as the Housing Price Index increases, unemployment rates tend to decrease 2–6 months later.

### 3. Predictive Modeling
The project culminates in an **ARIMA model** built on de-trended, differenced data. The model was validated using:
* **AIC/BIC Information Criteria** for selection.
* **Ljung-Box Test** for residual independence.
* **Q-Q Plots** for normality of errors.

## 🛠️ Technical Stack
* **Language:** R
* **Time-Series Analysis:** `tseries`, `astsa`, `forecast`
* **Data Manipulation:** `tidyverse`, `lubridate`, `readxl`
* **Formatting:** Quarto / LaTeX (PDF output with double-spacing)

## 📂 Data Sources
- **Unemployment Data:** U.S. Bureau of Labor Statistics (Monthly rates, Ages 16+).
- **Housing Data:** Federal Housing Finance Agency (FHFA) Monthly National Price Index.

## 🔬 Methodology
1. **De-trending:** Applied first-order differencing to both series to achieve stationarity.
2. **Lag Analysis:** Created lagged variables (1–8 months) to test the predictive power of housing prices on employment.
3. **Correlation Mapping:** Utilized CCF plots to visualize the shift in correlation before and after the 2020 pandemic shock.
4. **Diagnostic Checking:** Performed residual analysis to ensure the model captured all underlying patterns without overfitting.

---
**Author:** Aren Lampman  
