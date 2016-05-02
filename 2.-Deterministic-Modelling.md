##Simulated Population Growth Rates 

The initial investigations were further confirmed when conducting population simulations from the individual lineages. For each of the strains in all of the three data sets the growth rate of the simulated population always fell onto the far right hand-side when comparing it to the growth rate distribution of single lineages. The population level growth rate was calculated using a piecewise linear regression given the fact that both the Levy (left) and Lawless (right) grow curves exhibit a lag phase at the simulated population level. As shown below, the left blue line displays the estimated growth rate of the lag and the right blue line displays estimated growth rate upon exponential growth. 

<img src="http://www.mediafire.com/convkey/f66f/5xj61rnp88lg48s6g.jpg" width="300"> <img src="http://www.mediafire.com/convkey/fd30/sk916n9cckk58gv6g.jpg" width="300">

When doing these simulations it was made evident that the longer the right-hand tail of the growth rate distribution for single lineages of one strain, the greater the discrepancy between the estimated maximum likelihood estimator of the distribution and the estimated growth rate for exponential growth. This further provides **strong evidence for selection** in that faster growing strains quickly begin to dominate, resulting in a faster growth rate being observed at the population level. Strain contributions for each time point will be calculated, as this will allow for the quantification of strain dominance over time. Notably, the fact that no lag phase can be observed for the Ziv data set when simulation population level observations may be due to the fact that the data has previously been stripped of outliers as indicated by the short-tailed distribution shown in image below (figure on the left). 

<img src="http://www.mediafire.com/convkey/ea9e/4887rtu9gqgkg3l6g.jpg" width="300"> <img src="http://www.mediafire.com/convkey/8250/apye0lc62cmr7z86g.jpg" width="300">

Nonetheless the evidence for selection was further confirmed to occur in all data sets by sampling from the right-hand tail of the distribution only. As depicted in the right-hand figure above, the mean + one standard deviation (red dotted line) was set as a lower bound for sampling. In every case this moved the simulated population level growth rates even further to the right of the distribution (blue lines compared to the green lines). Fast rate sampling decreased the evidence for a lag phase at the population level.**

The above calculated growth rates are based on the following **assumptions** attributed to the fitting of an exponential model and doing a piecewise linear regression:

- Cells divide at a constant rate.
- Cell growth occurs exponentially.
- Cell lineages grow independently.
- A significant lag phase exists within the population.

In order to further confirm the last assumptions, which as shown in the left-hand image above may not always be applicable, a Bayesian parameter inference will be conducted. This will allow for a quantification of uncertainty and thus an informed decision as to whether the two applied break points are significantly different. If they are not significantly different, the simpler model will be preferred (Occam's razor). 

Additionally, in order to further verify the use of an exponential model, the residuals of the model fit were analysed. 

##Residuals 

As an initial indicator, mean residuals for each of the lineages within each data set, Lawless (left), Levy (centre), and Ziv (right), were calculated and are displayed below. 

<img src="http://www.mediafire.com/convkey/3b08/j032oply5imqrn86g.jpg" width="220">  <img src="http://www.mediafire.com/convkey/696a/0lqrv2vu4i51bhv6g.jpg" width="220">  <img src="http://www.mediafire.com/convkey/7c65/vrk6444z7d9qkog6g.jpg" width="220">

This immediately draws attention to the lineages indexed 724567 to 935346 of the Levy data set. These all correspond to replicate 4 (which is not actually a replicate) where cells were heat shocked after 6 hours. It is suggested that four our purposes, these lineages are removed from any further simulations. 

When plotting the residuals for sampled single lineages, the ones for the Levy data set (left) look fairly well falling with most of them falling in the interval [-0.5,0.5]. Those for the Ziv data set (centre) looks reasonably well behaved with some peculiar finds as shown in the image below - residuals fell in the interval [-1,1] with peculiar cases requiring further investigation. Residuals for the Lawless data set (right) looked somewhat normally distributed with some dubious finds, with residuals falling in the interval [-3,3]. 
Interestingly, a lot of the plotted residuals exhibit **most of the heterogeneity for early time points** which ties in nicely with idea of considering a hybrid (stochastic + deterministic) model as outlined in the project proposal. 

<img src="http://www.mediafire.com/convkey/bc80/kb1y7jkhk26ose56g.jpg" width="220">  <img src="http://www.mediafire.com/convkey/f81f/aumtbp84stuzg416g.jpg" width="220">  <img src="http://www.mediafire.com/convkey/74ac/6l5hlbec99injtg6g.jpg" width="220">

In an attempt to quantify the behaviour of the residuals they were tested against normality using the Lilliefors (Kolmogorov-Smirnov) and the Shapiro-Wilk test. Skewness, kurtosis, and p-values were recorded and can now be used to sort the data according to model fit. The figure below displays growth curves which had been assigned a p value >0.1 causing a failure to reject the null hypothesis (that the data are normally distributed). 

<img src="http://www.mediafire.com/convkey/7883/orbhvewtwmxhquw6g.jpg" width="300"> <img src="http://www.mediafire.com/convkey/a181/ev7atax906oaxa76g.jpg" width="300">

Curiously, this eliminated the lag phase altogether when doing the population simulations; in fact this was true for almost all strain in the Levy data sets (left) but not the Lawless data set (right) . (There never was evidence for a lag phase at the population level in the Ziv data set.) This almost suggests that the lag phase is an artefact of population modelling... but then why is it still so commonly observed in experiments? Further investigations are required; looking into what distinguishes a good fit from a bad fit will hopefully help provide further details on this. 

Notably, it is also important to take into consideration that both test for normality test *against* the assumption of normality, which does not by default mean that lineages with an assigned p values >0.1 are by default normally distributed. 

##Clonal Colonies Only

The below images show the distributions of the intercepts for each of the datasets when fitting an exponential model. It was to be assumed that the peak of the distribution gave an indication of the area of a single cell for the Lawless data set. For the Ziv and Levy data set the Material and Methods states that "microcolonies begin growing during the focusing routine, thus some microcolonies might contain two cells by the time an inital image is taken" (Levy 2012). This somewhat matches with the produced plot for the Levy data sets in that a peak was measured at around 4.28um and their calibration curve indicated the area for a single cell to be around 2.81um. The long left-hand tail in the plot describing the intercepts for the Lawless data set was somewhat surprising and does, for now, not really allow us to set any particular cut-off for an area that might describe a single cell. The bimodality is somewhat surprising... 

<img src="http://www.mediafire.com/convkey/c85f/5szqwjw5062acmk6g.jpg" width="220">  <img src="http://www.mediafire.com/convkey/4c62/k4b4vrrz6x3khp76g.jpg" width="220">  <img src="http://www.mediafire.com/convkey/731a/vmrruefst1b3vuf6g.jpg" width="220">

The above images show on the intercept distributions for the exponential model and the parameters:
- Levy (left): MLE guess = 4.25, Median = 4.28, Mean = 4.29
- Ziv (centre): MLE guess = 3.75, Median = 3.67, Mean = 3.62
- Lawless (right): MLE guess = 4.65, Median = 4.36, Mean = 3.87

## Next steps
Given the above analyses, next steps of the investigation will include:
- determining what proportion of individual lineages contributes to the total population (further evidence for the selection process occurring at the population level)
- analyse non-normal growth curves to find out the underlying causes of anomalies 
- apply a Bayesian version of the piece-wise linear regression; when is a break point in regression needed and when not (is there a significant difference between the two slopes?)