### Download this repository from GitHub
The first thing you need to do is download the code.

Click on the "Download Zip" button and save wherever you want to keep your scripts.

Next, unzip the folder and extract the contents.

You might want to rearrange where the files go etc. That is totally fine, go ahead :)

Personally, I'd suggest keeping your scripts in a particular folder. It could be called SCRIPTS (for example).

### Make your scripts executable

Now you're ready to get started using this code. But, the script needs to be executable first.

To do this type from inside your SCRIPTS folder:

`chmod +x *`

Or, if you don't want to bother changing into your directory you could just as equally type:

`chmod +x /home/kw401/SCRIPTS/*`

if your SCRIPTS directory happened to be in my home directory (unlikely as this may be).

Clearly you could edit that command to point to the path of _your_ SCRIPTS directory.

### Set up your data
Your first step is to arrange your data such that every subject has a folder containing their dti.nii.gz, bvals and bvecs_orig files. See the [Instructions-for-dti_preprocessing.sh wiki page](https://github.com/HappyPenguin/DTI_PROCESSING/wiki/Instructions-for-dti_preprocessing.sh) for a description of these files.

So for example in your DATA directory you might see a whole bunch of folders called:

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