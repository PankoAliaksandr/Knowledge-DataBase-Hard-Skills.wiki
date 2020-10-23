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
