* Combined Chief Risk and Compliance Officer (CRCO)
* Investment Banking Risk Modeler
* Quantitative Analysis and Technology Team
* IMM - internal Model Methods
* Fallback Models - are models which are used in case of crisis like Covid-19 time
* Conterparty credit risk - risk that your conterparty fails to meet the obligations (I have a document)
* Conterparty credit exposure calculation according to Basel 3 and CRD4 (Capital Requirements Directive (CRD) IV) ( I have a doc)
* FINMA(Swiss Financial Market Supervisory Authority), PRA(Prudential Regulation Authority, UK), and SEC (The U.S. Securities and Exchange Commission)
* Here, “backtesting” refers to comparing of the model’s output against realized values.
* For VaR Basel states the methodology! WHICH??? HOW??



1. [PCA](https://github.com/PankoAliaksandr/Project-WQU-ML-PCA_R-Shiny/blob/master/Detailed%20Explanation%20of%20PCA.pdf)
2. [Logistic Regression](https://github.com/PankoAliaksandr/Quantitative-Risk-Model-Developer-Position/blob/master/Logistic%20Regression.docx)
3. [VaR and ES](https://github.com/PankoAliaksandr/Knowledge-DataBase-Hard-Skills/blob/master/Var%20and%20ES.pdf)
4. [Portfolio Variance Proof](https://github.com/PankoAliaksandr/Knowledge-DataBase-Hard-Skills/blob/master/PortfolioVarianceProof.pdf)
5. [Conditional Multivariate Distribution, Copulas etc](https://github.com/PankoAliaksandr/Quantitative-Risk-Model-Developer-Position/blob/master/Aliaksandr_Panko_Assignment.pdf)
6. [MLE - maximum likelyhood estimator](https://github.com/PankoAliaksandr/Knowledge-DataBase-Hard-Skills/blob/master/MLE.pdf)


PRice the risk,
market risk  + credit risk model 
model performance monitoring
backtesting of models
credit risk capital model example
regulatory reprorting 
every quater
data driven models
specific tools takes previous trades rolls backs trades 
C# tool document, validate, key features, drivers,

equity options drivers
set up backtesting, onboard test to swiss platform C#,R
finacial products, key parameters, interest rate swap key drivers
F# 
derivatives: futures, options, swaps
point out SAP experience


# VaR backtesting
* There is Basel standard
* Backtesting should be done at least quarterly
## Algorithm
1. Assume today is the end of a quarter, so new backtesting is required. There is a model which is currently in use, at this point no need to adjust it, just validate.
2. Get the most recent twelve months of profit&loss data. This yields approximately 250 daily observations.
3. For each of those 250 days, compute the 1-day 99% VaR. computed the day before
4. For each of those 250 days, the backtesting procedure will compare the bank profit&loss with the 1-day 99% VaR computed the day before. Each day for which the loss is greater than the VaR will create
an “exception”. The assessment of the quality of the VaR model will be based on the
number of exceptions in the twelve month period under study