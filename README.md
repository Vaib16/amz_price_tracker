# Amazon Price Tracker

**Python · requests · BeautifulSoup · CSV**

A lightweight price-tracking script that scrapes an Amazon product page and builds a historical price log, the basic pattern behind the competitor price monitoring that retail and procurement teams use.

## What it does
- Requests the product page with a browser User-Agent header
- Parses the page with BeautifulSoup and extracts:
  - product title
  - price (currency symbol, whole and fractional parts recombined)
  - star rating and review count
- Cleans the fields (strips whitespace, standardises the price string)
- Appends **title, price and date** to `AmazonDataScraperDataset.csv` on each run
- Wraps the steps in `check_price()`, with a simple loop that re-runs it every 24 hours (`time.sleep(86400)`)

## Files
| File | Purpose |
|---|---|
| `Websc.ipynb` | Development notebook: fetch → parse → clean → store |
| `AmazonDataScraperDataset.csv` | Sample output |
| `LICENSE` | MIT |

## Core logic
```python
soup = BeautifulSoup(page.content, "html.parser")
title = soup.find(id="productTitle").get_text(strip=True)
symbol = soup.find(class_="a-price-symbol").get_text(strip=True)
whole = soup.find(class_="a-price-whole").get_text(strip=True)
frac = soup.find(class_="a-price-fraction").get_text(strip=True)
price = f"{symbol}{whole}{frac}"

reviews_text = soup.select_one("#acrCustomerReviewText").get_text(strip=True)
reviews = "".join(ch for ch in reviews_text.split()[0] if ch.isdigit())
rating = soup.select_one("span.a-icon-alt").get_text(strip=True).split()[0]
```

## Sample output
| title | price | date |
|---|---|---|
| jumper 15.6 inch Laptop with Office 365, 12GB RAM … | £269.99 | 2025-11-24 |

## Possible uses
- Price volatility and promotion tracking
- Feeding a Power BI or Looker dashboard

## Next steps
- Store rating and review count in the CSV alongside price
- Convert the price to a numeric column for analysis
- Track multiple products from a list of URLs
- Replace the sleep loop with cron or Airflow scheduling
- Add retry logic, error logging and price-drop email alerts
- Move storage from CSV to a SQL database

## Disclaimer
For educational and portfolio purposes only. Web scraping should respect the site's Terms of Service.
