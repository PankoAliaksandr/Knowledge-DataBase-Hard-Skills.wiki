| Table Column              | Why to include
|
| ----------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| TickerName              | For each ticker find and analyse these questions  
|                                                                                                             
| DateTimeZone            | Different tz lead to problems with merge by date                                                                                                               |
| ReturnsCurrency         | portfolio and  benchmark must have the same currency, moreover, due to exchange rate wrong currency creates huge error                                         |
| ReturnsScale(%or value) | returns in % are 100 times higher and give much higher volatility                                                                                              |
| ReturnsPeriodicity      | 2000-01-01 can store daily, monthly and yearly returns (all returns must be consistent)                                                                        |
| MarketValueCurrency     | Wrong currency changes exposure, hence, risk and returns data are wrong                                                                                        |
| NA number               | NA are always source of errors. Make sure you treat them correctly. Substitution with 0 sometimes lead to bias (e.g. correlation calculation).  Think carefuly |
| ActualStartDate         | This info helps to get overview. Sometimes, dummies are used instead of actual values (like 0 values)                                                          |
| ActualEndDate           | Moreover, you need to define which dummy/default value is in our case                                                                                          |
| NumberObservations      | Almost everytime there is mimimal number of observation required to make meaningful conclusion      