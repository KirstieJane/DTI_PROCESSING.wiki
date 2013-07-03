### Set up
You must have run both dti_preprocessing.sh and mprage_processing.sh to completion

***
### Run the script
To run the script just type:  

    registrations.sh <dti_data_folder> <mprage_data_folder> <sub_id>

For example:  

    registrations.sh ${dti_dir} ${mprage_dir} ${sub}  

or

    dti_preprocessing.sh /home/kw401/MRIMPACT/1106/t1/DTI /home/kw401/MRIMPACT/1106/t1/MPRAGE 1106t1

***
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
