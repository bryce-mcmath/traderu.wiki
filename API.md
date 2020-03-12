Alpha vantage has 5 req/min, 500 req/day recommendation, they probably throttle after that.
I'm thinking we start with tracking 100 top stocks. We update our DB at open and close, using some sort of timing function to make rolling requests for the 100 stocks over 20 minutes before open and after close. 

For the top 100 stocks, I think we need to think of criteria and keep them static going forward. Dynamically choosing a top 100 would potentially stop tracking stocks that exist in a portfolio. [Robinhood](https://robinhood.com/collections/100-most-popular) might be a good reference to use, since they are the stocks people seem to like to play around with.
