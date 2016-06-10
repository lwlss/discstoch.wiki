####Why getting more experimental data will be useful:

- Current growth curves drift in an out of focus which gives inaccurate area estimates (e.g. very stochastic behaviour and non-dividing cells with a negative growth rate).

<img src="https://www.mediafire.com/convkey/7aed/9fe2189c4ct2azd6g.jpg" width="300">  <img src="https://www.mediafire.com/convkey/156e/n60i43t1gc3gzmc6g.jpg" width="300"> 
<img src="https://www.mediafire.com/convkey/d1af/wb2dvacwy231pf26g.jpg" width="300">  <img src="https://www.mediafire.com/convkey/1a22/51eu0138jvpnc3g6g.jpg" width="300"> 

- Because the focus of my analyses lies on single lineage growth rates as compared to population growth rates high confidence in each individual growth curve is important. 

- The aim of my project ties in neatly with, for example, the current trend to emphasize heterogeneities in cells forming tumours during cancer progression. I want to highlight how population-level interpretations about cell growth can differ from those made at the single lineage level and how population-level observations are unable to capture the existing variation at the single lineage-level. It is thus critical that the data of single lineages on which I will base my analyses is as accurate as possible. 

- Fast-growing strains merge quickly with other clonal colonies. The current image analysis excludes all merged colonies as the focus lies on single clonal lineages. This means that unless we will only use very early time points of the experiment there is a bias against fast-growing strains. For example, the first two distributions are when setting the final time point at 10h, whereas the two distributions shown below are for when the final time point is set at 6h.

<img src="https://www.mediafire.com/convkey/6ba7/2tzv5iax1nj1z946g.jpg" width="300">  <img src="https://www.mediafire.com/convkey/5019/lkmcvll3dahtmlg6g.jpg" width="300">  
<img src="https://www.mediafire.com/convkey/aaf9/ov0w8gxld7kbtd96g.jpg" width="300"> <img src="https://www.mediafire.com/convkey/a222/6t646mg43c972qw6g.jpg" width="300"> 

- Early time points are the most noisy for most growth curves (see examples below). Setting the time cut-off too early may thus decrease the quality in the data and confidence in the results. Noise at early time points is something that could be improved by better optics and focus in a subsequent experiment. 

<img src="https://www.mediafire.com/convkey/1c62/wcbgehg58t1aq066g.jpg" width="300"> <img src="https://www.mediafire.com/convkey/3952/utrc8vt0aza90bc6g.jpg" width="300"> 

####Why capturing non-dividing cells is important:

- The above growth rate distributions shows that non-dividing cells make up a significant percentage of the population; discarding them does not give holistic population data. 
 
- The number of cells that don't divide are an integral part of a strain's phenotype. 

- The image analysis software was rewritten in order to distinguish single cells from pieces of dirt. Only circular blobs on the agar plates are selected, this excludes dirt on the slide but retains individual cells:

######Example images of non-dividing cells which do pass the criteria set in the image analysis:

<img src="https://www.mediafire.com/convkey/e48f/a5wqjdfwa3v6to36g.jpg" width="210">  <img src="https://www.mediafire.com/convkey/095e/5hfuwtkb4nrunwq6g.jpg" width="250"> <img src="https://www.mediafire.com/convkey/1a90/t2rnobxhrxo20vl6g.jpg" width="225"> 

######Example images of pieces of dirt which **do not** pass the criteria set in the image analysis:

<img src="https://www.mediafire.com/convkey/fd39/23mc10c46rdhqsc6g.jpg" width="270">  <img src="https://www.mediafire.com/convkey/3add/7qwobf2wxkourwx6g.jpg" width="120"> <img src="https://www.mediafire.com/convkey/634f/92qoh4s98sepvi56g.jpg" width="230"> 

####What kind of data:

- Looking for an experimental design that matches the current data so that the new data can be compared to the current data.

- Current data consists of cell growth over 10h with an image taken every 15min. 

- In order to get time courses of similar length, the experiment should, ideally, be automated. 

- In order to be able to capture fast-growing strains over a relatively long time, cells should be inoculated at a lower density than in the current experiment. Thus clonal colonies will take longer to merge and more data for individual lineages will be available over a longer time course. 

####Spiky Behaviour in Growth Curves

The fact that growth curves show more noise at early time points may be due to 
- the image analysis not being able to capture the area as precisely for very small blobs
- early adjustments of the cells to the new environment which results in a non-constant growth rate in the beginning

In order to check whether any fluctuating behaviour can be observed in the area calculations, time courses of the actual filled contours from which the area is calculated are printed. Noise resulting in fluctuating behaviour can be found in these images, however, they cannot be specifically attributed to early time points. A few examples are shown below. 

<img src="https://www.mediafire.com/convkey/c893/sxfotgsbmjtkrts6g.jpg" width="200">  <img src="https://www.mediafire.com/convkey/ebb7/40oi75z4qwep1bl6g.jpg" width="160"> <img src="https://www.mediafire.com/convkey/171e/ocygnbb2yafapo86g.jpg" width="200"> 

And the corresponding growth curves:

<img src="https://www.mediafire.com/convkey/d185/klmboqjaobhuubm6g.jpg" width="200">  <img src="https://www.mediafire.com/convkey/e12c/b68z5hf85bg64g66g.jpg" width="200"> <img src="https://www.mediafire.com/convkey/110c/447ubo7bsvfu7836g.jpg" width="200"> 

####Patterns in Growth Curve Quality 

In order to be able to improve future experiments, issues in the current experiment need to be identified. It is suspected that cell drifting in and out of focus which causes noise in the form of spiky behaviour in the growth curves (examples are shown at the top of the page). Focusing issues may be the result of an uneven agar surface. An additional source of error may arise from dirt on the slide which interfere with cell growth. 

Focusing issues should result in a spatial correlation of noisy and well-behaved growth curves. Each blob in the final image of the time course was thus colour-coded according to the range of its studentized residuals, where red displays a very wide range and yellow a very narrow range.
 
Out of curiosity, the centre of the coloured blobs was shaded according the the growth rate of the colony, such that colonies with a fast growth rate have a white centre and those with do not grow at all have a black centre. Links below the images allow for a download of each image to be accessed in order to be able to zoom in into specific pins of the plate. 

The data for both plates is based on a time course of 10h. The above image displays all growth curves without any filter whereas the below image displays all growth curves which have passed the image analysis checks for valid growth curves (see Post 6). 

*It is important to note that because the unfiltered data contains much more noise the colour range for the residuals corresponds to the log scale of the residuals whereas those for the filtered data are on the original scale.*

<img src="https://www.mediafire.com/convkey/cb47/r4h3pq1681gcpzy6g.jpg " width="800"> 

[Image link](https://www.mediafire.com/convkey/c58c/p7t04tfbp9jh7kt6g.jpg) 

<img src="https://www.mediafire.com/convkey/c58c/p7t04tfbp9jh7kt6g.jpg" width="800"> 

[Image link](http://www.mediafire.com/view/p7t04tfbp9jh7kt/ResRateColMap_Filtered_Norm_35.png)

Although no drastic pattern is immediately apparent, it is evident that the centre-left and the top-right of the first image contain the most red (i.e. badly-behaved) growth curves. These growth curves are in accordance with the fact that the centre-left and top right of the bottom images contain the least growth curves. 

It is also interesting to note that, as can be observed in the second image fast growing lineages are often near other fast growing lineages, whereas slow growing lineages also form loosely distributed clusters. This may be correlated to the nutrient availability on the plate. 
