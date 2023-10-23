## Step 6.1. Compute mQTLs with the main model 
In this protocol to map cis-mQTLs, we use [TensorQTL](https://genomebiology.biomedcentral.com/articles/10.1186/s13059-019-1836-7), which is based on the statistics from [FastQTL](http://fastqtl.sourceforge.net/pages/cis_permutation.html) but operates in a much faster way and works from a python3 module. It basically performs linear regressions between genotypes and methylome (with or without covariates) in order to find all the nominal associations for each CpG. As the maximal distance spanned by CpG-SNP pairs to be considered for testing, we use the default of 0.5Mb up and down-stream. And, as previously said, we include the sex, the principal components and Planet's cell proportions as covariates in the analysis.

## Step 6.2. Compute mQTLs with RNT values

