If you've run the dti_preprocessing.sh script, you can take this paragraph and put in in your methods section.

> Analyses were performed using tools from FDT (for Functional MRI of the Brain (FMRIB) Diffusion Toolbox) part of FSL 4.1 (Smith et al, 2004; Woolrich et al, 2009). Brain volumes were skull stripped using the Brain Extraction Tool (Smith, 2002) and a 12 parameter affine registration to the first non-diffusion weighted volume was applied to correct for head motion and eddy current distortions introduced by the gradient coils. A diffusion tensor model was fitted to the data in a voxelwise fashion to generate whole-brain maps of the three orthogonal eigenvectors and eigenvalues, mean diffusivity (MD), and fractional anisotropy (FA). We refer to the largest eigenvalue (λ1) as parallel diffusivity and the average of the two remaining eigenvalues as perpendicular diffusivity (λ23).

Remember to reformat the λ1 and λ23 to have subscripts.

**References:**

Smith, S. M. et al. Advances in functional and structural MR image analysis and implementation as FSL. Neuroimage 23, S208 (2004).

Woolrich, M. W. et al. Bayesian analysis of neuroimaging data in FSL. Neuroimage 45, S173–S186 (2009).

Smith, S. M. Fast robust automated brain extraction. Human brain mapping 17, 143–155 (2002).