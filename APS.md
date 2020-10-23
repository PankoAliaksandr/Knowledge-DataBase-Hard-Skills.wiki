# Project Description 
Each Portfolio Manager(PM) needs to optimize a portfolio to meet targets in risk and returns. Almost always a PM has a benckmark (BM). Only having a BM it is possible to decide if PM's performance is good or bad. A BM is normally some index (say, S&P500 for American market). In practice investment firms try to stick to a BM with some deviation to take under control (set a limit) idiosyncratic (diversifiable) risk.

Then the task of PM can be formulated like this: "For each asset from BM universe define deviation (relative weight) of this asset's weight from it's weight in BM in a way to meet risk and returns targets". Now the task is to define, which assets should be overweighted, which ones should be underweighted and the amplitude of this deviation.

The first question is normally answered with **signals concept**. A signal can be generated automatically by a quantitative system (using indicators like moving average ect.) or based on PM's opinion (which can be driven by, for example, news).
Let's name a signal as **conviction** to be consistent with the project naming convention. In general case a conviction has the range from -3 (strong sell) to +3 (strong buy), with 0 meaning "no opinion" or "the same as BM".

Worth to mention that the proportion of non-zero values shows, how "active" the investment fund is actually is. Some funds are saying that they are actively managed (and taking the corresponding fees), when in practice that are only 10%-15% active...

The second question (the amplitude) can be answered using an **optimization algorithm**, which calculates optimal weights in a way to optimize a target function meeting the set of constraints. This leads to the next 3 questions: "How to define a target function?", "Which constraints should be used?" and "Which algorithm can solve this optimization problem?"

There are several target functions that are frequently used:
* Mean-variance (portfolio has minimal risk for target returns)
* Minimun variance (portfolio has minimal possible risk, using a set of assets)
* Equal risk contribution (each asset should add the same portion of risk to the total portfolio risk)
* Target risk contribution (each asset should add the target risk value to the total portfolio risk)
* etc.

In the project **"Target risk contribution"** target function is used.

The optimization constraints in general case contain equalities and inequalities. An example of equality constraint is **zero net investment constraint**, which means that the sum of all relative weights is equal to 0 (pure long-short strategy w/o cash and leverage allowed). An example of equality constraint is upper and lower bounds for assets weights.

In the project the next constraints are used:
* zero net investment constraint
* lower and upper bounds
* target for the total portfolio tracking error (TE)
* upper limit for the leverage
* upper limit for the cash
* limit risk contribution for assets
* direction constraint: if a signal was positive, the corresponding asset must be overweighted and vice versa.

