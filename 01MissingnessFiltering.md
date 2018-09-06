# Missingness Filtering

Missingness filtering is the first step of the pipeline. The goal of this step is to remove snps that are poorly genotyped. It consists of 5 additional substeps with an optional 0th step. Missingness Filtering follows the following route:

0. Optional prefiltering step
1. Determination of initial missingness benchmark
2. Create new bfiles based on missingness threshold
3. Determine new missingness status after filtering
4. Plot generation and validation of call rate distribution
5. Calculate and plot Hardy-Weinberg Equilibrium statistics
6. Filter bfiles by hwe pvalues and recalculate statistics.

Users can supply the genotyping threshold with the -gt option using and a number between zero and one. For example if one supplies `-gt 0.1` this would filter out snps that have a call rate of less than 90%. Since this step is fairly fast, it can easily be rerun multiple times supplying different genotyping thresholds in order to get a satisfactory result. The results of this step can be evaluated based on the missingness plots generated in the QCstats folder.

## Options
Most if not all options used in this pipeline are shared by plink and their function can be expected to stay the same between them.
```
      -a or --autosome 
          Flag for initial filtering by autosome. By default will not run.
      -b or --bfile 
          Path to the directory containing bim/bed/fam files as well as their shared prefix for ex /path/to/directory/prefix covers will use prefix.bim, prefix.bed, and prefix.fam
      --bim 
          Full path to the bim file you wish to use, used when bim/bed/fam do not share their prefix. For ex /path/to/file.bim
      --bed 
          Full path to the bed file you wish to use, used when bim/bed/fam do not share their prefix. For ex /path/to/file.bed
      --fam 
          Full path to the bim file you wish to use, used when bim/bed/fam do not share their prefix. For ex /path/to/file.fam
      -g or --geno
          Genotyping call rate threshold used for filtering. By default uses a threshold of 0.01 in other words filters out snps that have a call rate <99%
      -h or --hwe
          Minimum threshold for filtering by hardy weinburg statistics by p-value. Note that this performs the plink equivalent of --hardy --hwe [p-val] midp. This filter can remain relatively low as serious genotyping errors often yield extreme p-values like 1e-50. The default is currently set to be .0001
      -k or --keep 
          Flag used for prefiltering. List of individuals you would like to keep. mutually exclusive with remove flag.
      -o or --output 
          directory where you'd like to send all your QC results. Bey Default ~/QC
      -r or --remove
          Flag used for prefiltering. List of individuals you would like to remove. Mutually exclusive to keep flag.
```

## Default Settings

By default this pipeline will not perform Autosome filtering, nor will it perform the keep/remove individuals unless these flags are supplied. Of particular use to the user is the Bfile default. If the user wishes to perform multiple analyses on a particular set of bfiles this default can be changed to meet their needs. By default hwe minimum is set to .0001.

**Complete Defaults**
```
AutosomeDefault=False
BfileDefault=/home/wheelerlab2/Data/MESA_dbGaP_55081/phg000071.v2.NHLBI_SHARE_MESA.genotype-calls-matrixfmt.c1/SHARE_MESA_c1
GenotypingThresholdDefault=0.01
HWEpvalDefault=0.0001
OutputDirDefault=~/QC
PrefilterDefault=none
```