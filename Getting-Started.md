### Download the example_wrapper.sh script.
You can do this by just clicking [here](https://raw.github.com/HappyPenguin/DTI_PROCESSING/master/example_wrapper.sh) and then saving the file to your data directory.

> DEFINITION: Data directory.
> When I use the term data directory I'm referring to the "top" directory that contains everything you need for your particular study. So, for example, if I were working on a calibration study I might make a directory called CALIBRATION_STUDY and all my data and analyses would be inside that directory. In this example, CALIBRATION_STUDY is my data directory.

### Set up your data
Your first step is to arrange your data such that every subject has a folder containing their dti.nii.gz, bvals and bvecs_orig files. See the [Instructions-for-dti_preprocessing.sh wiki page](https://github.com/HappyPenguin/DTI_PROCESSING/wiki/Instructions-for-dti_preprocessing.sh) for a description of these files.

In order to keep your data directory nice and clean I keep my subject data in a folder called SUB_DATA. This is my subject data directory.

> DEFINITION: Sub data directory
> This directory sits inside the data directory and is called SUB_DATA.
> (It doesn't have to be called SUB_DATA, but I think it's a pretty sensible name, and that's the convention I've used for my examples)

So for example in your sub data directory you might see a whole bunch of folders called:

* n001
* n002
* ...
* n192
* n193

And the insides of each of these folders would look exactly the same:
* dti.nii.gz
* bvals
* bvecs_orig

### Run dti_preprocessing.sh

Now you're ready to run the dti_preprocessing.sh script. (See [Instructions-for-dti_preprocessing.sh wiki page](https://github.com/HappyPenguin/DTI_PROCESSING/wiki/Instructions-for-dti_preprocessing.sh) for more information).