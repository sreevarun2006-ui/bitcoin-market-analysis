# Bitcoin Price, Volume and Volatility Analysis

An exploratory analysis of 2,683 days of Bitcoin prices, from September 2014 to
January 2022, using Python, pandas and Matplotlib. It looks at how price, trading
volume and volatility changed, and where a simple correlation can mislead.

![Bitcoin closing price with 30-day and 90-day moving averages](charts/01_price_trend.png)

## Key findings

- **Growth with deep falls:** the closing price rose about 92 times over the period, but fell 83% between December 2017 and December 2018.
- **Most days are quiet, a few are extreme:** 85% of days moved less than 5%. The largest moves were +25.2% (7 Dec 2017) and -37.2% (12 Mar 2020).
- **Correlation can mislead:** price level and volume correlate at 0.73, but daily returns and volume at only 0.003. Both series grew over time, which inflates the first figure.
- **Volatility clusters:** 30-day volatility peaked at 9.1% in April 2020, just after the March 2020 crash.

| Rolling volatility | Return in each year |
|---|---|
| ![30-day rolling volatility](charts/05_rolling_volatility.png) | ![Annual returns](charts/06_annual_returns.png) |

## What's inside

| File | Contents |
|---|---|
| `Bitcoin_Case_Study_Analysis.ipynb` | The full analysis: data checks, feature engineering, six questions and findings |
| `Bitcoin_Case_Study_Dashboard.html` | A dashboard; download it and open it in a browser |
| `Bitcoin.csv` | Daily open, high, low, close, adjusted close and volume |
| `charts/` | The six charts as images |

## Run it

```bash
pip install -r requirements.txt
jupyter notebook Bitcoin_Case_Study_Analysis.ipynb
```

## Limitations

- The data ends on 20 January 2022, so it does not describe the current market.
- The dataset was supplied for a course case study and does not fully document how volume was measured.
- This is descriptive analysis, not a forecast or financial advice.

## License

The code, charts and written analysis are released under the [MIT License](LICENSE).
The licence does not cover `Bitcoin.csv`, which was supplied for a course.
