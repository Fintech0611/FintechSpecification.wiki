## financal-yahoo-api

- https://syncwith.com/yahoo-finance/yahoo-finance-api

### 例
- https://query1.finance.yahoo.com/v8/finance/chart/6619.T?metrics=high?&interval=30m&range=
  - interval - The time interval between two data points. Can be 1m2m5m15m30m60m90m1h1d5d1wk1mo3mo
  - range - The range for which the data is returned. Can be "max" or "previous".
  - period1 - UNIX timestamp representation of the date you wish to start at
  - period2 - UNIX timestamp representation of the date you wish to end at
  - close - Adjusts the price type to be returned. valid values are adjusted and unadjusted
  - events=div%7Csplit