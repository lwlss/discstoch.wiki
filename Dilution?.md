####Time Course Length 

As previously mentioned in the *More Data?* post many blobs merge during the time course and are discarded in the image analysis as we are interested in clonal colonies starting from a single cell. This generates a possible bias against fast-growing lineages as these are more likely to merge with other colonies. Thus, the final time point for the analysed time course was thus reduced from 10h to 6h in order to retain more growth curves and to see whether more fast growing strains would be retained. 

Indeed the right hand tail of the growth rate distribution lengthened. Also, the number of growth curves retained roughly doubles as many blobs merge. Note, here all growth rates less than zero were set equal to zero. 

<img src="https://www.mediafire.com/convkey/a1ae/ifj7rknaa4kk26w6g.jpg" width="300">  <img src="https://www.mediafire.com/convkey/32fa/l8o4t2j1ue1xopx6g.jpg" width="300"> 
<img src="https://www.mediafire.com/convkey/340a/321o3r8n1j6vjxa6g.jpg" width="300">  <img src="https://www.mediafire.com/convkey/18ac/c9z9u93upgrt3636g.jpg" width="300"> 

In order to highlight the range of growth curves captured for a 6h time course, below are the two growth curves for the fastest lineages for each strain over the two time courses. 10h time courses are displayed on the left; 6h time courses are displayed on the right. HIS3 on the top and HTZ1 on the bottom.

<img src="https://www.mediafire.com/convkey/400c/hkyf7047uumzqcb6g.jpg" width="300">  <img src="https://www.mediafire.com/convkey/eee2/7d8693nm7s7b5qv6g.jpg" width="300">  
<img src="https://www.mediafire.com/convkey/f2c3/enm2ld68qgit9wb6g.jpg" width="300"> <img src="https://www.mediafire.com/convkey/2d09/p81r9rlbwdbyma06g.jpg" width="300"> 

FishPlots below visualize clonal growth rate heterogeneity when sampling a population of 10 from each strain. 8 lineages where sampled randomly whereas at least one lineage was sampled from the 3 fastest growth rates and at least one lineage was samples from non-dividing lineages. Again, 10h time courses are displayed on the left; 6h time courses are displayed on the right. 

<img src="https://www.mediafire.com/convkey/9360/7fmg4inp5y0b3n36g.jpg" width="300">  <img src="https://www.mediafire.com/convkey/5bce/09bylc295rtjoet6g.jpg" width="300">  
<img src="https://www.mediafire.com/convkey/e55b/37ka4bgj836fbjf6g.jpg" width="300"> <img src="https://www.mediafire.com/convkey/0d7b/qrkt6a558c368036g.jpg" width="300"> 

The above images show how there is a greater growth rate heterogeneity in the 6h time courses than in the 10h time courses. 

Below is a brief re-run of some of the analyses in order to see the effect of increasing growth curves and the drastic influence of the very fast growing strains on population estimates. 

Population Simulations for 10h are displayed on the left; population simulations for 6h are displayed on the right. 

<img src="https://www.mediafire.com/convkey/949d/5987f4zkkr020of6g.jpg" width="300">  <img src="https://www.mediafire.com/convkey/0c42/fakw04yan3he04p6g.jpg" width="300"> 
<img src="https://www.mediafire.com/convkey/ccf6/e6a3mba3bqekb0e6g.jpg" width="300">  <img src="https://www.mediafire.com/convkey/b3fa/7ytbtzo5biw3e2y6g.jpg" width="300"> 

As can be seen above, the presence of the very fast growing lineages greatly affects the variability of the population simulations. Also the apparent "lag phase" returns which translates into the time it takes for the fast-growing strains (if sampled) to dominated the population. 

Most surprising, but in accordance with the above, was the effect of the variance of population estimates in relation to the population starting time. Again, the output for 10h is displayed on the left, whereas the output for 6h is displayed on the right.

This clearly demonstrates that the fast growing lineages very heavily influence the population estimates. The sampling of fast growing lineages results in much faster growing populations than otherwise, which greatly increases the variance in population estimates. Note, the population statistics here are not simulations but based on the sampling of an appropriate number of growth curves (corresponding to starting size). 

<img src="https://www.mediafire.com/convkey/447f/2e8f4zux1c9q3ce6g.jpg" width="300">  <img src="https://www.mediafire.com/convkey/9dd6/ew8vqn4e5airsvg6g.jpg" width="300"> 
<img src="https://www.mediafire.com/convkey/9e5c/kc5p4tpxz1fasb86g.jpg" width="300">  <img src="https://www.mediafire.com/convkey/4fa2/5toqiiss860tlv16g.jpg" width="300"> 

Looking at the above graphs on the right, the following conclusions can be made: 
- Having only a few very fast growing strains significantly increases the variance of the population estimates,
- which means that fast-growing strains dominate the population growth. 
- When designing an experiment, it would be expected that greater inoculation sizes are more reproducible (i.e. have a lower variance as the chance of sampling fast-growing strains is increased).
- However, the replicating of smaller inoculation sizes gives a much more accurate description of the heterogeneity within the data as the average population growth rate is much closer to the true mean. Keeping in mind that slow-growing lineages and non-dividing cells form an integral part of the phenotype of a strain, this information is key. 
- Thus: if the emphasis of the experiment lies on reproducibility large inoculation size are recommend; if the emphasis lies in capturing population heterogeneity and getting a population growth rate which more closely captures the range of growth rates present in the population a smaller inoculation size will be preferable. 

####How long should the time courses be? 
In order to avoid biases and to be able to capture fast growing strains, the above results evidently highlight that a time course of 6h is preferred over a time course of 10h. It is to be assumed that the shorter the time course will be the less blobs will have merged. However, cutting the time course too short may introduce too many inaccuracies as many lineages display a lot of noise at early time points which may affect the growth rate estimate. E.g. for the images below a time course of 3h instead of 6h is likely to give a different growth rate estimate. 

<img src="https://www.mediafire.com/convkey/aeba/6k9f3dilgkbqtxc6g.jpg" width="300">  <img src="https://www.mediafire.com/convkey/463c/26ft2hxpacazcjm6g.jpg" width="300">  

For now the time course length will be manually decreased to see at which length the number of obtained growth curves no longer increases (this is presumed to be the point before which none of the blobs have merged). Should this point result in a reasonable time course length the data is validated, otherwise further experiments with a higher dilution may seem sensible in order to obtain accurate time courses of reasonable length.