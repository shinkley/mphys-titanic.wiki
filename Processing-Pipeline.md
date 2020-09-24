*Method*
We developed a pipeline, written in Python, for all our Keck image sequences, which can be separated into pre-processing, registering, post-processing and calibrating. The flow chart of our reduction pipeline can be seen in figure 3.1. First, flat-field, sky subtraction, bad-pixel and distor- tion corrections are applied to each frame in the sequence to remove unwanted noise and defects induced by the imager. Then, frames are aligned and registered by fitting the translucent spot at the centre of the coronagraphic mask with a Gaussian. Frames are discarded if they are over- saturated or will not align. After centring the image sequence, the PSF subtraction is applied to each frame to remove the speckle and compute the final image.

For PSF subtraction, we perform PCA from Soummer et al. (2012), Quanz (2012) and LLSG from (Gomez Gonzalez et al., 2016) to model the optimal PSF, which can be used with matrix decomposition to remove the speckle pattern. These methods are available from Vortex Imaging Package (Gonzalez et al., 2017) in Python. We optimise the balance between the presence of speckle noise and the intensity of planetary signals. 


Assuming the detection limit is the faintest speckle, calculating the SNR values of that speckle gives us the variation of the SNR to the number of PCs for the PCA. An optimal-PC is applied when the SNR is maximised. The detection map is applied to the residual cube to see if there are any potential astrophysical sources that do not show up in the final image. Optimal SNR is calculated in the PCA to prevent over- or under-subtraction of the stellar speckles.

Therefore, we follow the approach in the Pairet et al. (2019) to build the STIM map, as an attempt to build an unbiased, automated candidate search pipeline. We reorient the residual cube after calculating the residual image. An index is assigned to each pixel, and the intensity is calculated using eq. (2.2) and (2.3). The detection algorithm is applied to the STIM map to identify potential candidates with a specific threshold.

To search for planetary signals in the speckle-dominated region, we adopt the detection module in ANDROMEDA (Cantalloube et al., 2015) to build our detection pipeline. Each potential signal is compared with a Gaussian noise profile and the ratio of the semi-major and minor axis. An overly elliptical signal is likely to be an optical imperfection because the speckle-noise tends to be elliptical. We measure its position relative to the host and looked for a co-spatial relation in both the residual image and the detection map before following up.
Finally, the contrast (sensitivity) level is calibrated to the reference star. We check against the existing database for the presence of candidates. To confirm an unseen candidate, CPM is calculated to see if it is co-moving with the host. Further analysis, e.g. photometric measurements and CMD analysis, are carried out if it has been confirmed as a co-moving object. These analyses tell us about the mass regime and properties of the candidate.

Figure below shows the flow chart of our data reduction pipeline with an image sequence of a science target, excluding additional measurements for any discoveries. Residual images, detection maps and output of sensitivity curve for both PCA and LLSG are saved. Sensitivity of each target is required to quantify the detection limit and occurrence rate of the planets for this survey. (Credit: Alexis Yee Shan Lau)


<img src="https://raw.githubusercontent.com/BrendanWilby/mphys-titanic/master/Common/data_pipeline.png" title="Angular" width="500" height="900"> 


References: 
* [Soummer et al., 2012 ](https://iopscience.iop.org/article/10.3847/0004-637X/824/2/117)
* [Gonzalez et al., 2016](https://www.aanda.org/articles/aa/abs/2016/05/aa27387-15/aa27387-15.html)
* [Gonzalez et al., 2017](https://iopscience.iop.org/article/10.3847/1538-3881/aa73d7/pdf)


