# User stories

## As a logged in user:

* I can create a portfolio

GET /portfolio/new,  POST /portfolio

* When creating a portfolio, I can 
  * add up to 10 stocks
  * see the stock price, and link to stock info (/stock/id)
  * specify the amount of each stock
  * cancel creation
  * see how much money is left after each added stock

GET /portfolio/new
 
* when visiting a portfolio, I can buy stocks/sell stocks

GET /portfolio/id, POST /portfolio/id

* when visiting a portfolio, I can see it's performance, value, stocks.

GET /portfolio/id

* when visiting a portfolio, I can enter a time range, and see the portfolios performance over that period.

GET /portfolio/id

* I can delete any portfolio

DELETE /portfolio/id

* I can logout from navbar of any page


## As any user: 
* I can view stock information (history, price)

GET /stock/id

* I can view a trading leaderboard

GET /leaderboard

* I can register from the navbar of any page

GET /user/register, POST /user

* I can login from the navbar of any page

GET /user/login, POST /user/login
