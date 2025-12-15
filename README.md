# part1_fetch_stocks.py
"""
Part I: Fetch stock data from Yahoo Finance and save to stock_data.json
"""

import os
import json
import time
import requests
from functools import wraps

# Yahoo Finance requires a User-Agent header
HEADERS = {
    'User-Agent': 'Mozilla/5.0'
}

# Decorator to log execution time
def execution_logger(func):
    @wraps(func)
    def wrapper(*args, **kwargs):
        symbol = args[1] if len(args) > 1 else kwargs.get("symbol", "")
        print(f"[{time.strftime('%H:%M:%S')}] Fetching data for: {symbol}...")
        start = time.perf_counter()
        result = func(*args, **kwargs)
        end = time.perf_counter()
        print(f"→ Done in {end - start:.2f} seconds\n")
        return result
    return wrapper

class StockClient:
    BASE_URL = "https://query1.finance.yahoo.com/v8/finance/chart/{}"

    @execution_logger
    def fetch_symbol(self, symbol):
        try:
            response = requests.get(
                self.BASE_URL.format(symbol),
                headers=HEADERS,
                params={"interval": "1d", "range": "1d"},
                timeout=10
            )
            response.raise_for_status()
            data = response.json()
            meta = data['chart']['result'][0]['meta']
            return {
                "Symbol": symbol,
                "Current Price": meta.get("regularMarketPrice"),
                "Previous Close": meta.get("previousClose")
            }
        except Exception as e:
            print(f"⚠️ Error fetching {symbol}: {e}")
            return None

def read_watchlist(file_path="watchlist.txt"):
    if not os.path.exists(file_path):
        raise FileNotFoundError(f"'{file_path}' not found.")
    with open(file_path, "r") as f:
        return [line.strip().upper() for line in f if line.strip()]

def main():
    symbols = read_watchlist()
    client = StockClient()
    results = []

    for symbol in symbols:
        data = client.fetch_symbol(symbol)
        if data:
            results.append(data)
            print(f"{symbol}: ${data['Current Price']}")
        else:
            print(f"{symbol}: ❌ Failed to fetch data")

    if results:
        with open("stock_data.json", "w") as f:
            json.dump(results, f, indent=2)
        print("\n✅ Stock data saved to 'stock_data.json'")
    else:
        print("❌ No data fetched. JSON file not created.")

if __name__ == "__main__":
    main()
