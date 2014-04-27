### Set up
When you start this script you should have three files in your individual subject's DTI directory:

* dti.nii.gz --> your 4D dti file with each volume being an acquisition associated with a different diffusion direction.  
* bvals      --> the b-value associated with each volume. This file should be just a list of numbers on one line.  
* bvecs_orig --> the b-vector associated with each diffusion direction. This file should be 3 lines of numbers with each line representing the x,y,z components of the vectors.  

There is one decision to make: whether to run bedpostx or not. This step can take quite a long time, so if you want a quick analysis then set this option to "no" otherwise type "yes".

***
### Run the script
To run the script just type:  

    dti_preprocessing.sh <dti_data_folder> <sub_id> <bedpost_option>

For example:  

    dti_preprocessing.sh ${dti_dir} ${sub_id} ${bedpost_option}

or

    dti_preprocessing.sh /home/kw401/MRIMPACT/1106/t1/DTI 1106t1 no

***
### Files that are created
At the end you should have a whole bunch more files and folders in your subject's DTI folder

_Files:_  
* bvals
* bvecs
* bvecs_orig
* dti.nii.gz
* dti_ec.nii.gz
* dti_ec_brain.nii.gz
* dti_ec_brain_mask.nii.gz
* dti_ec.ecclog

_Folders:_  
* BEDPOSTX
    * bvals
    * bvecs
    * data.nii.gz
    * nodif_brain_mask.nii.gz
* BEDPOSTX.bedpostX
    * bvals
    * bvecs
    * commands.txt
    * dyads1_dispersion.nii.gz
    * dyads1.nii.gz
    * dyads2_dispersion.nii.gz
    * dyads2.nii.gz
    * dyads2_thr0.05.nii.gz
    * logs
    * mean_dsamples.nii.gz
    * mean_f1samples.nii.gz
    * mean_f2samples.nii.gz
    * mean_fsamples.nii.gz
    * mean_ph1samples.nii.gz
    * mean_ph2samples.nii.gz
    * mean_S0samples.nii.gz
    * mean_th1samples.nii.gz
    * mean_th2samples.nii.gz
    * merged_f1samples.nii.gz
    * merged_f2samples.nii.gz
    * merged_ph1samples.nii.gz
    * merged_ph2samples.nii.gz
    * merged_th1samples.nii.gz
    * merged_th2samples.nii.gz
    * monitor
    * nodif_brain_mask.nii.gz
* FDT
    * 1106t1_FA.nii.gz
    * 1106t1_L1.nii.gz
    * 1106t1_L23.nii.gz
    * 1106t1_L2.nii.gz
    * 1106t1_L3.nii.gz
    * 1106t1_MD.nii.gz
    * 1106t1_MO.nii.gz
    * 1106t1_S0.nii.gz
    * 1106t1_V1.nii.gz
    * 1106t1_V2.nii.gz
    * 1106t1_V3.nii.gz
* LOGS
    * bedpostx
    * bet
    * dtifit
    * eddycorrect
    * tbss
* TBSS
    * FA
        * 1106t1_FA_FA_mask.nii.gz
        * 1106t1_FA_FA.nii.gz
        * 1106t1_FA_FA_to_target.log
        * 1106t1_FA_FA_to_target.mat
        * 1106t1_FA_FA_to_target_warp.msf
        * 1106t1_FA_FA_to_target_warp.nii.gz
        * reverse_fnirt_warp.nii.gz
        * slicesdir
        * target.nii.gz
        * tbss_logs
    * origdata
        * 1106t1_FA.nii.gz