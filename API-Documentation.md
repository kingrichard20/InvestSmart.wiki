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
AlphaVantage GLOBAL_QUOTE:<br>
Request: Query parameters - function=GLOBAL_QUOTE, symbol (string), apikey (managed server-side).<br>
Response: JSON example:JSON{<br>
  "Global Quote": {<br>
    "01. symbol": "IBM",<br>
    "02. open": "130.0000",<br>
    "03. high": "132.5000",<br>
    "04. low": "129.5000",<br>
    "05. price": "130.0000",<br>
    "06. volume": "1234567",<br>
    "07. latest trading day": "2025-12-17",<br>
    "08. previous close": "129.5000",<br>
    "09. change": "0.5000",<br>
    "10. change percent": "0.3861%"<br>
  }<br>
}<br>



AlphaVantage TIME_SERIES_DAILY (compact):
Response: JSON with "Time Series (Daily)" object containing date-keyed OHLCV data.<br>


AlphaVantage SYMBOL_SEARCH:<br>
Request: Query parameters - function=SYMBOL_SEARCH, keywords (string, e.g., "Microsoft" or "MSFT"), apikey (server-side).<br>
Response: JSON example (for keywords="Microsoft"):JSON{<br>
  "bestMatches": [<br>
    {<br>
      "1. symbol": "MSFT",<br>
      "2. name": "Microsoft Corporation",<br>
      "3. type": "Equity",<br>
      "4. region": "United States",<br>
      "5. marketOpen": "09:30",<br>
      "6. marketClose": "16:00",<br>
      "7. timezone": "UTC-05",<br>
      "8. currency": "USD",<br>
      "9. matchScore": "1.0000"<br>
    },<br>
    {<br>
      "1. symbol": "MSE.F",<br>
      "2. name": "Microsoft Corporation",<br>
      "3. type": "Equity",<br>
      "4. region": "Frankfurt",<br>
      "5. marketOpen": "08:00",<br>
      "6. marketClose": "20:00",<br>
      "7. timezone": "UTC+01",<br>
      "8. currency": "EUR",<br>
      "9. matchScore": "0.8000"<br>
    }<br>
    // Additional matches...<br>
  ]<br>
}<br>

Custom Cloud Functions:
Request: JSON body (e.g., { "symbol": "MSFT" } or { "keywords": "Microsoft" }), with Firebase Authentication header.
Response: Proxied JSON from AlphaVantage, or standardized format (e.g., array of matches for search).