We provide some case studies to show how MVA can help:
- to check the implementation of the sensitivity analysis method (see [here](https://github.com/julemai/MVA/wiki/Examples#sensitivity-analysis-method-implementation-check))
- to obtain a robust ranking of the model variables (see [here](https://github.com/julemai/MVA/wiki/Examples#check-for-convergence-of-input-variable-importance-ranking))
- to estimate the uncertainty of the sensitivity indexes without the necessity of bootstrapping (see [here](https://github.com/julemai/MVA/wiki/Examples#check-for-convergence-of-sensitivity-indexes))

All these examples where used in the original publication:

J Mai & BA Tolson (2019). <br>
Model Variable Augmentation (MVA) for diagnostic assessment of sensitivity analysis results. <br>
*Water Resources Research*, 55, 2631– 2651.<br>
https://doi.org/10.1029/2018WR023382

## Sensitivity Analysis Method Implementation Check

### Analysis Approach
The checking of the implementation of a sensitivity method is a rather technical issue but serves as a baseline check and provides helpful insight in the method itself. The question we try to answer here is: _"Do variables that are not part of the model of interest yield zero sensitivities when the analysis is applied?"_ 

The idea of adding "dummy" variables to a model was already applied to the PAWN and the Sobol' method by <a href="https://doi.org/10.1016/j.envsoft.2017.02.001">Zadeh et al. [2017]</a>. They have shown that dummy variables for the PAWN method yield nonzero sensitivities while they are zero for the Sobol' method. In our case those "dummy" variables in <a href="https://doi.org/10.1016/j.envsoft.2017.02.001">Zadeh et al. [2017]</a> are equivalent to the augmented variable z<sub>0</sub>.

### Experimental Setup
We applied MVA to the Ishigami-Homma function (a = 2, b = 1) using the PAWN method with and without a revised sampling strategy. These experiments were based on the SAFE toolbox [<a href="https://doi.org/10.1016/j.envsoft.2015.01.004">Pianosi and Wagener, 2015</a>] with its original Matlab® implementation of the PAWN method. Following a communication with the authors of PAWN (Thorsten Wagener and
Francesca Pianosi) the Matlab® PAWN code was revised to incorporate a new sampling strategy. They agreed that the revised sampling we identifed might improve the performance of PAWN. The changed Matlab® PAWN code allows for a direct comparison of the original sampling (Fig. 1A and C) and the revised sampling (Fig. 1B and D). The revised PAWN sampling strategy simply utilizes the common random number variance reduction technique for Monte Carlo experiments (e.g., see [<a href="https://doi.org/10.1002/9780470400531.eorms0166">Schruben, 2011</a>]). This is accomplished by modifying the original strategy in the second box of Fig. 2 in <a href="https://doi.org/10.1016/j.envsoft.2015.01.004">Pianosi and Wagener [2015]</a> to generate the n (here Nf ) random samples to be used as conditioning values for x<sub>i</sub> outside of the second
loop. The revised code is available as PDF via <a href="https://github.com/julemai/MVA/wiki/images/Code_changes_PAWN_method.pdf">download</a>. 

<figure>
    <p align="center">
    <img src="https://github.com/julemai/MVA/wiki/images/figure_1.png" width="70%" height="70%" />
    </p>
    <font size="1">
    <figcaption width="50%"> <b>Figure 1</b>: PAWN sensitivity analysis of three variables x<sub>1</sub> , x<sub>2</sub> , and x<sub>3</sub> of the Ishigami-Homma function (a = 2.0 and b = 1.0) [<a href="https://doi.org/10.1109/ISUMA.1990.151285">Ishigami and Homma, 1990</a>] (A and B) and an additional "dummy" variable z<sub>0</sub> that is not existing in the model (C and D). The sampling in panels (A) and (C) follows the method described in [<a href="https://doi.org/10.1016/j.envsoft.2015.01.004">Pianosi and Wagener, 2015</a>] using exactly the same algorithmic settings while samples in panels (B and D) utilizes the common random numbers variance reduction technique. For all four scenarios, the budget was 10 000 model runs per PAWN analysis and the PAWN analysis was repeated 1000 times to generate the boxplots.
    </figcaption>
    </font>
</figure>

### More information
More information can be found in Section 4.1 of <a href="https://doi.org/10.1029/2018WR023382">Mai & Tolson [2019]</a>.

## Check for Convergence of Input Variable Importance Ranking

### Analysis Approach
In some applications one might not be interested in the variable sensitivities itself but only in the importance ranking of the input variables. For example, this is of interest when the work in model development needs to be prioritized such that the developers can focus on processes including the most sensitive variables first. If the number of variable sets sampled and hence the number of model runs is small, the ranking of the variables might change when the analysis is repeated. The questions to answer here is _"How reliable is my importance ranking of input variables?"_. 

To answer this question we compare the normalized absolute difference of the augmented variables NAD(z<sub>1</sub>, z<sub>2</sub>) (Eq. 4) with the normalized absolute difference of pairs of original model variables NAD(x<sub>i</sub>, x<sub>j</sub>) (Eq. 5).

### Experimental Setup
Two sets of experiments were reported in order to compare the method of assigning ranks and allowing for ties using the MVA information versus the standard approach using only δrank to assign ties. These methods will be compared for both the PAWN and Sobol' SA methods. 

First, results of applying the SA methods one time will be presented for the 10-variable benchmark function G<sub>1</sub><sup>*</sup> using different budgets (500, 3000, and 10000 model runs). This suite of results are examples of what modelers would typically produce and inspect when applying a SA method. 

<figure>
    <p align="center">
    <img src="https://github.com/julemai/MVA/wiki/images/figure_2.png" width="70%" height="70%" />
    </p>
    <font size="1">
    <figcaption width="50%"> <b>Figure 2</b>: PAWN indexes (left column) and Sobol' indexes (right column) are approximated using different total number of model runs, i.e., 500, 3000, and 10000 for the 10 variables of Saltelli's G<sub>1</sub><sup>*</sup> function. The index values themselves are shown as blue bars. For the PAWN method the number of  fixed (conditioning) values Nf is set to 10. The statistic T used was the 'median'. The augmented variables z<sub>1</sub> and z<sub>2</sub> were sam pled between (1 ± ∆) where ∆ was set to 0.15. The normalized absolute di erence of the sensitivities of the augmented variables NAD(z<sub>1</sub>, z<sub>2</sub>) is shown as a label in each panel. The normalized absolute differences of consecutive pairs of ranked model input variables NAD(x<sub>i</sub>, x<sub>i+1</sub>) are added as labels between the bars. If the NAD(x<sub>i</sub>, x<sub>i+1</sub>) is smaller than the NAD(z<sub>1</sub>, z<sub>2</sub>) the two variables get the same rank assigned since they are not distinguishable. The ranks are added on top of the bars.
    </figcaption>
    </font>
</figure>

<div class="paragraph"><p>&#160;<br></p></div>

Second, the comparative analysis is expanded to include a summary of performance considering sampling uncertainty across eleven benchmark functions and the two hydrologic models (HYMOD and HBV) using the Kendall τ<sub>b</sub> rank correlation. This second experiment was only conducted for the Sobol' SA method mainly to increase the readability of the paper. In contrast to the PAWN method, true Sobol’ sensitivity indexes and ranks are known for the analytical benchmark functions used here. This avoids the necessity of approximating the "true" indexes by using very large budgets. The true rankings of Sobol' sensitivity indexes are known for the eleven benchmark functions. Ties are assigned if two indexes are equal after rounding to their third digit. Since the exact sensitivity indexes for the 5 HYMOD and 13 HBV model input variables are not known, the true rankings of the inputs were assigned based on the rankings from a 100000 model run SA. The "true" values and ranks can be found in the Supporting Information (Tab. S2). The Kendall τ<sub>b</sub> rank correlation was estimated for the eleven benchmark functions and two hydrologic models with three different budgets (500, 3000, and 10000) and two sampling ranges for the augmented variables (∆ = 0.1 and ∆ = 0.2).

<figure>
    <p align="center">
    <img src="https://github.com/julemai/MVA/wiki/images/figure_3.png" width="70%" height="70%" />
    </p>
    <font size="1">
    <figcaption width="50%"> <b>Figure 3</b>: The Kendall τ<sub>b</sub> rank correlations accounting for ties in ranked data following the traditional approach without MVA (gray boxplots) and with MVA (blue boxplots). The ranks were assigned to Sobol' total effects ST<sub>xi</sub> of the eleven benchmark functions (Supporting Information Tab. S1) and the two hydrologic models (HYMOD and HBV). Three different budgets (rows) and two sampling ranges for the augmented variables (columns) were used. The boxplots are obtained by a 1000 sample bootstrap.
    </figcaption>
    </font>
</figure>

### More information
More information can be found in Section 4.2 of <a href="https://doi.org/10.1029/2018WR023382">Mai & Tolson [2019]</a>.

## Check for Convergence of Sensitivity Indexes

### Analysis Approach
An important step after conducting a sensitivity analysis (SA) is to approximate the uncertainty of each estimate. The general question to answer here is: _"How different would the sensitivity indexes be when the analysis is repeated with a completely new set but same amount of model runs?"_

In order to do this without additional model runs usually a bootstrap is applied [<a href="https://www.taylorfrancis.com/books/9780429246593">Efron and Tibshirani, 1994</a>]. In bootstrapping, the original sample is resampled by sampling with replacement. This resampling is the core of the bootstrap. Bootstrapped uncertainty estimates can be inaccurate for small sample sizes [<a href="https://doi.org/10.1016/j.patrec.2008.06.018">Isaksson et al., 2008</a>; <a href="https://doi.org/10.1080/00031305.2015.1089789">Hesterberg, 2015</a>] and we reemphasize this finding by demonstrating in the Supporting Information (Fig. S2).

We utilize the two augmented model input variables, z<sub>1</sub> and z<sub>2</sub>, which both follow the same distribution and have (theoretically) the same sensitivity index but are sampled independently. They will help to approximate the uncertainty of the other original model input variable sensitivities. Differences in the sensitivities of z<sub>1</sub> and z<sub>2</sub> can be attributed to an insufficient sample size only. 

Similar to the ranking experiment in the previous section, we employ the normalized absolute difference of the augmented variables NAD(z<sub>1</sub>, z<sub>2</sub>) (Eq. 4) and compare it to the normalized absolute difference of a pair of sensitivities of the original model input variables NAD(x<sub>i</sub>, x<sub>j</sub>) (Eq. 5). For the ranking we tested if the NAD(x<sub>i</sub>, x<sub>j</sub>) is smaller than the NAD(z<sub>1</sub>, z<sub>2</sub>) and assigned a tie in the rank if so. For estimating uncertainties in sensitivities we look for the range around a sensitivity index of an original variable where other sensitivity estimates are getting indistinguishable. The detailed derivation of this range can be found in Appendix B of <a href="https://doi.org/10.1029/2018WR023382">Mai & Tolson [2019]</a>. 

### Experimental Setup
We determined the U<sub>half</sub><sup>(truth)</sup> and its proxy U<sub>upperhalf</sub><sup>(MVA)</sup> for the approximated Sobol' sensitivity indexes of the 10-variable benchmark function G<sub>1</sub><sup>*</sup> introduced by <a href="https://doi.org/10.1016/j.cpc.2009.09.018">Saltelli et al. [2010]</a>. The true errors are easy to determine since the true Sobol' indexes are know for this function (see Supplementary Information Tab. S1). Two of the model input variables (x<sub>1</sub> and
x<sub>2</sub>) have high sensitivities (ST<sub>xi</sub>= 0.553) while the other eight variables are not influential (ST<sub>xi</sub> = 0.007). The proxy U<sub>upperhalf</sub><sup>(MVA)</sup> was determined using Eq. 8 based on the augmented variables' sensitivity indexes. To be able to draw general conclusions from those results we conducted a 1000 sample bootstrap of the model results to obtain a distribution of the two uncertainty estimates U<sub>half</sub><sup>(truth)</sup> and U<sub>upperhalf</sub><sup>(MVA)</sup>. The experiment was repeated using budgets of 500, 3000, and 10000 model runs and two different ranges for the augmented variables (∆ = 0.1 and ∆ = 0.2).

<figure>
    <p align="center">
    <img src="https://github.com/julemai/MVA/wiki/images/figure_4.png" width="70%" height="70%" />
    </p>
    <font size="1">
    <figcaption width="50%"> <b>Figure 4</b>: The uncertainty U<sub>half</sub><sup>(truth)</sup> of the estimated Sobol' indexes compared to the theoretical Sobol' indexes is shown for Saltelli's 10-variable G<sub>1</sub><sup>*</sup> function for three different budgets (rows). Two sampling ranges for the augmented variables (columns) were used. The boxes and bands are achieved by 1000 bootstraps of the results. The computation of U<sub>half</sub><sup>(truth)</sup> (blue boxplots; Eq. 7) requires the knowledge of true sensitivity indexes while the predicted uncertainty U<sub>upperhalf</sub><sup>(MVA)</sup> (gray bands; Eq. 8) is only based on the normalized absolute difference NAD(z<sub>1</sub>, z<sub>2</sub>) of the augmented variables z<sub>1</sub> and z<sub>2</sub>. Note, that the scale of the y-axis changes between the rows.
    </figcaption>
    </font>
</figure>

### More information
More information and examples can be found in Section 4.3 of <a href="https://doi.org/10.1029/2018WR023382">Mai & Tolson [2019]</a>.