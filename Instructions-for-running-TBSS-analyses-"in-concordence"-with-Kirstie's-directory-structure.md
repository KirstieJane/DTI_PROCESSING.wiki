After you've run the individual participants through dti_preprocessing.sh you're ready to either stay with Kirstie's code (which - as of May 2014 - is not well documented!) or blaze off on your own.

If you'd like to do your own thing - by following the instructions on the FSL TBSS wiki [fsl.fmrib.ox.ac.uk/fsl/fslwiki/TBSS/UserGuide] - you can leave yourself open to still utilizing some of the later code in the pipeline if you set up your data in the same directory structure as Kirstie:

TBSS_ANALYSES Directory Structure

In the same directory (data_dir) as SUB_DATA, create a folder called TBSS_ANALYSES.

Inside TBSS_ANALYSES create folders called

* GLM
* PRE_PROCESSING
* RESULTS

When you start running the tbss analysis code [fsl.fmrib.ox.ac.uk/fsl/fslwiki/TBSS/UserGuide] run it *inside the PRE_PROCESSING directory*. So, when the FMRIB team suggest you work in a folder called mytbss, you're actually going to work in a folder called TBSS_ANALYSES/PRE_PROCESSING/

When you're done running the four tbss steps you should end up with the following directories inside PRE_PROCESSING:

* FA
* origdata
* stats

And if you run tbss_non_FA you'll get these additional folders:
* L1
* L23
* MD
* MO

### Setting up your design and contrast files

You're going to set up your statistical tests inside the GLM directory. The first step is to create a directory for each "group". If you're using all your data points you'd probably call this ALL. If you wanted to split your sample for any reason: eg: to test for a correlation only within boys, you might create another folder called BOYS.

Some examples of group directories that you would create inside your GLM:
* ALL
* OCD
* BOYS
* MED
* ASD

Inside your GLM/<group> folder you need to save your design.mat and design.con files. Name them more sensibly than that though! If you're correlating with age call them `Corr_Age.mat` and `Corr_Age.con`. If you're conducting a t-test on gender then call them `TTest_MaleFemale.mat` and `TTest_MaleFemale.mat`.

I strongly suggest that t-test contrasts are set up so that the first contrast is 1 -1 and the second is -1 1, with the first EV being the first part of the file name, and the second the second part. So for TTest_MaleFemale I would have two columns, the first 1s for all the males and 0s for all the females, and the second 1s for all the females and 0s for all the males. My TTest_MaleFemale.con file would have the first line of the matrix be 1 -1 and the second -1 1.

For more information on setting up design matrices and contrast files for randomise see [the FSL Randomise User Guide](http://fsl.fmrib.ox.ac.uk/fsl/fslwiki/Randomise/UserGuide) and some examples on [the FSL FEAT User Guide page](http://fsl.fmrib.ox.ac.uk/fsl/fslwiki/FEAT/UserGuide#Single-Group_Average_.28One-Sample_T-Test.29).

When you run the randomise command make sure to set the output root name to TBSS_ANALYSES/RESULTS/<group>/<test>/FA (if you're running an FA test). Test would be appropriate to the design matrix, eg:

* TBSS_ANALYSES/RESULTS/ALL/TTest_MaleFemale/FA for the TBSS_ANALYSES/GLM/ALL/TTest_MaleFemale.mat design file
* TBSS_ANALYSES/RESULTS/ALL/Corr_Age/FA for the TBSS_ANALYSES/GLM/ALL/Corr_Age.mat design file
* TBSS_ANALYSES/RESULTS/BOYS/Corr_Age/FA for the TBSS_ANALYSES/GLM/BOYS/Corr_Age.mat design file

*** KIRSTIE - you need to update with some info about the subs file!!

