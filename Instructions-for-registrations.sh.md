### Set up
You must have run both dti_preprocessing.sh and mprage_processing.sh to completion

In particular the script looks for the following files:

* ${dti_dir}/dti_ec_brain.nii.gz
* ${dti_dir}/TBSS/FA/${sub}_FA_FA_to_target_warp.nii.gz
* ${dti_dir}/TBSS/FA/reverse_fnirt_warp.nii.gz
* ${mprage_dir}/highres.nii.gz
* ${mprage_dir}/highres_brain.nii.gz

And if you have run recon-all (with the freesurfer_option set to 'yes')

* ${surf_dir}/mri/rawavg.mgz
* ${surf_dir}/mri/orig.mgz

***
### Running the script
To run the script just type:  

    registrations.sh <dti_data_folder> <mprage_data_folder> <surf_data_folder> <reg_folder> <dti_run> <eddy_b0_vol>

For example:  

    registrations.sh ${dti_dir} ${mprage_dir} ${surf_dir} ${reg_dir} ${scan} ${b0}

or:

    registrations.sh 1106/t1/DTI 1106/t1/MPRAGE 1106/t1/MPRAGE/SURF 1106/t1/REG DTI_2A 14

If you haven't run freesurfer then just replace the ${surf_dir} with NO:

    registrations.sh ${dti_dir} ${mprage_dir} NO ${reg_dir} ${scan} ${b0}
    
The reg folder is the location that registration files will be saved. I suggest calling it REG and putting it at the same level as the DTI and MPRAGE folders.

***
### Dealing with multiple DTI acquisitions

If you only have one DTI acquisition then everything is easy. You just assign that DTI directory to the dti_dir variable and leave the dti_run variable blank. The REG directory will be made at the same level as the MPRAGE directory.

If, for example, you have two different DTI runs though, you'll have to register them separately to the MPRAGE. In this case your dti_dir variable will be the directory that contains folders containing both runs.

    eg: dti_dir = SUB_DATA/337_A1/DTI_64D_1A 
        dti_run = DTI_1

There will still be a REG folder created at the same level as the MPRAGE, and that will contain the transforms from MPRAGE to MNI space. But you'll also create a directory inside that REG directory called <dti_run> (eg: REG/DTI_1) and that folder will contain the transformations from the specific DTI space to MPRAGE and MNI spaces.

***
### Files that are created

This code provides all the possible transformations you may need for region of interest analyses. The files that are created either give you the option to perform a linear transform (*.mat files) or a nonlinear warp (*.nii.gz files).

Inside the REG folder will definitely be:

_Files:_  
* freesurfer_TO_highres.mat
* highres_TO_freesurfer.mat
* highres_TO_MNI152_1mm.mat
* highres_TO_MNI152_2mm.mat
* highres_TO_MNI152_NL.nii.gz
* MNI152_1mm_TO_highres.mat
* MNI152_2mm_TO_highres.mat
* MNI152_TO_highres_NL.nii.gz

If you have a separate DTI folder (for different acquisitions) you'll find the following files inside there.
If not they'll be in the REG folder with the files above
* diffB0_TO_highres.mat
* diffB0_TO_freesurfer.mat
* diffB0_TO_MNI152_1mm.mat
* diffB0_TO_MNI152_2mm.mat
* diffB0_TO_highres_BBR.mat
* diffB0_TO_freesurfer_BBR.mat
* diffB0_TO_MNI152_1mm_BBR.mat
* diffB0_TO_MNI152_2mm_BBR.mat
* highres_TO_diffB0.mat
* freesurfer_TO_diffB0.mat
* MNI152_1mm_TO_diffB0.mat
* MNI152_2mm_TO_diffB0.mat
* highres_TO_diffB0_BBR.mat
* freesurfer_TO_diffB0_BBR.mat
* MNI152_1mm_TO_diffB0_BBR.mat
* MNI152_2mm_TO_diffB0_BBR.mat
* diffFA_TO_MNI152_direct_NL.nii.gz
* MNI152_TO_diffFA_direct_NL.nii.gz

(Note: if you've turned freesurfer_option to "no", then those files won't be created!)