# Cryptocurrency Market Data Dictionary

## 1. Dataset Overview

| Attribute | Description |
|---|---|
| Dataset Name | Cryptocurrency Market Data |
| Data Source | CoinGecko API |
| Number of Records | 100 |
| Base Currency | USD |
| Format | JSON |

## 2. Data Fields

| Field Name | Description | Data Type |
|---|---|---|
| id | Unique cryptocurrency identifier | String |
| symbol | Cryptocurrency ticker symbol | String |
| name | Cryptocurrency name | String |
| image | Cryptocurrency image URL | String |
| current_price | Current market price in USD | Float |
| market_cap | Total market capitalisation | Number |
| market_cap_rank | Market capitalisation ranking | Integer |
| fully_diluted_valuation | Fully diluted market valuation | Number / Null |
| total_volume | Total trading volume in 24 hours | Number |
| high_24h | Highest price in the last 24 hours | Float |
| low_24h | Lowest price in the last 24 hours | Float |
| price_change_24h | Price change over 24 hours | Float |
| price_change_percentage_24h | Percentage price change over 24 hours | Float |
| market_cap_change_24h | Market capitalisation change | Number |
| market_cap_change_percentage_24h | Percentage market capitalisation change | Float |
| circulating_supply | Number of coins currently circulating | Number |
| total_supply | Total coin supply | Number / Null |
| max_supply | Maximum possible coin supply | Number / Null |
| ath | All-time highest price | Float |
| ath_change_percentage | Percentage change from all-time high | Float |
| ath_date | Date of all-time high | DateTime |
| atl | All-time lowest price | Float |
| atl_change_percentage | Percentage change from all-time low | Float |
| atl_date | Date of all-time low | DateTime |
| roi | Return on investment information | Object / Null |
| last_updated | Last update timestamp | DateTime |
| price_change_percentage_24h_in_currency | 24-hour price change percentage in selected currency | Float |

## 3. Nested ROI Fields

| Field Name | Description | Data Type |
|---|---|---|
| times | Return multiple | Float |
| currency | ROI calculation currency | String |
| percentage | Return percentage | Float |

## 4. Data Quality Notes

- Cryptocurrency records are retrieved from the CoinGecko API.
- Each record represents an individual cryptocurrency.
- Some fields may contain null values.
- Date and time values are stored in UTC format.
- The ROI field may contain a nested object or null value.
- Cryptocurrency records are ordered by market capitalisation in descending order.
- Duplicate cryptocurrency records are checked using the unique `id` field.
