There are three steps to getting started. Setting up your data, downloading the example_wrapper script and editing it to your needs, and running that wrapper script for all your participants.

### 1. Set up your data
Your first step is to arrange your data such that every subject has a folder containing their dti.nii.gz, bvals and bvecs_orig files (for DTI analyses), and high_res.nii.gz and center_of_mass files (for MPRAGE analyses). See the [Instructions-for-dti_preprocessing.sh wiki page](https://github.com/HappyPenguin/DTI_PROCESSING/wiki/Instructions-for-dti_preprocessing.sh) or [Instructions-for-mprage_processing.sh wiki page](https://github.com/HappyPenguin/DTI_PROCESSING/wiki/Instructions-for-mprage_processing.sh) for a description of these files.

Before you carry on with these instructions let's make sure we're on the same page with a couple of definitions.

> DEFINITION: **Data directory.**

> When I use the term data directory I'm referring to the "top" directory that contains everything you need for your particular study. So, for example, if I were working on a calibration study I might make a directory called CALIBRATION_STUDY and all my data and analyses would be inside that directory. In this example, CALIBRATION_STUDY is my data directory.

In order to keep your data directory nice and clean I keep my subject data in a folder called SUB_DATA. This is my subject data directory.

> DEFINITION: **Subject data directory**

> This directory sits inside the data directory and is called SUB_DATA.
> (It doesn't have to be called SUB_DATA, but I think it's a pretty sensible name, and that's the convention I've used for my examples)

You data must already be in nii.gz format, and with bvecs and bvals in the FSL format. Once you have those put them into the subject's directories in your **subject data dir**.

So for example, you might see a whole bunch of folders inside SUB_DATA called:

* n001
* n002
* ...
* n192
* n193

These are your subject IDs. You also need a **sublist** file, which literally just contains a list of these IDs. Save this file (called sublist) in the **data directory**.

> DEFINITION: **Subject's individual directory**

> This directory sits inside the subject data directory and is named using the subject ID.
> The inside of every subject's individual directory should look identical. This is the part that makes it very easy to do the same preprocessing steps for everyone.
> You can find a list of all the subject IDs in the **sublist** file that is saved in the **data directory**.

####Inside the subject's individual directories:

Each of the individual subject's folders should contain two directories:
* DTI
* MPRAGE

####Inside the DTI directory:

You should have three files:
* dti.nii.gz
* bvals
* bvecs_orig

(See [Instructions-for-dti_preprocessing.sh wiki page](https://github.com/HappyPenguin/DTI_PROCESSING/wiki/Instructions-for-dti_preprocessing.sh) for a description of these files.)

####Inside the MPRAGE directory:

You should have two files:
* high_res.nii.gz
* center_of_mass

(See [Instructions-for-mprage_processing.sh wiki page](https://github.com/HappyPenguin/DTI_PROCESSING/wiki/Instructions-for-mprage_processing.sh) for a description of these files.)

***

### 2. Download the example_wrapper.sh script.
You can do this by just clicking [here](https://raw.github.com/HappyPenguin/DTI_PROCESSING/master/example_wrapper.sh) and then saving the file to your **data directory**.

Save the file as wrapper.sh (or whatever you'd like to call it).

Now open it in a text editor and see if you need to change anything. If you've set everything up as described here then you should be able to just run it....but it's worth taking a moment to see if you can understand what's going on anyway!

***

### 3. Run your wrapper.sh script
Make sure that your wrapper is executable (I'm assuming your working on a linux system here) by changing into your **data directory** and typing `chmod +x wrapper.sh`.

Now run the wrapper by typing `./wrapper.sh`.