### Set up
When you start this script you should have two files in your individual subject's MPRAGE directory:

* high_res.nii.gz --> the subject's mprage file
* center_of_mass --> a text file containing the location of the center of mass in voxel coordinates

To make the center_of_mass file (note the US spelling of center) you need to open up the high.res.nii.gz file and click right in the center of the corpus callosum. I generally choose the point where the fornix meets the corpus callosum, but it doesn't really matter. This step is just to stop the bet algorithm from getting distracted by the neck :)

***
### Run the script
To run the script just type:  

    mprage_processing.sh <mprage_dir> <sub_id>

For example:  

    mprage_processing.sh ${mprage_dir} ${sub_id}  

or

    mprage_processing.sh /home/kw401/MRIMPACT/ANALYSES/1106/t1/MPRAGE 1106t1

***
### Files that are created

(Not up to date. There are more files created.)

At the end there should be a folder for every subject inside the freesurfer analysis directory.