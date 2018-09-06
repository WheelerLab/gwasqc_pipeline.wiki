The purpose of relatedness filtering is to remove duplicate records and individuals who may be highly related. Relatedness filtering consists of six basic parts:

1. Creates a pruned list of SNP IDs
2. Determine the relatedness of samples
3. Generate a list of samples to remove by relatedness
4. LD prune samples
5. optionally remove duplicate or related samples
6. Regenerate heterozygosity estimates from filtered samples for validation

The ability to remove samples based on relatedness has been created as optional because some sample groups may be too small to remove a large number of individuals based on cryptic relatedness, in which case samples will simply be LD pruned and heterozygous outliers will be noted.
## Options

```
      -b or --bfile 
          Path to the directory containing bim/bed/fam files as well as their shared prefix for ex /path/to/directory/prefix covers will use prefix.bim, prefix.bed, and prefix.fam
      --bim 
          Full path to the bim file you wish to use, used when bim/bed/fam do not share their prefix. For ex /path/to/file.bim
      --bed 
          Full path to the bed file you wish to use, used when bim/bed/fam do not share their prefix. For ex /path/to/file.bed
      --fam 
          Full path to the bim file you wish to use, used when bim/bed/fam do not share their prefix. For ex /path/to/file.fam
      -o or --output 
          directory where you'd like to send all your QC results. By Default ~/QC
      -r or --relatedness
          Relatedness threshold you'd like to filter by, a number zero to one. Will remove individuals who show identity by descent of greater than threshold.
```

## Default Settings

By default this script uses a set of bfiles generated in 01MissingnessFiltering named QCStep2. By default it filters out individuals demonstrating a coefficient of inbreeding, otherwise referred to as relatedness, greater than 0.25.

**Complete Defaults**
```
BfileDefault=~/QC/QCStep2/QCStep2 
OutputDirDefault=~/QC
RelatednessDefault=0.25
```