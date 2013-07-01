When you start this script you should have three files in your individual subject's DTI directory:

* dti.nii.gz --> your 4D dti file with each volume being an acquisition associated with a different diffusion direction.
* bvals      --> the b-value associated with each volume. This file should be just a list of numbers on one line.
* bvecs_orig --> the b-vector associated with each diffusion direction. This file should be 3 lines of numbers with each line representing the x,y,z components of the vectors

To run the script just type:
dti_preprocessing <dti_data_folder> <sub_id>
    eg: dti_preprocessing.sh ${dti_dir} ${sub_id}
    eg: dti_preprocessing.sh /home/kw401/MRIMPACT/005/t1/DTI 005

When this script starts you should have just three files in your 