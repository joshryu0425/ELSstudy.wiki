# Normalized space analysis, using GLM in SPM

One advantage of using the normalized space is that it allows the voxel-wise statistical comparison across subjects. 

## Preprocessing
Implemented in **preprocessing_spm.m**

For each subject, we coregister the individual images to their structural images, which we warp into the MNI space. Then, to mitigate the effects of the spatial warping, we smooth the images with a kernel (6mm isotropic).

## GLM 
The design matrices are contained in every individual subject glm folders.

## Normalizing the beta values
Implemented in **normalize_betas.m**
After running the GLMs, each of the betas are normalized with the GLM results. Note that standard SPM analysis does not initially normalize the beta values:
1. Raw Beta value: standard SPM analysis. Each of the beta values are obtained from the unnormalized functional image values.
2. SNR (beta_snr): Each of the beta values are divided by the standard deviation of the residuals.
3. Percent change (beta_PCraw): Each of the beta values are divided by the mean run activation.

Scripts used:
**script_190920.m** and **extract_beta.sh** normalizes the betas in both individual space and the normalized space. The script also extracts the rois from the individual space. 
 
## Generating contrasts
Implemented in **generateContrasts.m**

Here, we create contrast images, subtracting beta values (or normalized beta values) from one condition to another condition.

Contrasts created:
1. anticipation of gain vs. neutral
2. anticipation of loss vs. neutral
3. anticipation of gain vs. anticipation of loss
4. gain outcome vs. neutral
5. loss outcome vs. neutral
6. gain outcome vs. loss outcome
7. anticipation of gain vs. gain outcome
8. anticipation of loss vs. loss outcome

These values are stored in the contrast folder of the respective subject glm folders. 
For instance, in: _/oak/stanford/groups/iang/users/lrborch/ELSReward/Data/T1/009-T1/glm_normSpace_

In addition, in this step:
* t-statistics map are create for the unnormalized beta values, via courtesy of spm contrast manager.
* The same files are created for the subject space glm results.

scripts: **generateContrast.sh** is used to generate contrasts for both normalized and individual space.

## Group SPM
Implemented in **secondlevel.m**

Here, we collect all the contrast conditions and run a group GLM using the summary statistics approach.




