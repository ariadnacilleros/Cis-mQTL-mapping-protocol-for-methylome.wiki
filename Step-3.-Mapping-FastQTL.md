# Step 3. Mapping [FastQTL](http://fastqtl.sourceforge.net/)
In this protocol to [map cis-eQTLs](http://fastqtl.sourceforge.net/pages/cis_permutation.html), we use FastQTL, which performs linear regressions between genotypes and methylome (with or without covariates) in order to find the best nominal association for each CpG. Following the advice from the FastQTL authors and the criteria chose by the GTEx Consortium, we divide the whole genome into 1,000 chunks, and used between 1,000 and 10,000 permutations in total. As the maximal distance spanned by CpG-SNP pairs to be considered for testing, we use the default of 1Mb. And, as it is said, we include the computed sex as covariates in the analysis.  


## Extra step
In case you still obtaining an error related to the variability of the CpGs or the SNPs, you can [exclude](http://fastqtl.sourceforge.net/pages/options.html) individually CpGs or/and SNPs, and execute again the same chunk without the need of starting again the analysis. 

