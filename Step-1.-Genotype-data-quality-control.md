# Step 1. Genotype data quality control 

## Step 1.1. Pre-imputation quality control
Before starting with the quality control, we must have our genotype data into a PLINK binary format file (.bim, .fam, .ped), if you don’t have it, have a look at this [link](http://zzz.bwh.harvard.edu/plink/data.shtml) for more information. 


Now that we have the genotype in the correct binary format, we will start the protocol by changing the rsIDs of the SNPs to ‘chr:position’ format and executing [Will Rayner’s script](https://www.well.ox.ac.uk/~wrayner/tools/). This Perl script checks strand, alleles, position, Ref/Alt assignments, and frequency differences, and as output, it produces a set of PLINK commands to update or remove SNPs based on the previous check described. Therefore, to execute the Perl script you need three inputs: the binary file, the frequency file of it, and the reference panel, which in this case is the Haplotype Reference Consortium panel ([v1.1 HRC.r1-1.GRCh37.wgs.mac5.sites.tab](http://www.haplotype-reference-consortium.org/site)). 


At this point, we have the SNPs with less conflictive IDs and we removed and corrected the ones that didn’t fit with the reference panel. The next step is to add the sex of our samples into the .fam file, in the proposed commands the individual’s data is stored in an excel file. Finally, we will [merge](https://www.cog-genomics.org/plink/1.9/data#split_x) the sexual chromosomes of our genotype data, for the PLINK downstream filtering.

### Step 1.1.1. Filter SNPs
Next, we will need to filter the SNPs by missing call rate, Hardy-Weinberg Equilibrium (HWE), and Minor Allele Frequency (MAF), but to do so, we will need to calculate the missing call rate and the frequencies for each SNP. Calculating the missing call rate with PLINK generates two files, one with the rates of the samples ([.smiss](https://www.cog-genomics.org/plink/2.0/formats#smiss)) and the other with the rates of the SNPs ([.vmiss](https://www.cog-genomics.org/plink/2.0/formats#vmiss)) which is the one that we will use in this step. We consider removing the SNPs with a missing call rate > 5%, with HWE p-value smaller than 1x10-6, and a MAF < 1%. 

### Step 1.1.2. Filter samples
After filtering the SNPs, we will start filtering the samples by missing call rate, heterozygosity, sex, relatedness, and ethnicity. For this, we will need to calculate the heterozygosity, compute the sex of the samples, and the relatedness by Identity By Descendent (IBD). In this case, we don’t need to calculate the missing call rate because we already did it in the previous step ([.smiss](https://www.cog-genomics.org/plink/2.0/formats#smiss) file). 


Following the steps from the Wiki of the repository, first, we will calculate the heterozygosity of all the samples and by R select the ones with a value > ± 4 x standard deviation (SD). Then we will remove the samples with a missing call rate > 3% and compute the sex of the rest. If any of your samples disagree with the sex computed by the genotype, before removing them, we recommend you to talk with the technician who obtained the samples and see if there could be a mistake. In the case that you don’t reach any conclusion with the technician, you could reassign the sex of the sample in the .fam file with [--make-just-fam](https://www.cog-genomics.org/plink/2.0/data) flag or discard the sample using [--remove](https://www.cog-genomics.org/plink/1.9/filter) flag from PLINK. 


After this, we will calculate the relatedness between samples by the IBD approach. Once calculated, with the R code we will select those samples with a PI-HAT higher than 0.185, therefore we will be discarding from twins to second-degree relatives. In the case of having related samples, we recommend you to look at the genotype call rate ([.smiss](https://www.cog-genomics.org/plink/2.0/formats#smiss) file) to select the sample of each pair to be removed ([--remove](https://www.cog-genomics.org/plink/1.9/filter)), keeping the one with the higher genotype rate. 


As an extra step, we propose you to perform a Principal Component Analysis (PCA) to see how your samples are distributed.

### Step 1.1.3. Prepare data for imputation 
Once we have our samples and SNPs filtered, we will start preparing the data with the required format for the imputation. Therefore, the next step is to convert your binary PLINK format files of the whole genome, into 23 VCF files, each one per chromosome. Then, you need to sort them, change the VCF version (if it is the case), and compress them to upload them into the Michigan Imputation Server. 

## Step 1.2. Impute genotype
To impute our genotype, we will use the [Michigan Imputation Server](https://imputationserver.sph.umich.edu/index.html#!) (Genotype Imputation Minimac4), for this you will need to register on the website, and the parameters that we use are: 
-	Reference Panel: HRC r1. 2016 (GRCh37/hg19)
-	Array Build: GRCh37/hg19
-	rsq Filter: off
-	Phasing: Eagle v2.4 (phased output)
-	Population: EUR
-	Mode: Quality Control & Imputation
We will also check AES 256 encryption. 

## Step 1.3. Prepare VCF files for FastQTL mapping
Once your chromosomes have been imputed, you will receive an email from the Server with the password to unzip them. Now that your genotype density has been improved, we will perform a [post-imputation QC by Will Rayner](https://www.well.ox.ac.uk/~wrayner/tools/Post-Imputation.html), which produces a single html page visual summary of one or more imputed data sets from the most common imputation programs. 


From all the SNPs that had been imputed, we only want the ones that have been imputed with high accuracy. For this reason, we will filter the variants by Rsq or R2 parameter, which estimates the correlation between the imputed and the true genotypes. 
Finally, we will concatenate all the chromosomes in one VCF file. 

## Step 1.4. Prepare covariates file for FastQTL mapping
As is indicated in the [FastQTL manual](http://fastqtl.sourceforge.net/pages/format_cov.html), we can include covariates in the analysis. For example, we considered including the sex of the samples, but you can add as many as you wish.

