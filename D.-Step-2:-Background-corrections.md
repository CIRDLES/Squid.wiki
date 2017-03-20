## Step 2: Background- and SBM zero-corrections, and 'total CPS' columns  
The second step in the data-reduction is to correct ion-counts for measured background, and to perform the corresponding correction to SBM-counts using the measured SBM-zero value. These results are initially used to generate analysis-specific ‘total CPS’ columns for each of the measured species. These calculations are outlined in detail [**here**](https://github.com/CIRDLES/ET_Redux/wiki/SHRIMP:-Step-2).   
  
---   
## Calamari CSV (SQUID_02…)  
In Calamari, these calculations culminate in the Calamari CSV file ‘SQUID_02…”, which is an array matching the contents of the ‘total [mass] cts/sec’ columns within the StandardData and SampleData worksheets of a SQUID-workbook. The output has one row per analysis, and one column per species. Its structure is described in detail [**here**](https://github.com/CIRDLES/ET_Redux/wiki/Calamari-Reports-Documentation#squid_02_nuclidecps_perspot).  
   
Value-by-value comparisons of the Step 2 outputs from SQUID 2.50 and Calamari for a specified demonstration XML file are documented at Synthesis of Steps 1–4… below.
  
---   
Next: [**A. Software Development: Calamari**](https://github.com/CIRDLES/Squid/wiki/A.-Software-Development:-Calamari#what-is-calamari)  
[**B. Preliminary: Total ion counts and total SBM counts**](https://github.com/CIRDLES/Squid/wiki/B.-Preliminary:-'Total-counts'#total-ion-counts-and-total-sbm-counts)  
[**C. Step 1: Transform XML into condensed and reformatted 'total counts at peak' worksheet**](https://github.com/CIRDLES/Squid/wiki/C.-Step-1:-Transform-XML#step-1-transform-xml-into-condensed-and-reformatted-total-counts-at-peak-worksheet)  
[**D. Step 2: Background- and SBM zero-corrections, and 'total CPS' columns**](https://github.com/CIRDLES/Squid/wiki/D.-Step-2:-Background-corrections#step-2-background--and-sbm-zero-corrections-and-total-cps-columns)  
[**E. Step 3: Calculation of interpolated ratios of measured species**](https://github.com/CIRDLES/Squid/wiki/E.-Step-3:-Interpolated-ratios#calculation-of-interpolated-ratios-of-measured-species)  
[**F. Step 4: Calculation of 'mean' ratio for each measured species for each analysis**](https://github.com/CIRDLES/Squid/wiki/F.-Step-4:-Mean-ratio-of-spot#calculation-of-mean-ratio-for-each-measured-species-for-each-analysis)  
[**G. Synthesis of Steps 1–4: Cell-by-cell comparisons of SQUID 2.50 and Calamari output**](https://github.com/CIRDLES/Squid/wiki/G.-Synthesis-of-Steps-1%E2%80%934#synthesis-of-steps-14-cell-by-cell-comparisons-of-squid-250-and-calamari-output) 