_Notes_
* performance refers to the +/- earnings of the user/portfolio/stock_
* (stretch) Could add a /portfolio/id/history route to show all transactions under that portfolio
* ? following a value means maybe/optional

**GET**

* / 
  * data: `{username, leaders: {username, performance, portfolio: [{name, stocks: []}, userRank?, stocks: [{symbol, value}]}`
* /login  
  * data: `{}`
* /register 
  * data: `{}`

* /leaderboard  
  * data: `{username, leaders: {username, +/- score}}`

* /stock  
  * data: `{username, stocks: [{symbol, value}]}`
* /stock/id  
  * data: `{username, stock: {symbol, currentValue, history: [{date, value}]}}`

* /portfolio
  * data: `{username, portfolios: [{name, value, stocks: [{symbol, value}]}]}`

* /portfolio/id  
  * data: `{username, portfolioCapital, portfolioPerformance: [{date, performance}], userStocks: [{symbol, currentvalue, stockPerformance}], stocks: [{symbol, value}]}`
* /portfolio/new
  * data: `{username, initialCapital}`

**POST**

* /portfolio
  * data: `{stocks: [{symbol, quantity}]}`

* /login
  * data: `{email, password}`

* /register
  * data: `{email, name, password}`

**PUT**
* /portfolio
  * data: `{stocksPurchased: [{symbol, quantity}], stocksSold: [{symbol, quantity}]}`

**DELETE**
* /portfolio/id
  * data: `{}`


