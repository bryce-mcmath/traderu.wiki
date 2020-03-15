**General Notes**
* performance refers to the +/- earnings of the user/portfolio/stock
* (stretch) Could add a /portfolio/id/history route to show all transactions under that portfolio
* ? following a value means maybe/optional

## GET

* / 
  * sent data: `{session info}`
  * return data: `{user}`

* /stocks
  * return data: `{stocks: [{symbol, name, currentValue, performance}]}`

* /stocks/:symbol
  * return data: `{symbol, name, history: [{date, price}], currentValue}`

* /leaderboard
  * return data: `{rankings: [{username, portfolioName, performance}]}`
  
* /leaderboard/:portfolio_id
  * return data: `{rankings: [{username, portfolioName, performance}]}`

**Note: `rankings` is only the ranking of the corresponding portfolio and the ones immediately above and below it ^**

* /portfolios
  * sent data: session
  * return data: `{portfolios: [{portfolio_id, name, value, stocks: [{symbol, value}]}]}`

* /portfolios/id
  * sent data: `{interval}` + session
  * return data: `{portfolioValue, portfolioCash, portfolioPerformance: [{date, value}], userStocks: [{symbol, currentValue, stockPerformance}]}` 
  * Data for cool Sankey???

* /portfolios/:id/stock-transaction 
  * sent data: session
  * return data: if !loggedIn: status: 403 etc.

**Note: use stocks/:symbol axios call when user searches for a stock ^**

## POST

* /portfolios
  * sent data: `{name}` + session
  * return data: `{}`

* /portfolios/:id/stock-transaction _Note: action => buy, sell, etc._
  * sent data: `{stock: {symbol, price}, quantity, action}`
  * return data: success or failure status code with msg

* /login
  * sent data: `{email, password}`
  * return data: `{user}` or failure msg and status code

* /register
  * data: `{email, name, password}`
  * return data: `{user}` or failure msg and status code

## DELETE
* /portfolios/:id
  * sent data: session
  * return data: success or failure code and msg

* /me (stretch - delete entire account)
  * sent data: session
  * return data: success or failure code and msg