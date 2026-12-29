
# One-Minute-Ahead Solar Wind Proton Speed Prediction Using Machine Learning

*An empirical comparison of machine learning and persistence forecasting using DSCOVR solar wind observations.*

**Author:** James Frank  
**Research report:** November 2026  
**Field:** Solar Wind Physics | Machine Learning | Time-Series Forecasting

---

## About the Research

Can machine learning predict solar wind proton speed more accurately than simply assuming that the speed measured in the previous minute will remain unchanged?

This research investigates that question using historical solar wind plasma measurements from the Deep Space Climate Observatory (DSCOVR).

The study evaluates Linear Regression, Random Forest and Histogram-Based Gradient Boosting against a persistence forecasting baseline. It also investigates whether adding proton density and temperature to previous proton speed measurements improves prediction accuracy.

The central question is not simply whether machine learning can produce accurate predictions, but whether it provides a meaningful improvement over a much simpler forecasting approach.

## Why This Study Matters

Solar wind conditions vary over time and are important to the study of space weather. However, short-term forecasting presents a particular challenge: when observations are recorded approximately every minute, the most recent measurement may already provide a strong estimate of the next value.

A machine learning model must therefore demonstrate more than a high prediction score. It must show whether its additional complexity offers a meaningful advantage over persistence.

This study examines that challenge using DSCOVR plasma observations.

## Research Objectives

1. Examine the temporal characteristics of proton speed in the selected DSCOVR dataset.
2. Develop and compare Linear Regression, Random Forest and Histogram-Based Gradient Boosting models against persistence forecasting.
3. Evaluate the effect of using proton density and temperature as additional model inputs on prediction accuracy.

## Dataset

| Parameter | Description |
|---|---|
| Data source | Deep Space Climate Observatory (DSCOVR) |
| Access point | Georgia State University Data Mining Lab DSCOVR API |
| Observation period | 5 June to 4 July 2023 |
| Sampling interval | Approximately one minute |
| Variables | Proton speed, proton density and proton temperature |
| Usable forecasting samples | 42,725 |

**Dataset access:** [DSCOVR API](https://dmlab.cs.gsu.edu/rdp/DSCOVR_API/data/)

## Methodology

Five consecutive one-minute observations were used to predict proton speed at the following minute.

Two input configurations were investigated:

- **Speed-only configuration:** Five previous proton speed observations.
- **Multivariable configuration:** Five previous observations each of proton speed, density and temperature.

The dataset was divided chronologically into training (70%), validation (15%) and independent testing (15%) sets.

The forecasting approaches were evaluated using:

- Mean Absolute Error (MAE)
- Root Mean Squared Error (RMSE)
- Coefficient of Determination (R²)

## Models Evaluated

1. Persistence forecasting
2. Linear Regression
3. Random Forest Regression
4. Histogram-Based Gradient Boosting Regression

## Key Findings: What Did the Models Reveal?

The independent test results produced an interesting comparison.

| Forecasting approach | MAE (km/s) | RMSE (km/s) | R² |
|---|---:|---:|---:|
| Persistence | 3.9186 | 9.0512 | 0.9653 |
| Linear Regression, speed only | 3.9683 | 8.5231 | 0.9692 |
| Linear Regression, all variables | 3.9561 | 8.4783 | 0.9695 |

### Three Important Observations

**1. Persistence remained highly competitive.**

The persistence model achieved the lowest MAE of 3.9186 km/s. This means that simply using the latest observed proton speed produced the smallest average absolute prediction error.

**2. Multivariable Linear Regression achieved the best RMSE and R².**

It recorded an RMSE of 8.4783 km/s and an R² of 0.9695, outperforming the other tested approaches under these two measures.

**3. Additional plasma parameters offered limited improvement.**

Including proton density and temperature reduced the MAE by only 0.0122 km/s and RMSE by 0.0448 km/s compared with speed-only Linear Regression. The increase in R² was 0.0003.

The findings demonstrate that more input variables and more complex algorithms do not automatically produce substantially better short-term forecasts.

## Main Conclusion

The study found that machine learning did not consistently outperform persistence in one-minute-ahead solar wind proton speed prediction. Persistence achieved the lowest MAE (3.9186 km/s), while multivariable Linear Regression recorded the lowest RMSE (8.4783 km/s) and highest R² (0.9695).

Adding proton density and temperature to Linear Regression produced only marginal improvements. These results show that, for the dataset and forecasting conditions investigated, the latest proton speed measurement was already a highly competitive predictor of the next observation.

The study highlights an important consideration in short-term solar wind forecasting: a more complex prediction model is not necessarily a more accurate one.

## Limitations and Future Research

The findings are limited to the selected observation period, one-minute forecasting horizon, input variables and model configurations.

Further research could investigate:

- Longer observation periods covering different solar wind conditions.
- Longer forecasting horizons.
- Additional solar wind parameters, including magnetic field measurements.
- Data from other spacecraft to assess model generalisation.
- Other forecasting approaches, including autoregressive and deep learning methods.
- Periods associated with larger prediction errors.

## Technologies Used

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Scikit-learn

## Full Dissertation

The complete research report provides the literature review, detailed methodology, data preparation and quality assessment, validation and independent test results, discussion of findings, conclusions and recommendations.

**Read the full dissertation:** [Download the research report](dissertation/solar_wind_dissertation.pdf)

*Note: Upload your PDF into a folder named `dissertation` in your repository, using the filename `solar_wind_dissertation.pdf`, for this link to work.*

## About the Author

**James Frank**  
BSc in Science Education (Physics Major, Mathematics Minor)  
Malawi University of Science and Technology

Research interests include space physics, solar wind prediction, applied physics, machine learning and computational modelling.

**GitHub:** [JamesFrank-Space](https://github.com/JamesFrank-Space)



