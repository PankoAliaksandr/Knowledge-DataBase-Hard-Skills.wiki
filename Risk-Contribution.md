# Introduction
If one wants to manage risk, one needs to understand risk sources and be able to measure the risk. The company's portfolio cosists of many smaller portfolios, which correspond to financial structure of a company. FAP (Finance Abteilung Portfolio Management) is a part of the company's finace stucture. This research project is aimed at finding out (for each FAP portfolio) risk contribution to the whole FAP portfolio and getting risk budget utilization in percentage.

![RC](https://github.com/PankoAliaksandr/Project-Portfolio-Risk-Contribution/blob/master/RC.jpg)

# Research Questions
There are 3 main research questions:
1. For each FAP portfolio find out the risk contribution to the portfolio
2. For each FAP portfolio find out the utilization of the risk budget
3. For the whole FAP portfolio find out the utilization of the risk budget and the total contribution of FAP to the whole portfolio risk

# Literature Review
The literature review showed that there is a standard way to calculate a single asset contribution to the risk. However, the main problem is Covariance Matrix estimation. The method and covariance matrix estimation technique are described in Methodology section.

# Methodology
1. First of all, the universe (the set of all required portfolios) should be defined.
2. Portfolios returns and weight of each portfolio in FAP and Total firm's portfolio returns are required.
3. Apply "Asset Contribution to Risk" formula to get each portfolio contribution to total portfolio.
4. Calculate target portfolio risk budget utilization using "Risk budget utilization" formula.

Now in details.

## The Universe
1. Stocks: There are 6 stocks portfolios
2. FI: There are 6 fixed income portfolios
3. MS: There are 7 manager selection portfolios. China A-Shares and EM are aggregared (each contains 4 shares)
4. OP: There is 1 aggregated opportunity portfolio, which consists of 4 opportunities
5. FX: There is 1 aggregated currency trading portfolio
6. Hedging: There is 1 aggregated hedging portfolio
7. Total: Contains total firm's returns

## Data
* Currectly, the research period is **from 2017-01-01 to 2020-03-01** 
* For each portfolio in the Universe daily cummulated returns and the corresponding weigh (of this portfolio in the total portfolio) for the period are available. Details for returns are in the picture above.
*  Exception is hedging: here only monthly data are available

### Data Scource
* Returns, weights and risk budget data are stored in the firm's database.
* There are many types of returns and weights: Cumulative, MTD, YTD in Local/ CHF Currency...
* To get the required ID-s 2 performance reports are used:

### Validate data
The data potentially contain the next pitfalls:
1. Time-zones in Dates
    * Working with several regions one can face an issue with dates, since closing dates may differ (USA VS Asia). 
    * Make sure dates are indeed correct, otherwise daily returns could actually correspond to another day
    * In our project **dates are already synchronized**. (confirmed by operations team)
2. Daily returns are not available. 
    * Cumulative returns are available **[used for all except of hedging]**
    * Monthly returns are available **[used for hedging]**
    * Make sure to convert it correctly to daily ones. **[All cumulative returns are converted to normal returns]**
    * Account for different periodicity **[Calculating CovMa for hedging monthly returns for all assets are used]**
3. Are returns in %, bps or as value ? Make sure to convert all returns to a right scale
    * In our porject **trading and hedging returns are in bps, others are in %**
    * **All returns are converted to values**
4. Some portfolios does not exist for 5 year (maybe, only 2 years).
    * Pay attention to NA. Treat them correctly calculating CovMa
    * Moreover, if monthly scale is used 2Y = 24M and it is fairly not enough to reliable estimate CovMa
5. Portfolios in the Universe
    * Some portfolios are aggregated.
    * Include **either** aggregated **or** constituencies (not both together).
6. Check weights of each portfolio.
    * Make sure that the used weights sum up to 1 and appears feasible.
    * **Weights are normalized to FAP universe** (excl. trading and hedging, these two have weight = 1)
    * During the aggregation (for EM, ChinaA and Opportunities) new weight = sum(weights old). For returns **weights are normalized to 1**.
7. Merging dates make sure the dates are valid
    * No gapes after INNER JOIN
    * No NA because of different dates during merge
    * For hedging (expecially) and trading monthly returns are stored with **non-business dates**! Last business date is required.
8. Check portfolio returns currency.
    * Local currency can lead to completely different returns
    * In our project reports say the data **are in LOCAL currency**

9. Check data types for each time-series, make sure the types are correct.
    * All time-series have been controlled. Returns are stored as value and weights are normalized where required.
    * In R script each function has input parameter type class check



## Asset Contribution to Risk Calculation
Asset contribution to a portfolio risk obviously depends on it's weight in the portfolio and the correlation structure. It is also possible that contribution to risk is negative, meaning that it is better to hold more of this asset.

Let us start from Marginal Contribution to Risk (MCRT):
![MRC](https://github.com/PankoAliaksandr/Project-Portfolio-Risk-Contribution/blob/master/MRC.png)
* Contribution = MCTR * weight. 
![RC](https://github.com/PankoAliaksandr/Project-Portfolio-Risk-Contribution/blob/master/RC_formula.PNG)
* Note if you sum the asset contributions it gives the total portfolio standard deviation.

## Risk budget utilization
* Every portfolio in this project has a benchmark.
* Risk Budget(RB) is defined in the same way as the tracking error.
* Ex. Risk budget 5% means that a portfolio tracking error must be less or equal than 0.05.
* If RB is 5% and TE = 0.025 this means that RB is utilized at 50% level.

# Implementation

## Covariance Matrix Calculation
* A firm has data for it's portfolios returns, but only for dates, when the firm actually had a portfolio. For the other dates no data are available.
* This leads to the issue with the covariance matrix estimation. On the one hand it is better to use more time when possible, when on the other hand some time-series are simply short. So the question here is how to approach this issue. There are several options:
1. omit all rows with NA. This means that **ALL** time-series are shorted, leading to the loss of information.
2. replace NA with mean value of presenting data. This, however, does not really reflect the movement.
3. replace NA with bootstraped values. This is also tricky for time-series with structural breaks and trends. 
4. calculating covariance use long time-series if possible and for short ones use shorted version of others. This option could also be dangerous, since potentially could lead to inconsistent results if the difference in covariance structure comes mostly from omitted observations.

* In this project the 4th approach is used. Since all portfolios have at least 2 years of data, this should not lead to significant bias.
* Moreover, since for hedging only monthly data are available (currently monthly observations are used)
* However, it would be also greate to test other approaches to compare the difference.

## Retruns and Weights

### Scale
* Cumulative Returns are in percent
* Hedging and Trading are in basis points (bps)
* All should be converted in values
![CumRet](https://github.com/PankoAliaksandr/Finance/blob/master/CumRet.PNG)

### Periodicity Problem
* Cumulative monthly (daily are also available, but currently not used) returns and the corresponding weights are used for all portfolios except of hedging.
* For hedging MTD (just monthly return in bps) is used
* This means that to calculate the covariance matrix I need to treat hedging portfolio separately: use all available data for the others and monthly (for all) to calculate covariance with hedging.
### Weight for hedging and trading Problem
* For **FX trading and hedging** there are only returns and no weights (since there is overlay, obviously). However, these two portfolios use all the money, so the weights should be ones.
* Explanation: **how it is possible that the weights are ones???** FI, Equities and Manager Selection portfolios use real money (the part of all total firm's assets), when these two operate with currecny forwards (FRA-s). This means that return is calculated as  Net Profit / Total Assets. Here Total Assets are with weight 1.
### Data availability Problem
* Moreover, the third question required the data for **ALL** firm portfolios, since this is the only one way to calculate risk contribution of FAP to the total portfolio (taking into consideration diversification benefits (CovMa)

### Local currency problem
The company has several internationally distributed portfolios. The task is to know each portfolio risk contribution. There are 2 types of return time-series available:
1. In local currency
2. In domestic CHF
The question: "Which time-series should be used to calculate RC correctly?
* The answer is **LOCAL**
* Why it is so?
* Currency risk can be (and actually) hedged by a hedging portfolio
* Using local currency, only portfolio repromance matters.
* Otherwise, it is impossible to separate bad management from FX risk.
* Note: initially I thought other way around :)

## How to find risk contribution of FAP to the whole company?
* Way 1(inefficient but reliable):
   * Collect all time-series for all company's portfolios and repeat the calculations
* Way 2(smart):
   * Having all the data for FAP, it is possible to calculate FAP portfolio total return and total weight at each time point.
   * At the same time total company's return is available. Calculating the "others" part as (All - FAP) missing returns and weights are obtained.
   * Repeat RC calculation for FAP and Others and get the risk contribution to the whole company risk.

## Required Libraries
1. RODBC
2. readr
3. data.table
4. xts
5. PerformanceAnalytics
6. corrplot

## Alrogithm

1. Execute SQL query which gets portfolios cumulative returns and weights for each date in required period
2. Split data into 2 sets: Returns and Weights.
3. Convert data to wide xts format. Make sure the value is of numeric type.
4. Convert cumulative Returns to normal returns
5. Alanyze time-series to get number of NA
6. Use **StdDev()** function from **PerformanceAnalytics** package to get the component contributions to risk. Use parameter `use = "pairwise.complete.obs"`
5. Visualize results using barplot(), since contribution can be negative.
6. Calculate risk budget utilization.
7. Make interactive research instrument

## Interactivity
* To let the user dinamically change parameters like start date and end date output is represented as Excel file
* This was done since Excel solution is used in Asset Allocation team. Using the same framework makes the poduct much simpler to understand and use together with the existing one.
* R delivers correlation matrix, tracking errors and weights to excel, where Risk Contributions are calculated and visualized by VBA function.
* R also provides visualization and risk contributions. This make it possible to compare both results (cross-check)

![Excel](https://github.com/PankoAliaksandr/Project-Portfolio-Risk-Contribution/blob/master/Excel.PNG)

![connections](https://github.com/PankoAliaksandr/Project-Portfolio-Risk-Contribution/blob/master/TablesConnections.png)

# References:
1. [Risk Atribution in a Portfolio](https://blog.thinknewfound.com/2014/07/risk-attribution-in-a-portfolio/)
2. [Covariance with NA](http://bwlewis.github.io/covar/missing.html)
3. Documents in Code folder


# The task description
Assume the weights in firma's portfolio are given: 0.125 to Equity, 0.5 to FI and 0.375 to Manager Selection portfolios.
How to find weights of Equity and FI in new partial portfolio (without Manager Selection portfolio)

## Answer and Proff
new weights = old weight / sum of old weights of remaining constituents

# Type of Risks
* **Systematic risk** aka “undiversifiable risk,” “volatility” or “market risk”. Systematic risk refers to risk affecting the entirety of the market or a segment thereof. This type of risk is distinguished from unsystematic risk, which impacts a specific industry or security.
* **Unsystematic Risk** is diversifiable risk
* **Systemic risk** is the possibility that an event at the company level could trigger severe instability or collapse an entire industry or economy. Systemic risk was a major contributor to the financial crisis of 2008. Companies considered to be a systemic risk are called "too big to fail." This type of risk especially relevant for banking

# Coefficients
* **Alpha** is excess returns (Portfolio Return - Benchmark Return)
* **Beta** coefficient is a measure of the volatility, or systematic risk, of an individual stock in comparison to the unsystematic risk of the entire market. 

1. For a portfolio calculate **Alpha** = Ret_portf - Ret_BM
2. Calculate standard deviation of this new time-series. This is the **Tracking Error (TE)**
3. The **Risk Bugdet (RB)** is defined as a percent (say 5%). This means that it is not allowed to have the TE more than this RB.
4. It is important to know how much RB is utilized (say 3.5% out of 5%)
