### Downloading from GitHub
The first thing you need to do is download the code.

Click on the "Download Zip" button and save wherever you want to keep your scripts.

Next, unzip the folder and extract the contents.

You might want to rearrange where the files go etc. That is totally fine, go ahead :)

### Make your script executable

Now you're ready to get started using this code. But, the script needs to be executable first.

To do this type:

`chmod +x dti_preprocessing.sh`

### Order of processing
Your first step is to arrange your data such that every subject has a folder containing their dti.nii.gz, bvals and bvecs_orig files. See the [Instructions-for-dti_preprocessing.sh wiki page](https://github.com/HappyPenguin/DTI_PROCESSING/wiki/Instructions-for-dti_preprocessing.sh) for a description of these files.

Next, run the dti_preprocessing.sh script. (See [Instructions-for-dti_preprocessing.sh wiki page](https://github.com/HappyPenguin/DTI_PROCESSING/wiki/Instructions-for-dti_preprocessing.sh) for more information).