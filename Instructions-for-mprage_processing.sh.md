### Set up
When you start this script you should have two files in your individual subject's MPRAGE directory:

* high_res.nii.gz --> the subject's mprage file
* center_of_mass --> a text file containing the location of the center of mass in voxel coordinates

***
### Run the script
To run the script just type:  

    mprage_processing.sh \<mprage_dir> \<sub_id>

For example:  

    mprage_processing.sh ${mprage_dir} ${sub_id}  

or

    mprage_processing.sh /home/kw401/MRIMPACT/ANALYSES/1106/t1/MPRAGE 1106t1

***
### Files that are created


At the end there should be a folder for every subject inside the freesurfer analysis directory.