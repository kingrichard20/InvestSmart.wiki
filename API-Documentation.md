## Purpose
This documents the external Web APIs (AlphaVantage) and custom Cloud Functions used for market data, stock search, and backend logic in the InvestSmart app.

## API Endpoints
**AlphaVantage Stock Quote**: GET https://www.alphavantage.co/query?function=GLOBAL_QUOTE&symbol={symbol}&apikey={key}
Purpose: Fetch real-time stock prices for the portfolio simulator.

**AlphaVantage Time Series Daily**: GET https://www.alphavantage.co/query?function=TIME_SERIES_DAILY&symbol={symbol}&apikey={key}
Purpose: Historical daily data for portfolio analysis and charts.

**AlphaVantage Symbol Search**: GET https://www.alphavantage.co/query?function=SYMBOL_SEARCH&keywords={keywords}&apikey={key}
Purpose: Search for stock symbols by company name or keyword to power the app's stock search/autocomplete feature in the simulator.

Custom Cloud Function: /fetchStockData: POST (or HTTPS callable)

Purpose: Secure proxy to AlphaVantage endpoints (quote, time series) to hide API key.

## Request and Response Formats
AlphaVantage GLOBAL_QUOTE:
Request: Query parameters - function=GLOBAL_QUOTE, symbol (string), apikey (managed server-side).
 Response: JSON example:JSON{
   "Global Quote": {
     "01. symbol": "IBM",
     "02. open": "130.0000",
     "03. high": "132.5000",
     "04. low": "129.5000",
*     "05. price": "130.0000",
*     "06. volume": "1234567",
*     "07. latest trading day": "2025-12-17",
*     "08. previous close": "129.5000",
*     "09. change": "0.5000",
*     "10. change percent": "0.3861%"
*   }
* }



AlphaVantage TIME_SERIES_DAILY (compact):
Response: JSON with "Time Series (Daily)" object containing date-keyed OHLCV data.

AlphaVantage SYMBOL_SEARCH:
Request: Query parameters - function=SYMBOL_SEARCH, keywords (string, e.g., "Microsoft" or "MSFT"), apikey (server-side).
Response: JSON example (for keywords="Microsoft"):JSON{
  "bestMatches": [
    {
      "1. symbol": "MSFT",
      "2. name": "Microsoft Corporation",
      "3. type": "Equity",
      "4. region": "United States",
      "5. marketOpen": "09:30",
      "6. marketClose": "16:00",
      "7. timezone": "UTC-05",
      "8. currency": "USD",
      "9. matchScore": "1.0000"
    },
    {
      "1. symbol": "MSE.F",
      "2. name": "Microsoft Corporation",
      "3. type": "Equity",
      "4. region": "Frankfurt",
      "5. marketOpen": "08:00",
      "6. marketClose": "20:00",
      "7. timezone": "UTC+01",
      "8. currency": "EUR",
      "9. matchScore": "0.8000"
    }
    // Additional matches...
  ]
}
JSON Schema (simplified):JSON{
  "type": "object",
  "properties": {
    "bestMatches": {
      "type": "array",
      "items": {
        "type": "object",
        "properties": {
          "1. symbol": { "type": "string" },
          "2. name": { "type": "string" },
          "3. type": { "type": "string" },
          "4. region": { "type": "string" },
          "8. currency": { "type": "string" },
          "9. matchScore": { "type": "string" }
        }
      }
    }
  }
}

Custom Cloud Functions:
Request: JSON body (e.g., { "symbol": "MSFT" } or { "keywords": "Microsoft" }), with Firebase Authentication header.
Response: Proxied JSON from AlphaVantage, or standardized format (e.g., array of matches for search).