_Notes_
* performance refers to the +/- earnings of the user/portfolio/stock_
* (stretch) Could add a /portfolio/id/history route to show all transactions under that portfolio
* ? following a value means maybe/optional

**GET**

* / 
  * data: `{username}`

* /stocks _Note: not a router view, just the API call for getting fetch request of stock data_
  * data: `{stocks: [{name, currentValue}]}`

* /leaderboard  
  * data: `{username, leaders: {username, portfolioName, performance}}`

* /portfolios
  * data: `{username, portfolios: [{name, value, stocks: [{symbol, value}]}]}`

* /portfolios/id  _Note: we should use intraday, daily, weekly in request body for correct time interval_
  * data: `{username, portfolioCapital, portfolioPerformance: [{date, performance}], userStocks: [{symbol, currentvalue, stockPerformance}]}`

* /portfolios/id/transaction 
  * data `{username, portfolioCapital, stock: [{name, time, value}]}`

**POST**

* /portfolios
  * data: `{name}`

* /portfolios/id/transaction _Note: action => buy, sell, etc._
  * data: `{stock: {symbol, value}, quantity, action}`

* /login
  * data: `{email, password}`

* /register
  * data: `{email, name, password}`

**DELETE**
* /portfolios/id
  * data: `{}`


