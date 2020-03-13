# User stories

## As a logged-in user:

* When visiting any page
  * In the navdrawer:
    * I can logout
    * I can see my username
    * I can see portfolio link
    * I can see transaction link
    * I can see leaderboard link
    * I can see settings link (stretch)
  * At the bottom of screen
    * I can see an info button (link to /)
    * I can see a transaction button
    * I can see a portfolio button
    * I can see a leaderboard button

* When visiting root (GET /)
  * I can see an about/info static page
  * In the flow of the page, I can click a view stocks button
  * In the flow of the page, I can click a signup button
  * When I click to view stocks, a side view slides in of all stocks

* When creating a portfolio, I can (POST /portfolio)
  * I can see a form in a modal
  * I can enter a portfolio name
  * I can choose to make it public or private (stretch)
  * When I create the portfolio, I am redirected to /portfolio/id

* When making a transaction (GET /portfolio/id/transaction)
  * I can search for stocks (autocomplete stock name)
  * I can see a graph of the selected stock
  * I can see the price of the selected stock
  * I can set the quantity to buy of the selected stock
  * I can see the total price of the quantity of stock I have selected
  * I can place an order
  * I can see my available funds
  * When I on the stock graph, a side view slides with more information on the stock
  * I can select price type (stretch)
  * I can select a limit amount (stretch)
  * I can select duration (stretch)

* when visiting my portfolios, (GET /portfolios)
  * I can see up to two graphs of my portfolios
  * I can click a slider to set a portfolio to active/inactive
  * I can click a link on each portfolio to /portfolios/id
 
* when visiting any portfolio, (GET /portfolios/id, POST /portfolios/id)
  * I can see a graph of the portfolios value over time
  * (Stretch: I can click on an analyze button, and see all the graphing and data options. Maybe new route /portfolio/id/data)
  * I can see leaderboard stats
  * I can see a breakdown of stocks in the portfolio

* when visiting a portfolio I own, (GET /portfolios/id, POST /portfolios/id)
  * I can see a graph of the portfolios value over time
  * (Stretch: I can click on an analyze button, and see all the graphing and data options. Maybe new route /portfolio/id/data)
  * I can see leaderboard stats
  * I can see a breakdown of stocks in the portfolio (over time and current)
  * I can delete the portfolio (DELETE /portfolio/id)
  * I can see a public or private slider (stretch)
  * I can switch portfolios (stretch)

* When visiting the leaderboard (GET /leaderboard)
  * I can view a trading leaderboard of the most successful portfolios (stretch: only public)
  * (Stretch: All the graph options)
  * (Stretch: I can view a location graph of who is doing best in my area (deck.gl))

## As a logged-out user: 

* When visiting any page
  * In the navbar
    * I can see a register button
    * I can see a login button
    * I can see a leaderboard button

* When I click login
  * I can see a login form for email, password, name in a modal
  * If I unsuccessfully login, I see an error message 
  * If I successfully login, I am redirected to /portfolios

* When I click register 
  * I can see a registration form for email, name, password, password confirmation
  * If I unsuccessfully register (invalid email or password), I see an error message 
  * If I successfully register, I am redirected to /portfolios

* When viewing a stock (clicking a stock from stocks view/ transaction graph click)
  * I can see the stocks name, value, history
  * I can see the popularity ? (stretch)

* When viewing all stocks (from info page)
  * I can see a list of all tradable stocks
  * I can see the stocks most recent value
  * I can click on any one stock to open more info (same page)
  * I can search for stocks (stretch)

* When visiting the leaderboard (GET /leaderboard)
  * I can view a trading leaderboard of the most successful portfolios (stretch: public only)
  * (Stretch: All the graph options)
  * (Stretch: I can view a location graph of who is doing best in my area (deck.gl))
