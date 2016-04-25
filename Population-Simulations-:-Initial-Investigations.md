###Sampling Growth Curves and Growth Rate Distributions 

In order to simulate population growth, as it is usually observed, from the single cell lineages in the data 20% of the data for each strain was sampled and a log-linear, exponential growth model was fit for each lineages in R. The obtained growth rate parameters (equal to the slope of a log-linear fit) were used to simulate forward cell lineage growth (t=seq(0,35,0.5)), again using the exponential model N(t)=N0*exp(rt), where N0=1. Cell counts for each lineage at time t were summed up, providing a population cell count for each time point, such that P(t)=\sum^{N}\_{i=1}exp(r\_{i}t). 
Log-linear parameter estimates were then obtained from the simulated population growth curve and compared to the single growth rate distribution.  The left-hand image below displays 20 of such simulated population observations plotted alongside each other; all 20 iterations sampled from the HIS3 strain of the Lawless data set (N=556). 

<img src="http://www.mediafire.com/convkey/d979/72b4jafga40g5yq6g.jpg" width="450"> <img src="http://www.mediafire.com/convkey/a37f/2amq32qaucc1gw66g.jpg" width="450">

Tadaah! The image does suggest there to be **evidence for a lag phase at the population level** (approx lag = 10h, *piece-wise regression analysis to follow*)!
This intriguing population level observation is **not** confirmed by the single cell lineage sampling (N=556) as shown on the right....  

*Note, there is evidently still something funny going on with some growth curves exhibiting this really spiky behaviour which will require looking into... (although for the purpose of this bit of the investigation the spiky behaviour likely to result in a horizontal line of best fit with r=0).*

A log linear regression was then again applied to the simulated population level data, P(t), in order to obtain a growth rate estimate at the population level. This was done for all 20 population simulations. Their mean and +/-1 standard deviation were then plotted on a histogram displaying the growth rate distribution of all single lineages of HIS3 in the Lawless dataset (N=2782). 

<img src="http://www.mediafire.com/convkey/1c6a/86ewgnf1gieb6bd6g.jpg" width="450">

Wow! Curiously, the growth rate observed at the population level is much, much greater than the mode of the growth rate distribution at the single lineage level. This is very strong **evidence for selection** (although this needs to be further confirmed since the exponential model may not be a very good fit given the vast amount of heterogeneity in the data). Looking at the plot below, it seems as though the fast growing cells present in the right tail of the distribution heavily dominate the population as they are dividing much quicker than other lineages and thus significantly influence the observed population growth rate. 

Key **assumptions** for the above conclusion to be applicable:

- The starting population consists of one cell. 
- Cells divide at a constant rate.
- Cell growth occurs exponentially.
- Cell lineages grow independently. 

Evidently, the above analyses are heavily based on these assumptions and will require further investigations. Next steps include:

- Sampling from the tail distribution only and seeing whether the population observations can be matched with those of single lineages. 
- Analysing the mean residual fit of the exponential model; conduct some measure for goodness of fit
- Rather than fitting an exponential model to the population level observation, a piece-wise linear regression will be done in order to account for the lag phase; by doing so the length of the lag phase (i.e. the onset of exponential growth) will be able to be determined 
- Bayesian parameter inference to account of uncertainty 

Displayed below are example growth curves which have been pulled from each of the three data sets. 


<img src="http://www.mediafire.com/convkey/ed6b/4lj4bjj95x71s216g.jpg" width="320">  <img src="http://www.mediafire.com/convkey/31cc/1paiiizaa2w94p96g.jpg" width="320">  <img src="http://www.mediafire.com/convkey/09cc/29w5ct51j2xz5rf6g.jpg" width="320">

*Insert single image of the three data sets here*

As can be seen, the single lineage growth curves extracted of that various strains of the three data sets exhibit great intrinsic heterogeneity. This strongly suggests the use of a stochastic model. This brings into question the use of deterministic modelling. The non-linearity of the plotted area on the log scale, is highlighted by the residuals (*obtain some numbers here*) obtained from the exponential model, suggesting it to be a poor fit. Using stochastic modelling will account for intrinsic heterogeneities of single cell lineages and may thus be able to help reduce the apparent heterogeneity at the population level. Will a lag phase still be evident at the population level when considering a stochastic model? *... Next steps... (wiki update soon to follow).*