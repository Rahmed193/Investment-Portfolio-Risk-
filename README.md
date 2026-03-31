# Investment-Portfolio-Risk

Building a Complete financial pipeline to track: 
1. Portfolio Exposure
2. Risk Exposure
3. Profitability
4. Market Sensitivity

I will: 
- Clean and normalise the data
- Reconstruct portfolio positions over time
- Calculate P&L
- Compute advanced risk metrics

Create SQL tables
```sql
CREATE TABLE trades (
  trade_id INT PRIMARY KEY, 
  account_id INT, 
  asset_id INT, 
  trade_type VARCHAR(4), -- Buy/ Sell 
  quantity DECIMAL(18,4), 
  price DECIMAL(18,4), 
  trade_date DATE
); 

CREATE TABLE prices (
  asset_id INT, 
  price_date DATE, 
  close_price DECIMAL(18, 4), 
  PRIMARY KEY (asset_id, price_date)
); 

CREATE TABLE accounts ( 
  account_id INT PRIMARY KEY, 
  account_name VARCHAR(100), 
  risk_profile VARCHAR(20)
); 

CREATE TABLE assets (
  asset_id PRIMARY KEY, 
  asset_name VARCHAR(100), 
  asset_class VARCHAR(50), -- Equity, Bond, Crypto
); 
```

Remove Invalid Trades 
```sql
CREATE VIEW clean_trades AS 
SELECT * 
FROM trades 
WHERE quantity > 0 
AND price > 0
AND trade_type IN ('BUY', 'SELL');
```

Bad data (negative trades, invalid types) will: 
- Break P&L calculations
- Corrupt risk metrics

Normalise Trade Direction 

```sql
CREATE VIEW normalised_trades AS
SELECT
  trade_id,
  account_id,
  asset_id,
  trade_date,
  CASE
    WHEN trade_type = 'BUY' THEN quantity
    WHEN trade_type = 'SELL' THEN -quantity
  END AS net_quantity,
  price
FROM clean_trades;
```
We convert BUY/ SELL into signed quantites 
- BUY = +100 shares
- SELL = -100 shares

Running Position per Asset 

```sql
CREATE VIEW positions AS
SELECT
  account_id,
  asset_id,
  trade_date,
  SUM(net_quantity) OVER (PARTITION BY account_id, asset_id ORDER BY trade_date
      ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW
  ) AS position
FROM normalised_trades;
```

Join positions with prices
```sql
CREATE VIEW daily_valuation AS
SELECT
  p.account_id,
  p.asset_id,
  p.price_date,
  p.position,
  pr.close_price.
  p.position * pr.close_price AS market_value
FROM positions p
JOIN prices pr
  ON p.asset_id = pr.asset_id
  AND p.trade_date <= pr.price_date;
```

Daily P&L Calculation 
```sql 
CREATE VIEW pnl AS
SELECT
  account_id,
  asset_id,
  price_date,
  market_value,
  market_value - LAG(market_value) OVER (PARTITION BY account_id, asset_id ORDER BY price_date) AS daily_pnl
FROM daily_valuation;
```
Captures real market movement 

Volatility (Standard Deviation)
```sql
SELECT
  account_id,
  asset_id,
  STDDEV(daily_pnl) AS volatility
FROM pnl
GROUP BY account_id, asset_id;

Maximum Drawdown
```sql
WITH CUMULATIVE AS (
  SELECT
    account_id,
    asset_id,
    price_date,
    SUM(daily_pnl) OVER (PARTITION BY account_id, asset_id
        ORDER BY price_date) AS cumulative_pnl
    FROM PNL),
    peaks AS (
      SELECT *,
        MAX(cumulative_pnl) OVER (
            PARTITION BY account_id, asset_id
            ORDER BY price_date
        ) AS peak
    FROM cumulative
      )
    SELECT
      account_id,
      asset_id,
      MIN(cumulative_pnl - peak) AS max_drawdown
    FROM peaks
    GROUP BY account_id, asset_id;
```

Total Portfolio Value 
```sql
SELECT
  account_id,
  price_date,
  SUM(market_value) AS total_value
```



