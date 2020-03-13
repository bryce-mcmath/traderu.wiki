# User stories

## As a logged-in user:

* When visiting any page
  * In the navbar:
    * I can logout
    * I can see my username

* When visiting login (GET /login)
  * I am redirected to /

* When visiting register (GET /register)
  * I am redirected to /

* When visiting the homepage (GET /)
  * I can see a link to create a portfolio ( => GET /portfolio/new)
  * I can see a snippet of the leaderboard
  * I can see a link to the leaderboard
  * I can see a list (dropdown or static) of my portfolios
  * I can see a link to each of my portfolios (To decide: delete option from here or only on select)
  * I can see my rank ?

* When creating a portfolio, I can (GET /portfolio/new, POST /portfolio)
  * add up to 10 stocks
  * see the stock price, and link to stock info (/stock/id)
  * specify the amount of each stock
  * cancel creation
  * see how much money is left after each added stock
  * See an error message if buying more than my current money
 
* when visiting a portfolio, (GET /portfolio/id, POST /portfolio/id)
  * I can see my total free money available, starting date
  * I can see stocks in my portfolio, with amounts and worth listed for each
  * I can see my portfolios value, starting value, (Stretch: and value over time)
  * I can see a list (ex. dropdown, sidebar) of available stocks
  * I can select a stock to purchase
  * I can enter a time range, and see the portfolios performance over that period. 
  * (Stretch: I can click on an analyze button, and see all the graphing and data options. Maybe new route /portfolio/id/data)
  * I can delete any portfolio (DELETE /portfolio/id)
  * When I have selected a stock, 
    * I can see it's price (Stretch: I can see it's price history?)
    * I have a form to increase amount I am buying. 
    * I cannot increase stocks to be worth more than my free money
    * I have a buy and cancel button. (Buy => POST /portfolio/id with fetch/axios)

* When visiting a stock (GET /stock/id)
  * I can see the stocks name, value, history
  * I can see the popularity
  * (Stretch: link to analytics /stock/id/data)

* When visiting all stocks (GET /stock)
  * I can see a list of all tradable stocks
  * I can see the stocks most recent values
  * I can click a link to any one stock ( => /stock/id)

* When visiting the leaderboard (GET /leaderboard)
  * I can view a trading leaderboard of the most successful portfolios
  * (Stretch: All the graph options)
  * (Stretch: I can view a location graph of who is doing best in my area (deck.gl))

## As a logged-out user: 

* When visiting any page
  * I can see a login and register option in navbar ( => GET /login, GET /register)

* When visiting login (GET /login, POST /login)
  * I can see a login form for email, password
  * If I unsuccessfully login, I see an error message 
  * If I successfully login, I am redirected to /

* When visiting register (GET /register, POST /register)
  * I can see a registration form for email, name, password, password confirmation
  * If I unsuccessfully register (invalid email or password), I see an error message 
  * If I successfully register, I am redirected to / (Or /porfolio/new, or maybe / with a msg leading to make a new porfolio)

* When visiting the homepage (GET /)
  * I can see a list (ex. dropdown, sidebar) of available stocks
  * When I select stock, I can see its value, history (Stretch: popularity?)
  * I can see a link to the stock (=> GET /stock/id)
  * I can see leaderboard (top few, smaller, with link to /leaderboard)

* When visiting a stock (GET /stock/id)
  * I can see the stocks name, value, history
  * I can see the popularity
  * (Stretch: link to analytics /stock/id/data)

* When visiting all stocks (GET /stock)
  * I can see a list of all tradable stocks
  * I can see the stocks most recent values
  * I can click a link to any one stock ( => /stock/id)

* When visiting the leaderboard (GET /leaderboard)
  * I can view a trading leaderboard of the most successful portfolios
  * (Stretch: All the graph options)
  * (Stretch: I can view a location graph of who is doing best in my area (deck.gl))
