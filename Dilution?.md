##Time Course Length 

As previously mentioned in the *More Data?* post many blobs merge during the time course and are discarded in the image analysis as we are interested in clonal colonies starting from a single cell. This generates a possible bias against fast-growing lineages as these are more likely to merge with other colonies. Thus, the final time point for the analysed time course was thus reduced from 10h to 6h in order to retain more growth curves and to see whether more fast growing strains would be retained. 

Indeed the right hand tail of the growth rate distribution lengthened. Also, the number of growth curves retained roughly doubles as many blobs merge. Note, here all growth rates less than zero were set equal to zero. 

<img src="https://www.mediafire.com/convkey/a1ae/ifj7rknaa4kk26w6g.jpg" width="300">  <img src="https://www.mediafire.com/convkey/32fa/l8o4t2j1ue1xopx6g.jpg" width="300"> 
<img src="https://www.mediafire.com/convkey/340a/321o3r8n1j6vjxa6g.jpg" width="300">  <img src="https://www.mediafire.com/convkey/18ac/c9z9u93upgrt3636g.jpg" width="300"> 

In order to highlight the range of growth curves captured for a 6h time course, below are the two growth curves for the fastest lineages for each strain over the two time courses. 10h time courses are displayed on the left; 6h time courses are displayed on the right. HIS3 on the top and HTZ1 on the bottom.

<img src="https://www.mediafire.com/convkey/400c/hkyf7047uumzqcb6g.jpg" width="300">  <img src="https://www.mediafire.com/convkey/eee2/7d8693nm7s7b5qv6g.jpg" width="300">  
<img src="https://www.mediafire.com/convkey/f2c3/enm2ld68qgit9wb6g.jpg" width="300"> <img src="https://www.mediafire.com/convkey/2d09/p81r9rlbwdbyma06g.jpg" width="300"> 

FishPlots below visualize clonal growth rate heterogeneity when sampling 10 growth rates and simulating a 2 day time course for each strain. 8 lineages where sampled randomly + the fast strain and at least one strain of growth 0 were also included. Again, 10h time courses are displayed on the left; 6h time courses are displayed on the right. 

<img src="https://www.mediafire.com/convkey/3fb7/u7da5oha2q25w6k6g.jpg" width="300">  <img src="https://www.mediafire.com/convkey/5f1b/drpy1t9zq9dia9l6g.jpg" width="300">  
<img src="https://www.mediafire.com/convkey/ed7b/zf1p4k9fbvqzrl26g.jpg" width="300"> <img src="https://www.mediafire.com/convkey/0d35/y5p44jw3duwhczm6g.jpg" width="300"> 

All four plots clearly highlight how when looking at population growth curves, these are heavily dominated by the fastest growing strain. The above images further show how the presence of the faster growth rates in the population simulations associated with shorter time course dominate the population even more. 

Below is a brief re-run of some of the analyses in order to see the effect of increasing growth curves and the drastic influence of the very fast growing strains on population estimates. 

Population Simulations for 10h are displayed on the left; population simulations for 6h are displayed on the right. 

<img src="https://www.mediafire.com/convkey/f8d9/5987f4zkkr020of6g.jpg" width="300">  <img src="https://www.mediafire.com/convkey/07e2/fakw04yan3he04p6g.jpg" width="300"> 
<img src="https://www.mediafire.com/convkey/24c5/e6a3mba3bqekb0e6g.jpg" width="300">  <img src="https://www.mediafire.com/convkey/01a4/qnx25zct5iiov5f6g.jpg" width="300"> 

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

##The Effect of Time Course Length
| Time Course Length | No. of Growth Curves (HIS3, HTZ1) | Obs. Max Rate | Fastest Blob (Strain, Folder, Identifier, Blob Number) | Fastest Growth Curve |
| ------------------ | --------------------------------- | ------------- | ------------ | -------------------- |
| 35 (10.68h) | 868 (321,547) | 0.33 | HIS3, R07C03, HIS3_4, 50 | 9.0   9.0  22.5  18.0  23.5  35.0  41.0  65.0  72.5  50.0  56.0  92.0  74.0  82.0  60.0  95.5  91.0  93.5  98.0 139.0 160.5 157.5 182.0 177.5 208.0 218.5 240.0 268.5 299.5 378.0 466.5 492.0 518.5 556.0 623.0 |
| 25 (7.52h) | 1704 (955,749) | 0.43 | HIS3, R04C04, HIS3_2, 71 |13.5  16.0  13.0  27.0  18.0  22.5  16.5  65.0  58.5 230.5  87.0  29.0 241.0 235.0 114.5 239.5 117.5 330.0 210.5 144.0 352.0 121.5 361.0 141.5 351.5 |
| 20 (5.94h) | 1946 (904,1042) | 0.53 | HIS3, R04C04, HIS3_2, 61 |14.5  75.0  17.0 175.0  19.5  21.5  21.5 129.0 276.0 112.0 155.5 156.5 312.5 246.0 257.5 382.5 368.5 398.0 412.0 382.5 |
| 19 (5.63h) | 1979 (906, 1073) | 0.57 |  HIS3, R04C04, HIS3_2, 60 | 13.5  16.0  13.0  27.0  18.0  22.5  16.5  65.0  58.5 230.5  87.0  29.0 241.0 237.0 114.5 243.5 117.5 314.0 217.5 |
| 18 (5.32h) | 2009 (911, 1098) | 0.60 | HIS3, R04C04, HIS3_2, 65 | 13.5  16.0  13.0  27.0  18.0  22.5  16.5  65.0  58.5 230.5  87.0  29.0 241.0 235.0 114.5 239.5 117.5 320.0 |
| 15 (4.37h) | 2150 (969,1181) | 0.64 | HIS3, R04C04, HIS3_2, 63 | 13.5  16.0  13.0  27.0  18.0  22.5  16.5  65.0  58.5 230.5  87.0  29.0 241.0 235.0 114.5 |
| 12 (3.43h) | 2331 (1043,1288) | 0.79 | HIS3, R10C07, HIS3_5, 28 | 9.0   9.5  11.5  14.0  53.0  53.0  45.0  60.5 143.5  52.5 150.5  80.5 |
| 10 (2.81h) | 2442 (1092,1350) | 0.81 | HIS3, R04C04, HIS3_2, 65 | 13.5  16.0  13.0  27.0  18.0  22.5  16.5  65.0  58.5 243.5 |

####Conclusion

Blobs merge as early as 3 time points, however it is assumed that most time blob will which merge will do so later in the time course as increasing colony size increases the changes of merging with another colonies. Thus the optimal time course length will occur when the total number of growth curves stop increasing significantly when shortening the time course length. As shown in the table below, this occurs at time point 20 after 5.96 hours. 

The fact that the fastest growing strains found for time courses shorter than 20 time points almost all correspond to the exact same blob which is already present at time point 20 (and whose growth rates is seemingly increasing to due the increasing noise at early time points), further confirms this time course length to be a well-chosen length for this data set.

Notably, for very low time courses the number of growth curves begins to increase again in a greater step size, however the confidence in the data also decreases significantly. Short time courses contain much noise which may distort the calculation of the growth rate. As shown in the chart, the quality of the growth curves of the fastest growing strains decreases as the time course length decreases. The shorter the time course the greater the noise. 

Optimal time course length is thus, until experiments with a higher dilution are conducted, set to 20 time points (i.e. 5.96h). 