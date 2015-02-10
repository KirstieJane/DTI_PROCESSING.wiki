### Set up
When you start this script you should have two files in your individual subject's HIGH_RES directory:

* highres.nii.gz --> the subject's mprage file
* center_of_mass --> a text file containing the location of the center of mass in voxel (not mm) coordinates

Your highres.nii.gz file needs to be in FSL's standard orientation (open up the MNI standard brain to see which way the nose should be facing!). You can achieve this by typing:

`fslreorient2standard highres.nii.gz highres.nii.gz`

Make sure you've done this *before* you create the center_of_mass file! And note that you're overwriting the original file so make sure you know where your backup is before you run the command ;)

To make the center_of_mass file (note the US spelling of center) you need to open up the highres.nii.gz file and click right in the center of the corpus callosum. I generally choose the point where the fornix meets the corpus callosum, but it doesn't really matter.

![](https://github.com/HappyPenguin/DTI_PROCESSING/blob/master/WIKI_RESOURCES/center_of_mass_example_image_small.jpg)

You then save the voxel coordinates of that point to the text file with the command:

`echo "<x> <y> <z>" > center_of_mass`

Where <x> <y> <z> are the coordinates and the command is inside your subject's MPRAGE directory.

For example:

`echo "60 180 230" > center_of_mass`

This step is just to stop the bet algorithm from getting distracted by the neck :)

There is also an option to turn off freesurfer's recon-all step, simply by typing "no" for the freesurfer_option

***
### Run the script
To run the script just type:  

    mprage_processing.sh <mprage_dir> <sub_id> <freesurfer_option>

For example:  

    mprage_processing.sh ${mprage_dir} ${sub_id} ${freesurfer_option}

or

    mprage_processing.sh /home/kw401/MRIMPACT/ANALYSES/1106/t1/MPRAGE 1106t1 yes

***
### Files that are created

(Not up to date. There are more files created.)

At the end there should be a folder for every subject inside the freesurfer analysis directory.