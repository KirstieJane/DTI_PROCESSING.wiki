### Set up
You must have run both dti_preprocessing.sh and mprage_processing.sh to completion

***
### Run the script
To run the script just type:  

    registrations.sh <dti_data_folder> <mprage_data_folder> <dti_run> <eddy_b0_vol>

For example:  

    registrations.sh ${dti_dir} ${mprage_dir} ${scan} ${b0}

or:

    registrations.sh 1106/t1/DTI 1106/t1/MPRAGE DTI_2A 14

***
### Dealing with multiple DTI acquisitions

If you only have one DTI acquisition then everything is easy. You just assign that DTI directory to the dti_dir variable and leave the dti_run variable blank. The REG directory will be made at the same level as the MPRAGE directory.

If, for example, you have two different DTI runs though, you'll have to register them separately to the MPRAGE. In this case your dti_dir variable will be the directory that contains folders containing both runs.

    eg: dti_dir = SUB_DATA/337_A1/DTI_64D_1A 
        dti_run = DTI_1

So you'll pass the directory name to the 


### Files that are created
At the end you should have a whole bunch more files and folders in a folder called REG that is at the same level as your DTI folder.

_Files:_  
* diffB0_TO_highres.mat
* diffFA_TO_highres.mat
* freesurfer_TO_highres.mat
* highres_TO_diffB0.mat
* highres_TO_diffFA.mat
* highres_TO_freesurfer.mat
* highres_TO_MNI152.mat
* highres_TO_MNI152_nlwarp.nii.gz
* MNI152_TO_highres.mat
* MNI152_TO_highres_nlwarp.nii.gz
