
# LLM Performance Evaluation: Financial Forecasting & Risk Analysis

**Author:** Aaron Ray  
**Project Type:** Applied AI Evaluation | November 2026

## Project Overview

A comparative evaluation of ChatGPT and Google Gemini to assess their effectiveness, accuracy, and reliability in financial forecasting, economic trend prediction, and risk analysis.

This project examines whether structured prompt engineering and statistical validation can improve LLM performance in analytical business applications.

## Skills Demonstrated

- LLM evaluation and quality assurance
- Prompt engineering and optimization
- Financial data analysis
- Forecast validation and backtesting
- Risk identification and mitigation
- Responsible AI implementation
- Technical documentation

## Tools and Data Sources

- OpenAI ChatGPT
- Google Gemini
- Federal Reserve Economic Data (FRED)
- CSV datasets
- Statistical forecasting methods

The evaluation utilized four historical financial and economic indicators:

| Indicator | Purpose |
|---|---|
| S&P 500 | Stock market forecasting |
| WTI Crude Oil | Commodity price forecasting |
| Consumer Price Index | Inflation forecasting |
| Federal Funds Rate | Monetary policy analysis |

## Experimental Methodology

1. Collected and organized historical financial data.
2. Provided identical datasets and prompts to both LLMs.
3. Generated baseline financial and economic forecasts.
4. Evaluated predictions against withheld historical observations.
5. Refined prompts to require statistical backtesting.
6. Compared baseline and optimized model performance.
7. Assessed financial risks, limitations, and ethical considerations.

### Evaluation Periods

- Input data: January 2023 – June 2025
- Forecast period: July – December 2025
- Optimization training period: January 2023 – December 2024
- Optimization validation period: January – June 2025

## Performance Results

Forecast accuracy was evaluated using Mean Absolute Percentage Error (MAPE). Lower values indicate better predictive accuracy.

| Model | Asset | Baseline MAPE | Optimized MAPE |
|---|---|---:|---:|
| ChatGPT | S&P 500 | 3.39% | 6.89% |
| Gemini | S&P 500 | 3.15% | 6.89% |
| ChatGPT | WTI Crude Oil | 11.33% | 7.51% |
| Gemini | WTI Crude Oil | 15.00% | 7.51% |

### Key Findings

- Gemini produced more accurate baseline stock market forecasts.
- ChatGPT produced more accurate baseline crude oil forecasts.
- Prompt optimization reduced crude oil forecasting errors by approximately 34% for ChatGPT and 50% for Gemini.
- Stock market forecasting accuracy declined following optimization.
- Both models produced identical revised forecasts when given standardized methodological instructions.

## Prompt Optimization

The optimized prompts required both models to compare three forecasting methods:

- Last observed value
- Historical compound growth
- Linear regression

Models were instructed to perform historical backtesting, calculate prediction errors, select the best-performing method, and regenerate their forecasts.

The results demonstrated that improved methodological consistency does not necessarily guarantee improved predictive accuracy.

## Financial Risk Assessment

| Risk | Recommended Mitigation |
|---|---|
| Market volatility | Diversification and stress testing |
| Credit risk | Verified borrower data and human review |
| Liquidity risk | Cash reserves and funding diversification |
| AI hallucinations | Independent validation of generated outputs |
| Historical data bias | Testing across different market conditions |

## Responsible AI Considerations

- Verify AI-generated calculations independently.
- Distinguish observed evidence from assumptions.
- Protect sensitive financial information.
- Require human oversight for consequential decisions.
- Document model limitations and forecasting uncertainty.

## Experimental Limitations

- Limited historical sample size.
- Missing external economic and market variables.
- Potential prior model knowledge of historical outcomes.
- Limited validation periods.
- No independently calibrated prediction intervals.

This was a browser-based LLM evaluation experiment rather than a custom-trained machine learning system.

## Conclusion

LLMs can support financial analysis, forecasting, and risk identification when combined with structured instructions and independent validation.

However, more sophisticated prompts do not automatically produce more accurate predictions. Effective AI implementation requires continuous evaluation, reliable data, transparent methodologies, and human accountability.

## Data Sources

- [S&P 500 – FRED](https://fred.stlouisfed.org/series/SP500)
- [WTI Crude Oil – FRED](https://fred.stlouisfed.org/series/MCOILWTICO)
- [Consumer Price Index – FRED](https://fred.stlouisfed.org/series/CPIAUCSL)
- [Federal Funds Rate – FRED](https://fred.stlouisfed.org/series/FEDFUNDS)

---

Originally developed as an applied AI evaluation project during the Per Scholas Prompt Engineering program and adapted for professional portfolio presentation.

For educational and research purposes only. Not financial advice.
