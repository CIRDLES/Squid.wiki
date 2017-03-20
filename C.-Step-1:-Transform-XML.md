## Step 1: Transform XML into condensed and reformatted 'total counts at peak' worksheet  
The first stage of data reduction visible to SQUID users is the transformation of the XML file into ‘condensed and reformatted’ analysis-specific arrays of "total counts at peak" values. For each analysis in a SQUID-book, this array has Nscans rows, and comprises 5 columns per species:  
   
1. time_stamp_sec at peak (harvested directly from XML)  
1. total ion counts at peak (calculated below)  
1. +/-1sigma value for total ion counts at peak (calculated below)  
1. total SBM counts at peak (calculated below)  
1. trim_mass at peak (harvested directly from XML)  
   
In a SQUID-book, these arrays are presented in a worksheet with a name very similar to that of the source XML file, and at the right-hand end of each array are analysis-specific parameters harvested from the XML file, some of which (e.g. deadtime, sbm_zero) are used in early-stage calculations.  
   
In brief, moving from the parsed XML file to this worksheet involves determining (on a peak by peak basis) for each set of 10 constituent integrations:  
  
1. a robust mean value for SBM counts, and  
1. a mean (either robust or arithmetic, depending principally on count-rate) and +/- 1sigma value for species-specific counts, incorporating a correction for deadtime in the ion counter (i.e. electron multiplier).  
   
These calculations (which commence with the Preliminary calculations described above) are documented in detail [**here**](https://github.com/CIRDLES/ET_Redux/wiki/SHRIMP:-Step-1).  
   
---   
## Calamari CSV (SQUID_01…)  
In Calamari, these calculations culminate in the Calamari CSV file ‘SQUID_01…”, which is an array matching as closely as possible the ‘condensed PD/XML’ worksheet of a SQUID-workbook (which usually takes the name of the machine-data file created by the SHRIMP control software). The CSV has one row per scan, and 5 columns per species (one for each key attribute of ‘total counts at peak’, as described in detail [**here**](https://github.com/CIRDLES/ET_Redux/wiki/Calamari-Reports-Documentation#squid_01_totalcounts_ionsandsbm_perscan)).  
  
Value-by-value comparisons of the Step 1 outputs from SQUID 2.50 and Calamari for a specified demonstration XML file are documented at Synthesis of Steps 1–4… below.
  
---   
Next: [**A. Software Development: Calamari**](https://github.com/CIRDLES/Squid/wiki/A.-Software-Development:-Calamari#what-is-calamari)  
[**B. Preliminary: Total ion counts and total SBM counts**](https://github.com/CIRDLES/Squid/wiki/B.-Preliminary:-'Total-counts'#total-ion-counts-and-total-sbm-counts)  
[**C. Step 1: Transform XML into condensed and reformatted 'total counts at peak' worksheet**](https://github.com/CIRDLES/Squid/wiki/C.-Step-1:-Transform-XML#step-1-transform-xml-into-condensed-and-reformatted-total-counts-at-peak-worksheet)  
[**D. Step 2: Background- and SBM zero-corrections, and 'total CPS' columns**](https://github.com/CIRDLES/Squid/wiki/D.-Step-2:-Background-corrections#step-2-background--and-sbm-zero-corrections-and-total-cps-columns)  
[**E. Step 3: Calculation of interpolated ratios of measured species**](https://github.com/CIRDLES/Squid/wiki/E.-Step-3:-Interpolated-ratios#calculation-of-interpolated-ratios-of-measured-species)  
[**F. Step 4: Calculation of 'mean' ratio for each measured species for each analysis**](https://github.com/CIRDLES/Squid/wiki/F.-Step-4:-Mean-ratio-of-spot#calculation-of-mean-ratio-for-each-measured-species-for-each-analysis)  
[**G. Synthesis of Steps 1–4: Cell-by-cell comparisons of SQUID 2.50 and Calamari output**](https://github.com/CIRDLES/Squid/wiki/G.-Synthesis-of-Steps-1%E2%80%934#synthesis-of-steps-14-cell-by-cell-comparisons-of-squid-250-and-calamari-output) 