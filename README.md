# i.o.i-fornoobs
<html> lang=english 

  <description> Enforcing new way of learning how to day trade. No fees, No gimmicks. Including live stock charts so you are able to see the graph move in real time.

<head>
<title> Insights On Investments</title/head 

  background-color:#00880000
font size:14px
font-weight;BOLD
  
"prompt": "Stock market bar chart with glowing green bars rising upward on a pure black background, dark fintech aesthetic, a thin rising green line over the bars, high contrast, minimal and professional, no text",
  "resolution": "768x768",
  "negativePrompt": "text, watermark, numbers, blue, red, colorful"

tags = day trading, stocks, investing, education, finance, simulator
  image = (https://user.uploads.dev/file/cab460d396c63dbfa66cf2ceaa7efa0a.jpg)

ai = {import:ai-text-plugin}
comments = {import:comments-plugin}

// ------- GLOSSARY -------
// Each term has `term` and `def`. Add new ones below, keeping the same structure.
glossary
  stock
    term = Stock
    def = A unit of ownership in a company. When you buy a stock you own a tiny slice of that business and share in its gains and losses.
  share
    term = Share
    def = One unit of stock. A company divides itself into shares so that ownership can be bought and sold in small pieces.
  portfolio
    term = Portfolio
    def = The complete set of investments you own.
  broker
    term = Broker
    def = A company that executes buy and sell orders for you, usually in exchange for a commission or fee.
  exchange
    term = Exchange
    def = A marketplace where stocks are bought and sold, such as the New York Stock Exchange or NASDAQ.
  market-order
    term = Market order
    def = An order to buy or sell immediately at the current best available price. Fast, but the exact price is not guaranteed.
  limit-order
    term = Limit order
    def = An order that only fills at a price you set or better. You control the price but it may never fill.
  bid
    term = Bid
    def = The highest price a buyer is currently willing to pay for a stock.
  ask
    term = Ask
    def = The lowest price a seller is currently willing to accept for a stock.
  spread
    term = Spread
    def = The difference between the bid price and the ask price. It is the built-in cost of trading.
  volume
    term = Volume
    def = The number of shares traded during a period. High volume means lots of market activity.
  volatility
    term = Volatility
    def = How much and how quickly a price moves up and down. High volatility means big, fast swings.
  liquidity
    term = Liquidity
    def = How easily a stock can be bought or sold without moving its price.
  candlestick
    term = Candlestick
    def = A chart shape that shows a stock's open, high, low and close for a single period of time.
  day-trading
    term = Day trading
    def = Buying and selling a stock within the same trading day, closing every position before the market closes, to profit from short-term price moves.
  swing-trading
    term = Swing trading
    def = Holding a stock for a few days to a few weeks to ride a price trend.
  position
    term = Position
    def = The number of shares you currently hold in a stock.
  position-sizing
    term = Position sizing
    def = Deciding how much of your money to put into a single trade. Good position sizing protects your account from one bad trade.
  stop-loss
    term = Stop-loss
    def = An order that automatically sells a stock when it falls to a price you set, capping your loss.
  take-profit
    term = Take-profit
    def = An order that automatically sells a stock when it reaches your target profit price.
  margin
    term = Margin
    def = Money borrowed from your broker to buy more stock. It magnifies both gains and losses, and can push you into debt if a trade goes badly.
  diversification
    term = Diversification
    def = Spreading your money across many different investments to reduce the impact of any single loss.
  etf
    term = ETF
    def = A fund that bundles many stocks together and trades on an exchange like a single stock. A cheap way to get instant diversification.
  index-fund
    term = Index fund
    def = A fund that tracks a whole market index, such as the S&P 500.
  pe-ratio
    term = P/E ratio
    def = A stock's price divided by its earnings per share. A rough measure of how expensive a stock is compared to its profits.
  bull-market
    term = Bull market
    def = A period when market prices are generally rising.
  bear-market
    term = Bear market
    def = A period when market prices are generally falling, usually by 20 percent or more.
  short-selling
    term = Short selling
    def = Borrowing shares to sell them now, hoping to buy them back cheaper later and keep the difference.
  paper-trading
    term = Paper trading
    def = Practicing trades with fake money and simulated prices. Zero financial risk, all the learning.
  blue-chip
    term = Blue chip
    def = A large, well-established, financially stable company.
  dividend
    term = Dividend
    def = A portion of a company's profits paid out to its shareholders, usually quarterly.

// ------- LESSONS -------
// Each lesson has title, tagline, minutes, intro (a paragraph) and a points list.
// Keep text free of square and curly brackets.
lessons
  what-is-day-trading
    title = What Is Day Trading?
    tagline = The fast lane of the market, and why most beginners lose money in it.
    minutes = 6
    intro = Day trading means buying and selling a stock within the same trading day, closing every position before the market closes. Done well it can be profitable, but it is a skill, not a lottery ticket. Studies show the majority of day traders lose money, especially in their first year.
    points
      Day traders profit from small, quick price moves rather than long-term company growth.
      Every position is closed by the end of the day, so traders go home flat and avoid overnight risk.
      The math is harsh: every trade costs fees and spreads, and you must win more than you lose.
      You are competing against professionals with faster tools, faster data and far more capital.
      Start by paper trading for months before risking a single dollar of real money.
  how-the-market-works
    title = How the Stock Market Works
    tagline = Exchanges, brokers and orders, the plumbing behind every trade.
    minutes = 7
    intro = The stock market is a giant electronic marketplace where buyers and sellers meet. You do not trade with a company directly. You trade shares with other investors, through a broker, on an exchange like the NYSE or NASDAQ.
    points
      An exchange simply matches buy orders with sell orders and records every trade.
      Your broker is the middleman that connects you to the exchange.
      Two prices exist for every stock: the bid, what buyers will pay, and the ask, what sellers want.
      Market orders fill instantly at the current price. Limit orders wait until the price reaches your level.
      When you buy, you pay the ask price. The spread between bid and ask is the market's built-in fee.
  reading-charts
    title = Reading Charts and Candlesticks
    tagline = Learn to see what a stock's price history is telling you.
    minutes = 8
    intro = Charts are the day trader's map. The most useful building block is the candlestick, a small shape that shows a stock's open, high, low and close for a single period of time.
    points
      A candlestick has a body, from open to close, and wicks showing the high and low of the period.
      A green body means price closed higher than it opened. A red body means it closed lower.
      Support is a price level where a stock tends to stop falling. Resistance is where it tends to stop rising.
      Volume shows the conviction behind a move. Breakouts on heavy volume are far more trustworthy.
      Trends: higher highs with higher lows is an uptrend. Lower lows with lower highs is a downtrend.
  risk-management
    title = Risk Management First
    tagline = The single most important skill in trading. Surviving is how you stay in the game.
    minutes = 8
    intro = Most new traders do not lose because their strategy is bad. They lose because they risk too much on a single trade. Risk management is about making sure no single loss can ever hurt you badly.
    points
      The 1% rule: never risk more than 1% of your account on a single trade.
      Always place a stop-loss before you enter a trade, and never widen it to give yourself more room to lose.
      Position sizing means choosing how many shares to buy so your planned loss stays at 1%.
      Expect losing trades. Even good strategies win less than half the time.
      Never add to a losing position to average down. It doubles the risk you originally planned for.
  strategies
    title = Common Day Trading Strategies
    tagline = Scalping, momentum, breakouts and mean reversion, the four classic styles.
    minutes = 7
    intro = Day traders tend to use a handful of well-known strategies. The strategy matters less than the discipline behind it: pick one, practice it in the simulator, and master it before moving on.
    points
      Scalping: taking many tiny profits over seconds to minutes, relying on speed and volume.
      Momentum: riding a stock that is moving strongly in one direction with heavy volume behind it.
      Breakout: buying when price breaks above a resistance level on high volume.
      Mean reversion: betting that an overextended price will snap back toward its average.
      Whichever style you choose, test it on simulated or historical data before risking real money.
  investing-fundamentals
    title = Investing Fundamentals
    tagline = The patient, evidence-backed way to build wealth over years.
    minutes = 6
    intro = You do not have to day trade to grow money in the stock market. Long-term investing, buying solid companies or low-cost index funds and holding them for years, has historically been the most reliable way to build wealth.
    points
      Time in the market beats timing the market. Consistent contributions matter more than clever entries.
      Low-cost index funds such as the S&P 500 give you instant diversification in one purchase.
      Diversify across companies, sectors and countries to soften any single loss.
      Dollar-cost averaging means investing a fixed amount on a schedule, whatever the price, to smooth out market swings.
      Compounding: an average return of 7% a year roughly doubles your money every ten years.