There are several optimization algorithms that can solve such optimization problem but in this project **SLSQP** sequential quadratic programming (SQP) algorithm for nonlinearly constrained gradient-based optimization (supporting both inequality and equality constraints). The documentation can be found [here](https://nlopt.readthedocs.io/en/latest/NLopt_Algorithms/)

In the project objective function is modified to achieve better mathematical properties, so one need to prove that new objective function is equivalent and that the algorithm is valid for these function and constraints. This is done on a separate wiki page.

The last step is a trade, which is done via Bloomberg terminal. Bloomberg is used as a data scource for assets prices, as a portfolio management tool (tracking a portfolio constituents and the performance) and lets execute a trade via connected brockers.

On separate pages there are:
1. Methodology (contains theoretical rationale)
2. Implementation Details




# Workflow Schemes
There are 3 laguages involved:
1. C#
2. R
3. SQL

## Big Picture
![Process](https://github.com/PankoAliaksandr/Project--APS--Portfolio-Oprimization-with-Risk-Contributions/blob/master/Upload_Workload_BigPick190320.png)
## C# part
![Upload C#](https://github.com/PankoAliaksandr/Project-Analyst-Portfolio-Synchronizer/blob/master/Upload%20C%23%20230120.png)
## C# and R connection (RunRCOFromAPS)
![RCORC#](https://github.com/PankoAliaksandr/Project-Analyst-Portfolio-Synchronizer/blob/master/RunRCOFromAPS_workflow.png)
## The Optimizer
![fRCOR](https://github.com/PankoAliaksandr/Project-Analyst-Portfolio-Synchronizer/blob/master/fRunRCO_workflow.png)


# Used Technologies:
1. library(RODBC): odbcDriverConnect, sqlQuery, odbcClose, sqlDrop, sqlSave
2. nloptr::nloptr
3. library(xlsx): write.xlsx, read.xlsx
4. expand.grid
5. library(ggplot2): ggplot, aes_string, geom_line, geom_point, theme, element_text, labs, geom_bar, position_dodge
6. library(graphics): plot, abline, legend, barplot, points, text, legend, barplot
7. readxl::excel_sheets
8. reshape::cast
9. dplyr::ntile
10. library(stats): runif, na.omit
11. DT::datatable
12. reshape2::melt

# Details:
* The optimization is done using **library(nloptr)** 
* code can be found [here](https://github.com/PankoAliaksandr/R-APS-Package)
* nlopr documentation can be found [here](https://nlopt.readthedocs.io/en/latest/NLopt_Introduction/)
* Formulation: [HowToUse](https://r-forge.r-project.org/scm/viewvc.php/*checkout*/pkg/vignettes/nloptr.pdf?revision=20&root=nloptr)
* source code in c [here](https://r-forge.r-project.org/scm/viewvc.php/pkg/src/nloptr.c?view=markup&root=nloptr)


# Questions to Discuss:
1. Data and data quality
2. Optimization objective function
3. Optimization constraints function
4. Optimization algorithm
5. Risk contribution methodology
6. Covariance matrix estimation (expecially, how to treat BM newcomers)
7. Validation of the optimal solution and robustness checks

# Data and data quality
Every day assets adjusted close prices are downloaded from Bloomberg. Using SQL relative and absolute daily returns are calculated. Absolute returns are used to calculate a portfolio total return and total BM return. Relative (to BM) returns are used in covariance matrix, which is used in risk contributions calculations and optimization. It is important to understand that the company is interested only in risk that comes from deviation from a BM. Optimal weights are also represented by deviations from the corresponding weights in a BM.

# Target Function:
The optimization in the project is done based on risk contribution. There are two possible objective function in such framework:
   * Optimize portfolio in a way that all assets have equal contribution to the whole portfolio risk. Here optimized function is the sum of pairwise squared difference between individual assets RC
   * Optimize portfolio in a way that all assets have predefined RC (targets). Then optimized function is the sum of pairwise squared difference between individual assets RC and target RC
![targets](https://github.com/PankoAliaksandr/Project--APS--Portfolio-Oprimization-with-Risk-Contributions/blob/master/target%20fun.PNG)

However, this formulation is not optimal from computational point of view. There is alternative formulation, which uses Lagrange duality principle.
![duality](https://github.com/PankoAliaksandr/Project--APS--Portfolio-Oprimization-with-Risk-Contributions/blob/master/duallity.PNG)

Simply speaking, to find a solution for initial minimization problem one can find maximum of Lagrange function. Sometimes it is more convenient. However, in this case it does not help. But what if we can find another optimization problem, solution to which also solves the initial problem? Note that the objective function mentioned above is nothing else but constant risk contribution: ![constriskcontr](https://github.com/PankoAliaksandr/Project--APS--Portfolio-Oprimization-with-Risk-Contributions/blob/master/constant%20risk%20contribution.PNG)

Now let us find new target function and a cosntraint. The start point is just general optimization problem. Solving the problem with Lagrange multiplier, one can get the set of conditions. From these conditions the objective function and the constraint can be derived like described below:
![deriveTarget](https://github.com/PankoAliaksandr/Project--APS--Portfolio-Oprimization-with-Risk-Contributions/blob/master/targetFunction.PNG)
* Why sum of log? Because 1/w must be positive and for each w_i
* Why MRC? Check formula for MRC (should be clear). It is also for each asset.
* Why constants are set as they are set? Because of our initial target constraint and the fact that a constant does not influence derivatives.
* Note: for risk contribution refer to Risk Contribution Project on my github

This idea was taken from [this doc](https://github.com/PankoAliaksandr/Project--APS--Portfolio-Oprimization-with-Risk-Contributions/blob/master/AnsatzMoch_https___neo.ubs.com_shared_d1zhkq2fO0_.pdf)


## Inequality constraints
1. Direction constraint: conviction should correspond to weight sign
2. TE-constraint: Overall portfolio should not exceed specified risk budget
3. max postive NetInvestment (Leverage): how much we cash can be borrowed additionally
4. max negative NetInvestemnt (Cash): how much cash can be in a portfolio
5. limit risk contribution of first (index position's)

## Equality constraints (if Leverage and Cash are not allowed)
1. sum of all weights must be 0

## Notes:
* For constraints one must know that inequality constraints are less restrictive and less difficult for numerical algorithm

# Optimization Algorithm
In the project **SLSQP** sequential quadratic programming (SQP) algorithm for nonlinearly constrained gradient-based optimization (supporting both inequality and equality constraints)is used.
* Objective function is not linear (log)
* Constraints are not linear (total portfolio risk constraint) and include both inequalities and equalities.
The algorithm is applicable for such type of problems

# Risk contribution methodology
Asset contribution to a portfolio risk obviously depends on it's weight in the portfolio and the correlation structure. It is also possible that contribution to risk is negative, meaning that it is better to hold more of this asset.

Let us start from Marginal Contribution to Risk (MCRT):
![MRC](https://github.com/PankoAliaksandr/Project-Portfolio-Risk-Contribution/blob/master/MRC.png)
* Contribution = MCTR * weight. 
![RC](https://github.com/PankoAliaksandr/Project-Portfolio-Risk-Contribution/blob/master/RC_formula.PNG)
* Note if you sum the asset contributions it gives the total portfolio standard deviation.


# Covariance Matrix Calculation
* It is quite often that after an IPO a firm comes in BM.
* This leads to the issue with the covariance matrix estimation. On the one hand it is better to use more time when possible (but still not too much, since the correlation structure is not constant), when on the other hand some time-series are simply short. So the question here is how to approach this issue. There are several options:
1. omit all rows with NA. This means that **ALL** time-series are shorted, leading to the loss of information.
2. replace NA with mean value of presenting data. This, however, does not really reflect the movement.
3. replace NA with bootstraped values. This is also tricky for time-series with structural breaks and trends. 
4. calculating covariance use long time-series if possible and for short ones use shorted version of others. This option could also be dangerous, since potentially could lead to inconsistent results if the difference in covariance structure comes mostly from omitted observations.
5. Just exclude short time-series and use default values for optimal weights later on.

* Currently, the Tool has option to exclude some assets from optimization assigning BM weights to companies with too short history.

# Validation of the optimal solution and robustness checks
To check optimal weights validity several feasibility validations are used:
1. There is a check to make sure that optimal weights are shifted in the same direction as signal suggests.
2. There is a check to make sure that total portfolio TE constraint is not violated.
3. **Currently there is no check that risk contributions are more of less equal**
4. **Currently there is no check that small deviations in input leads to small deviations in optimal weights** 

These problems can be treated using norm approach. One can calculate euclidean distance between optimal weights each time the input is changed and use some threshold. The same idea can be applied to risk contributions. The distance here is supposed to be zero, but some threshold can be introduced.

# Functionality
![1](https://github.com/PankoAliaksandr/Project--APS--Portfolio-Oprimization-with-Risk-Contributions/blob/master/Calculate%20tab.PNG)
![2](https://github.com/PankoAliaksandr/Project--APS--Portfolio-Oprimization-with-Risk-Contributions/blob/master/Calculate%20tab2.PNG)
![3](https://github.com/PankoAliaksandr/Project--APS--Portfolio-Oprimization-with-Risk-Contributions/blob/master/Comparison.png)
![5](https://github.com/PankoAliaksandr/Project--APS--Portfolio-Oprimization-with-Risk-Contributions/blob/master/RC.png)
![4](https://github.com/PankoAliaksandr/Project--APS--Portfolio-Oprimization-with-Risk-Contributions/blob/master/Details.png)

# Architecture

## UI part
The key points of the UI are represented below.
1. UI is done using R-shiny **dashboardPage** from library **shinydashboard**.
2. dashboardPage has 3 parts: header, sidebar and body
3. header <- **dashboardHeader**
4. sidebar <- **dashboardSidebar** which contains **sidebarMenu**. The main task of this element is navigation.
    * Each element of sidebarMenu (called **menuItem**) can contain one or several elements. In case of several elements it can be collapsed. This technique helps to save space on content pages
    * Normally menu item contains a link to a content **tab** (separate page)
    * Menu item can also contain a link to some other location (e.g. documentatin wiki pages)
    * It is also possible to put actionButton, checkboxInput etc. in sidebarMenu. This technique helps to store all common inputs in one place.
5. body <- **dashboardBody**. The body manages the structure of main content area. The main task of this area is content storage.
    * To create the pages **tabItems** are used. Each **tabItem** is bind to a menuItem.
    * In this projet **fluidRow** architecture is used (elements are aligned in rows)
    * The row can contain elements or other containers. The space is limited, so there are only 2 options to display many elements: a) several pages b) **tabBox** element.
    * TabBox element is more convenient in a way that switching between tabs is much faster and it adds the feeling of logical groupping.
    * Each tabBox contains a **tabPanel**. Some tabPanels contain the only 1 element or the only 1 column. In this case only final output/input element are required.
    * Some tabPanels assume several-column design. For this purpuse **splitLayout** option is used. This option makes sure that an underlying container like **column** fits perfectly in higher level container (tabPanel).
    * As was mentioned above, **column** helps to achieve 2-column design.
6. The lowerest level elements are:
    * actionButton
    * checkboxInput
    * textOutput
    * selectizeInput (allows to create new variants ans search)
    * selectInput
    * plotOutput
    * dataTableOutput
7. Additional feature is used: Enable/Disable opportunity. This feature is done using **shinyjs::useShinyjs() function**. Details can be found in my "R" repo wiki.

## Server Part
In server part the next elements are used:
1. **reactive** blocks are used to call recalculation in case the input changes. A reactive block call is not synchronized. This means that the block is called only if the output of the block is used somewhere in current output.
2. **observe** blocks are used for search helps, since reactive block is not called in these cases directly. Observe is just easy to use in this case.
3. **observeEvent** block to react on events like checkBox click, plot click, Save, Calculate etc. Pressing a button or checking a checkbox rises an event and this block is a handler for the event.
4. **req** to make sure that the input is not empty. This problem arises when one want to change a value firstly erasing it.
5. **updateSelectInput**, **updateSelectizeInput** etc. to update available choices or display error message.
6. **validate + need** to make a validation checks and display an error message.
7. The process can be described as follows:
    * When a user runs calculations, R saves R-object (list with the data).
    * This list contains all the calculation results.
    * As soon as a portfolio and date is selected **load** function is used to download the corresponding optimization results from to the application. Load function is called everytime a portfolio or a date change.
    * The downloaded data are used in plots.