# Data Dictionary

This document describes the columns in the main processed datasets for the Stock Price Prediction Project.

## combined_test.csv / combined_train.csv
- **Date**: Trading date (YYYY-MM-DD)
- **Symbol**: Stock ticker symbol (e.g., AAPL, MSFT)
- **Open, High, Low, Close, Volume**: Standard OHLCV data
- **[Feature columns]**: Engineered features (technical indicators, lags, rolling stats, etc.)
	- Examples: SMA_5, EMA_10, RSI_14, MACD, Bollinger_Bands, Momentum, Volatility, Lag_1, Lag_5, etc.
- **Target_Next_Day_Return**: Next day's return (regression target, in %)
- **Target_Next_Day_Up**: 1 if next day's return > 0, else 0 (classification target)
- **Target_3_Day_Return**: 3-day forward return (%)
- **Target_5_Day_Return**: 5-day forward return (%)

## *_with_indicators.csv, *_feature_selected.csv, *_minmax_scaled.csv, *_standard_scaled.csv
- Same as above, but may include only selected features, additional indicators, or scaled values.
- Feature selection may be based on importance, correlation, or model input requirements.

## all_stocks_returns.csv
- **Date**: Trading date
- **Symbol**: Stock ticker
- **Return**: Daily return (%)

## Example Feature Columns
- **SMA_5**: 5-day simple moving average
- **EMA_10**: 10-day exponential moving average
- **RSI_14**: 14-day relative strength index
- **MACD**: Moving average convergence divergence
- **BB_upper, BB_lower**: Bollinger Bands
- **Lag_1, Lag_5**: Previous day(s) returns or prices

For more details, see the feature engineering notebook and config/params.yaml.
