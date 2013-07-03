If you've run the mprage_processing.sh script you can take some of these sentences and put them in your methods section (as appropriate).

> The high resolution T1-weighted structural scan was brain extracted using FSL's Brain Extraction Tool (BET; Smith, 2002) and segmented into white matter, grey matter and cerebrospinal fluid using FMRIB'S Automated Segmentation Tool (FAST; Zhang et al, 2001).
  

> The high resolution T1-weighted structural scan was linearly registered into the MNI152 standard space using FMRIB's Linear Image Registration Tool (FLIRT; Jenkinson et al, 2002; Jenkinson et al, 2001) and this alignment was further refined using FMRIB's Nonlinear Image Registration Tool (FNIRT).

Note that I don't know of a reference for FNIRT....this might be worth checking out (it isn't on the [FNIRT help page](http://fsl.fmrib.ox.ac.uk/fsl/fslwiki/FNIRT)).

Freesurfer has a [huuuge paragraph about its methods] (https://surfer.nmr.mgh.harvard.edu/fswiki/FreeSurferMethodsCitation) so I'm not going to re-write that here at the moment. If I come up with a shortened version I'll put it up.

### References
Zhang, Y. and Brady, M. and Smith, S. Segmentation of brain MR images through a hidden Markov random field model and the expectation-maximization algorithm. IEEE Trans Med Imag, 20(1):45-57, 2001. 

Jenkinson, M., Bannister, P., Brady, J. M. and Smith, S. M. Improved Optimisation for the Robust and Accurate Linear Registration and Motion Correction of Brain Images. NeuroImage, 17(2), 825-841, 2002.

Jenkinson, M. and Smith, S. M. A Global Optimisation Method for Robust Affine Registration of Brain Images. Medical Image Analysis, 5(2), 143-156, 2001.

Greve, D.N. and Fischl, B. Accurate and robust brain image alignment using boundary-based registration. NeuroImage, 48(1):63-72, 2009. 