## Create a file with a list of the significant t-values and atlas index numbers  

1. The scripts [`GroupAnalyses_ctVol.R`](https://github.com/PennBBL/KaczkurkinHeterogenInternalizing/blob/master/GroupAnalyses_ctVol.R), [`GroupAnalyses_rest.R`](https://github.com/PennBBL/KaczkurkinHeterogenInternalizing/blob/master/GroupAnalyses_rest.R), and [`GroupAnalyses_dti.R`](https://github.com/PennBBL/KaczkurkinHeterogenInternalizing/blob/master/GroupAnalyses_dti.R) each run the relevant model and save a .csv file with the significant t-values and region index numbers.  

## Create an image with t-values assigned to each significant region
1. Use the function [`AssignTValueToAtlas.m`](https://github.com/PennBBL/KaczkurkinHeterogenInternalizing/blob/master/AssignTValueToAtlas.m) to assign the significant t-values to the relevant atlas for input into FSL View.   

2. First, make sure your atlas is in .nii format (not .nii.gz).    
```
   fslchfiletype NIFTI *.nii.gz  
```  
3. Run the function `AssignTValueToAtlas` but check that the paths are correctly specified before running the scripts. There are three scripts (one for each contrast: S1 vs S2, S1 vs TD, and S2 vs TD) for each modality.  

CT:  
[`Run_AssignTValueToAtlas_ct_S1vsS2.m`](https://github.com/PennBBL/KaczkurkinHeterogenInternalizing/blob/master/Run_AssignTValueToAtlas_ct_S1vsS2.m)   
[`Run_AssignTValueToAtlas_ct_S1vsTd.m`](https://github.com/PennBBL/KaczkurkinHeterogenInternalizing/blob/master/Run_AssignTValueToAtlas_ct_S1vsTd.m)  
[`Run_AssignTValueToAtlas_ct_S2vsTd.m`](https://github.com/PennBBL/KaczkurkinHeterogenInternalizing/blob/master/Run_AssignTValueToAtlas_ct_S2vsTd.m)  

Volume:  
[`Run_AssignTValueToAtlas_vol_S1vsS2.m`](https://github.com/PennBBL/KaczkurkinHeterogenInternalizing/blob/master/Run_AssignTValueToAtlas_vol_S1vsS2.m)  
[`Run_AssignTValueToAtlas_vol_S1vsTd.m`](https://github.com/PennBBL/KaczkurkinHeterogenInternalizing/blob/master/Run_AssignTValueToAtlas_vol_S1vsTd.m)  
[`Run_AssignTValueToAtlas_vol_S2vsTd.m`](https://github.com/PennBBL/KaczkurkinHeterogenInternalizing/blob/master/Run_AssignTValueToAtlas_vol_S2vsTd.m)  
  
Rest:  
[`Run_AssignTValueToAtlas_rest_S1vsS2.m`](https://github.com/PennBBL/KaczkurkinHeterogenInternalizing/blob/master/Run_AssignTValueToAtlas_rest_S1vsS2.m)  
[`Run_AssignTValueToAtlas_rest_S1vsTd.m`](https://github.com/PennBBL/KaczkurkinHeterogenInternalizing/blob/master/Run_AssignTValueToAtlas_rest_S1vsTd.m)  
[`Run_AssignTValueToAtlas_rest_S2vsTd.m`](https://github.com/PennBBL/KaczkurkinHeterogenInternalizing/blob/master/Run_AssignTValueToAtlas_rest_S2vsTd.m)  

DTI:  
[`Run_AssignTValueToAtlas_dti_S1vsS2.m`](https://github.com/PennBBL/KaczkurkinHeterogenInternalizing/blob/master/Run_AssignTValueToAtlas_dti_S1vsS2.m)  
[`Run_AssignTValueToAtlas_dti_S1vsTd.m`](https://github.com/PennBBL/KaczkurkinHeterogenInternalizing/blob/master/Run_AssignTValueToAtlas_dti_S1vsTd.m)  
[`Run_AssignTValueToAtlas_dti_S2vsTd.m`](https://github.com/PennBBL/KaczkurkinHeterogenInternalizing/blob/master/Run_AssignTValueToAtlas_dti_S2vsTd.m)  

For example:
```
   matlab -nodesktop
```  
```
   Run_AssignTValueToAtlas_ct_S1vsS2  
```  
This will output an image file (e.g. `ct_signifRegions_S1vsS2.nii`) in the folder you specified.  

## Visualize in FSL View  
1. To open FSL View on the server:  
```
   cd /data/jux/BBL/projects/pncHeterogeneity/images
```  
```
   fslview /share/apps/fsl/5.0.8/data/standard/MNI152_T1_1mm_brain.nii.gz ct_signifRegions_S1vsS2.nii &
```  
2. Settings:  
   1. To change the colors palette, click on the `i` icon at the bottom of the window to open the Overlay Information Dialog box. Change grayscale to blue-lightblue or red-yellow, depending on the direction of the results. Close.  
   2. We used the voxel coordinates of x=91, y=109, z=86 for all modalities.  
   3. Set the range where min and max correspond to the lowest and highest t-values for the relevant modality.  
      1. To make sure you don't cut off regions close to the min and max, set your min and max just outside the range (e.g., min-max of 2.4-5.76 should be set as 2.39-5.77).
   4. Use the button that looks like a circle overlaid on crosshairs in the top tool bar to toggle the crosshairs off.  
   5. Use the button that looks like an eye to change the view to three brain panels side by side.  
3. Take a screenshot of each brain orientation.  
4. See [Adobe Photoshop Tips](https://github.com/PennBBL/tutorials/wiki/Adobe-Photoshop-Tips) for instructions on removing the black background and adding drop shadows.  