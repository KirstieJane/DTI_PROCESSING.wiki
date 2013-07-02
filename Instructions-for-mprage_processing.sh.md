### Set up
When you start this script you should have all of your individual subject's mprage files in the Freesurfer analysis directory:

* high_res_\<subid>.nii.gz --> one subject's mprage file, for example: high_res_1106t1.nii.gz

***
### Run the script
To run the script just type:  

    mprage_processing_freesurfer.sh freesurfer_analysis_dir sub_id

For example:  

    mprage_processing_freesurfer.sh ${freesurfer_analysis_dir} ${sub_id}  

or

    mprage_processing_freesurfer.sh /home/kw401/MRIMPACT/ANALYSES/FREESURFER_ANALYSES/ 1106t1

***
### Files that are created
At the end there should be a folder for every subject inside the freesurfer analysis directory.