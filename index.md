# Xiaoyu Guo

## About me

I am a master's student in Data Science at the University of Macau, focusing on financial technology and quantitative analysis. My interests include equity markets, risk modeling, and applied machine learning.

## Technical skills

- **Languages:** Python, SQL, and R
- **Data science:** pandas, NumPy, scikit-learn, and statsmodels
- **Visualization:** Matplotlib, Seaborn, Plotly, and Tableau
- **Tools:** PySpark, Git and GitHub, Jupyter, Docker, and Linux
- **Finance:** Time-series analysis, risk metrics, and portfolio optimization

## Featured project · CSI 300 Index Return Analysis

**Research question.** How did CSI 300 daily returns, volatility, and drawdown behave from 2021 through 2025? How often did extreme moves occur compared with a normal distribution?

**Status.** Completed exploratory analysis.

### Daily returns

![Histogram of CSI 300 daily log returns with a fitted normal curve](https://raw.githubusercontent.com/mc648131/data-science-project/main/daily_returns_histogram.png)

Of 1,211 daily returns, 15 were more than three standard deviations from the sample mean. A normal curve fitted to the same data would imply about three such days. This puts the difference in everyday terms by showing how often unusually large market moves occurred.

### Volatility and drawdown

![CSI 300 annualized volatility over rolling 30-trading-day windows](https://raw.githubusercontent.com/mc648131/data-science-project/main/rolling_volatility.png)

Annualized volatility was 18.1% over the full period. The rolling 30-trading-day measure reached 46.2% in November 2024, showing how much the full-period number smooths over turbulent periods. The largest peak-to-trough decline was 45.6%.

**Limitation.** The study covers one price index and a single five-year period. It excludes dividends and does not estimate the effect of macroeconomic events.

[View the project repository, notebook, and reproduction instructions](https://github.com/mc648131/data-science-project)

[View the peer feedback that prompted the plain-language interpretation](https://github.com/mc648131/data-science-portfolio/issues/1)

## Contact

[GitHub profile](https://github.com/mc648131)
