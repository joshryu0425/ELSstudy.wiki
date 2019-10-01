# GLM Normalized space analysis in SPM

The advantage of using the normalized space from the voxel-wise statistical comparison that the method allows. 

## Preprocessing
Done in **preprocessing_spm.m**
For each subject, we coregister the individual images to their structural images, which we warp into the MNI space. Then, to mitigate the effects of the spatial warping, we smooth the images with a kernel (6mm isotropic).

## Normalizing the beta values
Done in **normalize_betas.m **
SPM does not initially normalize the beta values. 

Script **script_190920.m** and **extract_beta.sh** normalizes the betas in both individual space and the normalized space. It also extracts the rois from the individual space. 
 
## Generating t-contrasts


