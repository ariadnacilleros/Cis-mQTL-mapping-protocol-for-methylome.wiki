# Step 2. Methylome data quality control

## Step 2.1. Betas quality control 
Alexandra Binder’s R package to be defined, but the main steps are to identify sample swaps and outliers, perform background and batch effect correction and normalize the beta values.

## Step 2.2. Prepare BED file for FastQTL mapping
Once the betas have been pre-processed, you will obtain a GenomicRatioSet object, which is a class holding M and/or Beta values together with associated genomic coordinates. First of all what we did was to standardize the name of the samples, following the same pattern as in genotype data, remove the duplicates and create a text file with the name of the samples to filter the genotype, and have the same samples in both datasets. \
\
The next step is to filter CpGs because FastQTL uses a beta approximation to adjust the nominal correlations between CpGs methylation levels and the SNPs, but when we have genetic variants with low MAF, this beta approximation fails and the mapping stops. Therefore, we will need to discard SNPs with low MAF, but to establish a frequency threshold, we will calculate the power. As many CpGs we have, higher will be the MAF threshold and higher will be the number of SNPs to be discarded. For this reason, we first filter out the CpGs with less variability (25%), the ones located in sexual chromosomes, and the CpGs probes described as polymorphic in the European population (MAF > 5%) and with a high cross-hybridizing potential (McCartney et al.2016). 

With the R script, you will obtain a text file with the chromosome, the start and the end position, and the beta of each CpG (rows) for each sample (columns). And finally, with bash commands you only need to sort it, zipped and indexed into a [BED UCSC file](http://fastqtl.sourceforge.net/pages/format_bed.html). 

## Step 2.3. Filter samples of genotype data
For FastQTL mapping, we must have the same samples in the genotype and the methylome data, therefore, we require you to check it. What we did was to obtain the list of samples from each dataset into a text file and filter the other dataset with it. This step is included between steps 2.3. and 2.2 from the ReadMe document. As advice, we recommend you to have the same order for the samples between both datasets (genotype and methylome).

## Step 2.4. Calculate statistical power to filter genotype data
With the final total of CpGs obtained in Step 2.2., we will plot the statistical power vs MAF, and select the minor allele frequency that allows us to reach 80% of the power to detect mQTLs. And once the SNPs have been filtered by the MAF select, with bash commands you will only need to zip and index the [VCF file](http://fastqtl.sourceforge.net/pages/format_vcf.html), as it is the input format required by FastQTL. 
