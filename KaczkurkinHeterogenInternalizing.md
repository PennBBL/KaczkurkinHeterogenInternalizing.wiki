Author: Antonia Kaczkurkin    |    Date: 07/21/2019     |     Replicator: Erica Baller  

For the R version and package dependencies used, the R-markdown scripts [`Rdependencies.Rmd`](https://github.com/PennBBL/KaczkurkinHeterogenInternalizing/blob/master/Rdependencies.Rmd) and [`Dependencies_mgcViz.Rmd`](https://github.com/PennBBL/KaczkurkinHeterogenInternalizing/blob/master/Dependencies_mgcViz.Rmd) compile the output into the html files which can be viewed with the following links: [`Rdependencies.html`](http://htmlpreview.github.com/?https://github.com/PennBBL/KaczkurkinHeterogenInternalizing/master/Rdependencies.html) and [`Dependencies_mgcViz.html`](http://htmlpreview.github.com/?https://github.com/PennBBL/KaczkurkinHeterogenInternalizing/master/Dependencies_mgcViz.html).

All scripts can be found on github and on the BBL server here: `/data/jux/BBL/projects/pncHeterogeneity/scripts/KaczkurkinHeterogenInternalizing`

## Data preparation  
Use the script [`DataPrep.R`](https://github.com/PennBBL/KaczkurkinHeterogenInternalizing/blob/master/DataPrep.R) to preprocess the data. The script will:  
1. Load all data files.  
2. Transform variables:  
   1. Transform age from months to years and define age squared.  
   2. Recode male as 0 and female as 1 and make sex a factor.  
   3. Define a dichotomous race variable (white=1, non-white=0) and make it a factor.  
   4. Z-score the resting state ALFF regions and dti tracts because they are on different scales.  
3. Merge the data files.  
4. Apply exclusions (and calculate how many are missing at each step):  
   1. Exclude based on healthExcludev2 and t1Exclude.  
   2. Exclude those missing clinical data.  
   3. Exclude those missing maternal level of education data.  
   4. Exclude those missing cognitive accuracy data.  
5. Define the psychopathology screening diagnoses (1=diagnosis, 0=typically developing).  
6. Subset the data to just the Depression/Anxiety vs TD sample.  
7. Save the subject level T1 data in a .rds file.  
8. Exclude those on psychiatric psychotropic meds and save as a separate data file for sensitivity analyses.  
9. Apply modality-specific exclusions:   
   1. For resting state connectivity data:  
      1. Exclude based on restExclude and save the file.  
      2. Then exclude based on psychotropic meds and save the file for sensitivity analyses.  
   2. For DTI data:  
      1. Exclude based on dti64Exclude and save the file.  
      2. Then exclude based on psychotropic meds and save the file for sensitivity analyses.  

## Subset for HYDRA  

Use script, [`SubsetForHYDRA.R`](https://github.com/PennBBL/KaczkurkinHeterogenInternalizing/blob/master/SubsetForHYDRA.R) to  
1. Load the subject level T1 .rds file.  
2. Subset only by variables needed for HYDRA (can keep original variable names).  
   NOTE: Covariates and brain features need to be in separate files for HYDRA.  
      1. The features file needs to have:  
         a. The first column containing ID information (e.g., bblid).  
         b. A number of columns with features (e.g., CT and volume JLF values).  
         c. The last column with group label information (-1=control group, 1=group to be subtyped).  
      2. The covariates file needs to have:  
         a. The first column containing ID information (e.g., bblid).  
         b. A number of columns containing information about covariates that should be regressed out (e.g., age and sex).  
3. Check the data:  
   1. The covariates and features files MUST have subjects in the same order. To check that this is true, make sure the correlation between the bblids = 1.  
   2. Check that the files have the expected sample size.  
   3. Check that the names of the variables are in the correct order.  
4. Save as .csv files for input for HYDRA.  

## Run HYDRA  

1. Copy the covariates and brain features files from chead to cbica.  
```
ssh {USERNAME}@cbica-cluster.uphs.upenn.edu
```  
```
sudo -u pncheterogeneity sudosh
```  
```
scp -r {USERNAME}@chead.uphs.upenn.edu:/data/jux/BBL/projects/pncHeterogeneity/subjectData/SubsetsForHYDRA/DepAnxTd* /cbica/projects/pncHeterogeneity/kaczkurkinInternalHeterogen/subjectData
```  

2. Compile the code (only need to do this the first time you run HYDRA).
```
cd /cbica/projects/pncHeterogeneity/kaczkurkinInternalHeterogen/scripts/OldHydraScripts
```  
```
mcc -m oldHydra -I /cbica/projects/pncHeterogeneity/kaczkurkinInternalHeterogen/hydra_package -I /cbica/projects/pncHeterogeneity/HydraDependencies/HydraPackageDependencies/Other
```  

3. Update the submit script.
   1. Make sure your email address (for updates) and the results folder path is specified correctly in [`submit_oldHydra_DepAnxTd_ctVolJLF`](https://github.com/PennBBL/KaczkurkinHeterogenInternalizing/blob/master/submit_oldHydra_DepAnxTd_ctVolJLF). If running multiple analyses (e.g., with different covariates), then create separate results folders and update the results paths in the submit script AND the qsub command for each new run, otherwise the output `HYDRA_results.mat` will get overwritten.
```
cd /cbica/projects/pncHeterogeneity/kaczkurkinInternalHeterogen/scripts/OldHydraScripts
```  
```
emacs submit_oldHydra_DepAnxTd_ctVolJLF
```  

4. Run the qsub command.
```
qsub ./submit_oldHydra_DepAnxTd_ctVolJLF /cbica/projects/pncHeterogeneity/kaczkurkinInternalHeterogen/subjectData/DepAnxTd_ctVolJLF.csv /cbica/projects/pncHeterogeneity/kaczkurkinInternalHeterogen/results/DepAnxTd_ctVolJLF 'covCSV' /cbica/projects/pncHeterogeneity/kaczkurkinInternalHeterogen/subjectData/DepAnxTd_t1_AgeSex.csv
```  

5. Check the status of your qsub by typing: `qstat`  
   1. `r` means running, `qw` means queued and waiting.  
   2. You will get an email when the script starts running and one when it finishes (takes about 30 minutes to 1.5 hours to run, depending on how busy the cluster is and how many subjects and features you have).  

6. Troubleshooting (log files provide helpful info and are in the results folder you specified).  
   1. "WARNING: class label 1 specified in weight is not found."  
      a. Aris (one of the developers of HYDRA) says this is a normal warning.  
      b. This occurs because often when Hydra attempts to split the patient group into a large number of clusters, some of the clusters do not get populated at all.  
   2. "Warning: Matrix is close to singular or badly scaled. Results may be inaccurate."  
      a. Aris says that this should be ok and is most likely happening because some of the covariates are collinear. When hydra tries to regress them out, it tries to invert a matrix which causes this warning.  
      b. This can also happen if you accidentally specify the features file as both the features input and the covariates input.  
   3. "Error using run_hydra_experiment_csv (line 272). Cannot concatenate the table variables '', because their types are double and cell."  
      a. This occurs when there are NAs in your variables. HYDRA cannot handle missing values, so you need to remove these before running HYDRA.  
   4. "Error using eig. Input to EIG must not contain NaN or Inf."  
      a. Erdem says this problem occurs because there probably are two subjects from different classes that have identical features. This happens rarely but when it does it creates division by zero problems in the initialization.  
      b. To circumvent this, you can use the k-means initialization with the parameter `init 2` when you run the script.  

7. Output (HYDRA will output a results .mat file and two log files in your results folder).  
   1. `HYDRA_results.mat` contains:  
      1. `ARI` - Adjusted Rand Index for selecting the optimal K  
         1. Choose the largest ARI to pick the ideal cluster size.  
      2. `CIDX` - cluster assignments for the different solutions.  
         1. CIDX contains one column for each clustering solution, e.g., the first column is the 1 cluster solution (patients vs controls). The second is the 2 cluster solution (2 clusters of patients vs controls), etc.  
      3. `ID` - list of IDs.  
      4. `Clustering` - the different values of K that were examined (default = 10).  
   2. To see the results:  
```
         cd  /cbica/projects/pncHeterogeneity/kaczkurkinInternalHeterogen/results/DepAnxTd_ctVolJLF
```  
```
         matlab -nodesktop
```   
```
        #Load results 
        load('HYDRA_results.mat')
```  
```
         #Show variable names
         who
```  
```
         #Type a variable name to see the values
         ARI
```  
```
         #Double check that IDs and CIDX have the same length (number of subjects)
         whos ID
         whos CIDX
```  
8. Save the ARI values and cluster assignments (CIDX) to .csv files using the script [`SaveHydraOutput.m`](https://github.com/PennBBL/KaczkurkinHeterogenInternalizing/blob/master/SaveHydraOutput.m)  
   1. Make sure you have used `sudo -u pncheterogeneity sudosh` first, otherwise you won't be able to write files to the results folder.  
   2. Make sure you have a copy of the function [`csvwrite_with_headers.m`](https://github.com/PennBBL/KaczkurkinHeterogenInternalizing/blob/master/csvwrite_with_headers.m) in your scripts folder.  
   3. Check that the paths and file names in `SaveHydraOutput.m` are specified correctly before running this script.  
   4. NOTE: If the `HydraSubtypes.csv` file saves with a `^M` at the end of the header line, you'll have to remove this.
```
            cd /cbica/projects/pncHeterogeneity/kaczkurkinInternalHeterogen/scripts/OldHydraScripts
```  
```
            matlab -nodesktop
```  
```
            SaveHydraOutput
```  
9. Copy the .csv files to chead.  
```
scp /cbica/projects/pncHeterogeneity/kaczkurkinInternalHeterogen/results/DepAnxTd_ctVolJLF/*.csv {USERNAME}@chead.uphs.upenn.edu:/data/jux/BBL/projects/pncHeterogeneity/subjectData/HydraOutput/
```  

## Merge HYDRA groups and run analyses 
1. On chead, merge the Hydra Subtypes with the subject level data using the scripts:  
[`MergeHydraGroups_t1.R`](https://github.com/PennBBL/KaczkurkinHeterogenInternalizing/blob/master/MergeHydraGroups_t1.R)  
[`MergeHydraGroups_rest.R`](https://github.com/PennBBL/KaczkurkinHeterogenInternalizing/blob/master/MergeHydraGroups_rest.R)  
[`MergeHydraGroups_dti.R`](https://github.com/PennBBL/KaczkurkinHeterogenInternalizing/blob/master/MergeHydraGroups_dti.R)  

2. For sensitivity analyses, use the scripts:  
[`MergeHydraGroups_t1_noMeds.R`](https://github.com/PennBBL/KaczkurkinHeterogenInternalizing/blob/master/MergeHydraGroups_t1_noMeds.R)  
[`MergeHydraGroups_rest_noMeds.R`](https://github.com/PennBBL/KaczkurkinHeterogenInternalizing/blob/master/MergeHydraGroups_rest_noMeds.R)  
[`MergeHydraGroups_dti_noMeds.R`](https://github.com/PennBBL/KaczkurkinHeterogenInternalizing/blob/master/MergeHydraGroups_dti_noMeds.R)  

3. The scripts will:
   1. Load and merge the subject level data and the Hydra clusters.  
   2. Recode the group variables so that controls=0 (not -1).  
   3. Make the hydra groups into factors.  
   4. Reorder the group variable of interest to make S2 the comparison group for S2-S1 comparisons.  
   5. Save the merged dataset.  

4. Use the scripts [`GroupAnalyses_ctVol.R`](https://github.com/PennBBL/KaczkurkinHeterogenInternalizing/blob/master/GroupAnalyses_ctVol.R), [`GroupAnalyses_rest.R`](https://github.com/PennBBL/KaczkurkinHeterogenInternalizing/blob/master/GroupAnalyses_rest.R), or [`GroupAnalyses_dti.R`](https://github.com/PennBBL/KaczkurkinHeterogenInternalizing/blob/master/GroupAnalyses_dti.R) to run the analyses for the three different modalities (separate scripts are needed because each modality has its own unique exclusion criteria, and therefore, different sample sizes). The scripts will:  
   1. Load the data.  
   2. Run GAM models to test for group differences in the relevant brain variables.  
   3. Run omnibus ANOVA tests, FDR correct the p-values, and save a table.  
   4. Conduct pairwise comparisons, FDR correct the p-values, and save a table.  
   5. Pull the significant t-values and save for visualization.  

5. In addition, the script `GroupAnalyses_ctVol.R` will also:
   1. Calculate descriptives for demographic variables.  
   2. Run ANOVAs to test for group differences on the demographic variables.  
   3. Test for group differences (and fdr correct the p-values when appropriate) for:  
      1. Psychopathology bifactors scores   
      2. Cognitive factor scores  
      3. WRAT academic achievement scores  

## Sensitivity analyses and interactions
1. Run group analyses after removing those taking psychiatric meds:  
[`SensitivityAnalyses_ctVol_noMeds.R`](https://github.com/PennBBL/KaczkurkinHeterogenInternalizing/blob/master/SensitivityAnalyses_ctVol_noMeds.R)  
[`SensitivityAnalyses_rest_noMeds.R`](https://github.com/PennBBL/KaczkurkinHeterogenInternalizing/blob/master/SensitivityAnalyses_rest_noMeds.R)  
[`SensitivityAnalyses_dti_noMeds.R`](https://github.com/PennBBL/KaczkurkinHeterogenInternalizing/blob/master/SensitivityAnalyses_dti_noMeds.R)  

2. Test for group by sex interactions:  
[`InteractionWithSex_ctVol.R`](https://github.com/PennBBL/KaczkurkinHeterogenInternalizing/blob/master/InteractionWithSex_ctVol.R)  
[`InteractionWithSex_rest.R`](https://github.com/PennBBL/KaczkurkinHeterogenInternalizing/blob/master/InteractionWithSex_rest.R)  
[`InteractionWithSex_dti.R`](https://github.com/PennBBL/KaczkurkinHeterogenInternalizing/blob/master/InteractionWithSex_dti.R)  

3. Test for group by age interactions:  
[`InteractionWithAge_ctVol.R`](https://github.com/PennBBL/KaczkurkinHeterogenInternalizing/blob/master/InteractionWithAge_ctVol.R)  
[`InteractionWithAge_rest.R`](https://github.com/PennBBL/KaczkurkinHeterogenInternalizing/blob/master/InteractionWithAge_rest.R)  
[`InteractionWithAge_dti.R`](https://github.com/PennBBL/KaczkurkinHeterogenInternalizing/blob/master/InteractionWithAge_dti.R)  

4. Add race as an additional covariate:  
[`GroupAnalyses_ctVol_race.R`](https://github.com/PennBBL/KaczkurkinHeterogenInternalizing/blob/master/GroupAnalyses_ctVol_race.R)  
[`GroupAnalyses_rest_race.R`](https://github.com/PennBBL/KaczkurkinHeterogenInternalizing/blob/master/GroupAnalyses_rest_race.R)  
[`GroupAnalyses_dti_race.R`](https://github.com/PennBBL/KaczkurkinHeterogenInternalizing/blob/master/GroupAnalyses_dti_race.R)  

## Supplemental analyses  
1. Group differences in each diagnostic category:  
[`GroupAnalyses_dx.R`](https://github.com/PennBBL/KaczkurkinHeterogenInternalizing/blob/master/GroupAnalyses_dx.R)  

2. Gestational age at birth  
Merge subsample with gestational age data:  
[`MergeGA.R`](https://github.com/PennBBL/KaczkurkinHeterogenInternalizing/blob/master/MergeGA.R)  
Group differences in gestational age:  
[`GroupAnalyses_ga.R`](https://github.com/PennBBL/KaczkurkinHeterogenInternalizing/blob/master/GroupAnalyses_ga.R)  

## Permutation and split half reliability  
1. We tested our solution against a null distribution created from pseudo patients (half the controls assigned to be patients) vs the rest of the controls. A true patient vs control sample with equal sample size to the pseudo patient sample was also created. The samples were permuted 75 times in HYDRA. The cluster stability (measure by ARI) was then compared between the real patient subtypes and the pseudo patient subtypes. To do this, use the scripts:  
[`hydra2018.m`](https://github.com/PennBBL/KaczkurkinHeterogenInternalizing/blob/master/hydra2018.m)  
[`run_hydra_experiment_csv_NC.m`](https://github.com/PennBBL/KaczkurkinHeterogenInternalizing/blob/master/run_hydra_experiment_csv_NC.m)  
[`run_hydra_experiment_csv_partialNCPatients.m`](https://github.com/PennBBL/KaczkurkinHeterogenInternalizing/blob/master/run_hydra_experiment_csv_partialNCPatients.m)  
[`test_hydra_permute75times.m`](https://github.com/PennBBL/KaczkurkinHeterogenInternalizing/blob/master/test_hydra_permute75times.m)  

2. For split-half analyses, use the scripts:  
[`run_hydra_experiment_csv_Split1.m`](https://github.com/PennBBL/KaczkurkinHeterogenInternalizing/blob/master/run_hydra_experiment_csv_Split1.m)  
[`run_hydra_experiment_csv_Split2.m`](https://github.com/PennBBL/KaczkurkinHeterogenInternalizing/blob/master/run_hydra_experiment_csv_Split2.m)  

## Figures and scatterplots
1. To plot the ARIs for each cluster solution, use the script: [`ARIs.R`](https://github.com/PennBBL/KaczkurkinHeterogenInternalizing/blob/master/ARIs.R)  

2. To plot the group differences in cognition and psychopathology, use the script: [`GroupDifferences_Cog_Psych.R`](https://github.com/PennBBL/KaczkurkinHeterogenInternalizing/blob/master/GroupDifferences_Cog_Psych.R)  

3. To make scatterplots of group differences for each brain measure, use the scripts:   
[`Scatterplots_ctVol.R`](https://github.com/PennBBL/KaczkurkinHeterogenInternalizing/blob/master/Scatterplots_ctVol.R)  
[`Scatterplots_rest.R`](https://github.com/PennBBL/KaczkurkinHeterogenInternalizing/blob/master/Scatterplots_rest.R)  
[`Scatterplots_dti.R`](https://github.com/PennBBL/KaczkurkinHeterogenInternalizing/blob/master/Scatterplots_dti.R)  

4. Correlations between modalities and cognition:  
[`Correlations.R`](https://github.com/PennBBL/KaczkurkinHeterogenInternalizing/blob/master/Correlations.R)  

5. To visualize the significant regions, see [Visualize JLF or JHU regions with FSL View](https://github.com/PennBBL/KaczkurkinHeterogenInternalizing/wiki/Visualize-JLF-or-JHU-regions-with-FSL-View)  