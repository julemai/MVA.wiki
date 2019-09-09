We provide some case studies to show how MVA can help:
- to check the implementation of the sensitivity analysis method (see [here](https://github.com/julemai/MVA/wiki/Examples#sensitivity-analysis-method-implementation-check))
- to obtain a robust ranking of the model variables (see [here](https://github.com/julemai/MVA/wiki/Examples#check-for-convergence-of-input-variable-importance-ranking))
- to estimate the uncertainty of the sensitivity indexes without the necessity of bootstrapping (see [here](https://github.com/julemai/MVA/wiki/Examples#check-for-convergence-of-sensitivity-indexes))

All these examples where used in the original publication:

Mai, J., & Tolson, B. A. ( 2019). <br>
Model Variable Augmentation (MVA) for diagnostic assessment of sensitivity analysis results. <br>
*Water Resources Research*, 55, 2631– 2651.<br>
https://doi.org/10.1029/2018WR023382

## Sensitivity Analysis Method Implementation Check

<figure>
    <p align="center">
    <img src="https://github.com/julemai/MVA/wiki/images/figure_1.png" width="70%" height="70%" />
    </p>
    <font size="1">
    <figcaption width="50%"> <b>Figure 1</b>: PAWN sensitivity analysis of three variables x<sub>1</sub> , x<sub>2</sub> , and x<sub>3</sub> of the Ishigami-Homma function (a = 2.0 and b = 1.0) [<a href="https://doi.org/10.1109/ISUMA.1990.151285">Ishigami and Homma, 1990</a>] (A and B) and an additional "dummy" variable z<sub>0</sub> that is not existing in the model (C and D). The sampling in panels (A) and (C) follows the method described in [<a href="https://doi.org/10.1016/j.envsoft.2015.01.004">Pianosi and Wagener, 2015</a>] using exactly the same algorithmic settings while samples in panels (B and D) utilizes the common random numbers variance reduction technique. For all four scenarios, the budget was 10 000 model runs per PAWN analysis and the PAWN analysis was repeated 1000 times to generate the boxplots.
    </figcaption>
    </font>
</figure>

## Check for Convergence of Input Variable Importance Ranking

<figure>
    <p align="center">
    <img src="https://github.com/julemai/MVA/wiki/images/figure_2.png" width="70%" height="70%" />
    </p>
    <font size="1">
    <figcaption width="50%"> <b>Figure 2</b>: PAWN indexes (left column) and Sobol' indexes (right column) are approximated using different total number of model runs, i.e., 500, 3000, and 10 000 for the 10 variables of Saltelli's G<sub>1</sub><sup>*</sup> function. The index values themselves are shown as blue bars. For the PAWN method the number of  fixed (conditioning) values Nf is set to 10. The statistic T used was the 'median'. The augmented variables z<sub>1</sub> and z<sub>2</sub> were sam pled between (1 ± ∆) where ∆ was set to 0.15. The normalized absolute di erence of the sensitivities of the augmented variables NAD(z<sub>1</sub>, z<sub>2</sub>) is shown as a label in each panel. The normalized absolute differences of consecutive pairs of ranked model input variables NAD(x<sub>i</sub>, x<sub>i+1</sub>) are added as labels between the bars. If the NAD(x<sub>i</sub>, x<sub>i+1</sub>) is smaller than the NAD(z<sub>1</sub>, z<sub>2</sub>) the two variables get the same rank assigned since they are not distinguishable. The ranks are added on top of the bars.
    </figcaption>
    </font>
</figure>

## Check for Convergence of Sensitivity Indexes

<figure>
    <p align="center">
    <img src="https://github.com/julemai/MVA/wiki/images/figure_3.png" width="70%" height="70%" />
    </p>
    <font size="1">
    <figcaption width="50%"> <b>Figure 3</b>: The Kendall τ<sub>b</sub> rank correlations accounting for ties in ranked data following the traditional approach without MVA (gray boxplots) and with MVA (blue boxplots). The ranks were assigned to Sobol' total effects ST<sub>xi</sub> of the eleven benchmark functions (Supporting Information Tab. S1) and the two hydrologic models (HYMOD and HBV). Three different budgets (rows) and two sampling ranges for the augmented variables (columns) were used. The boxplots are obtained by a 1000 sample bootstrap.
    </figcaption>
    </font>
</figure>