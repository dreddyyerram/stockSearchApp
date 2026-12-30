# Stock Trade (iOS)

An iPhone app for looking up stocks, following favorites and practising trades with a virtual wallet. Built with SwiftUI.

| Home | Stock details | Trade | News |
|---|---|---|---|
| <img src="docs/images/home_page.png" alt="Home screen with portfolio and favorites" width="200"> | <img src="docs/images/stock_page.png" alt="Microsoft stock page with hourly price chart" width="200"> | <img src="docs/images/trade_page.png" alt="Trade sheet for buying and selling shares" width="200"> | <img src="docs/images/news_page.png" alt="News list for a stock" width="200"> |

There is also a web version: [StockSearch](https://github.com/dreddyyerram/stocksearch).

## Features

- **Search** for a stock, with suggestions as you type
- **Portfolio** showing net worth, cash balance and the current value of each holding
- **Favorites** list with live prices
- **Stock details** with price, hourly and historical charts, statistics, company information and peers
- **Insights** on insider sentiment, analyst recommendations and earnings surprises
- **Trading** of virtual shares, with checks on your balance and holdings
- **News** for each company, with sharing to X and Facebook

## Built with

- SwiftUI, with separate models, views and view models (MVVM)
- Alamofire for network requests and SwiftyJSON for parsing
- Highcharts, shown in a web view, for the charts
- A Node.js API that supplies [Finnhub](https://finnhub.io) market data and stores the portfolio and favorites in MongoDB

## Running it

You need Xcode with the iOS 17.2 SDK or later, and CocoaPods.

```bash
pod install
open "Stock Search.xcworkspace"
```

The app expects the Node.js API at `http://localhost:3000/api`. The API is not part of this repository. To use a different address, change `baseUrl` in `Stock Search/Constants/constants.swift`.

## Project structure

| Folder | Contents |
|---|---|
| `Stock Search/Models` | Data types for quotes, news, charts and more |
| `Stock Search/Services` | API requests |
| `Stock Search/ViewModels` | State for search, stock details, portfolio and favorites |
| `Stock Search/Views` | Screens and sheets |
| `charts/` | The Highcharts page shown inside the app |
