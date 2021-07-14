# Step 2. Methylome data quality control

## Step 2.1. Beta values quality control 
The first step to be done with the methylation data is the Quality Control and preprocess, to do so, we will use the PACEanalysis R package by A.Binder. Before anything else, we will execute the `loadingSamples` function to load the IDAT files into an RGset with raw microarray intensity values. Next, with the function `ExploratoryDataAnalysis`, we will identify possible samples swaps and technical outliers. This function will return a list that includes a character vector with the samples to be removed, a matrix used to mask methylation values with a poor detection p-value, a matrix of detection p-values, a character vector of CpGIDs to exclude, and the average log-odds from the SNP posterior probabilities from the outlier component. As well as, a csv file of suggested probes to remove based on the percent of samples that failed for that probe and another csv file of suggested samples to potentially remove based on evidence of sex mix-ups, a high proportion of failed probes for that sample, an indication of sample contamination, low global methylated or unmethylated intensities, or unintentional replicates based on clustering of SNP probes (see function details).
Based on the last csv, we will discard samples with mislabelled sex, duplicates, low call rates and contamination, as well as problematic probes and the ones with a low call rate. Following, we will execute `preprocessingofData()`, which performs a sample pre-processing, and `outlierprocess()` to reduce the influence of the outliers with winzorize values based on the 0.005 percentile considering the percentiles estimated on the empirical beta-distribution. For more information regarding the outputs, inputs, and arguments of the functions, have a look at the reference manual of the PACEanalysis package. 

## Step 2.2. Prepare BED file for TensorQTL mapping
Once the betas have been pre-processed, you will obtain a data.frame object which comes from the PACEanalysis `outlierprocess()` function. Before starting filtering CpGs, you must fulfill these requirements: 
* Make sure the same sample names are the same in methylation and genotype files. Important: in the genotype file, the sample name is the IID, not FID_IID!
* Make sure the same samples are present in the methylation and genotype files.

Once you know for sure that you have the same samples in both datasets and that they have the same name, you can start annotating the CpGs by chromosome, start and end, and filtering out those located on sexual chromosomes. \
In the last step, once we have obtained the text file in a BED format, you will calculate the variances of each CpG and the difference between the 90% and the 10% percentiles of their betas. \
\
Finally, using the bash commands provided in the Readme, you will sort it and zip it into a [BED UCSC file](http://fastqtl.sourceforge.net/pages/format_bed.html). An [example](https://github.com/ariadnacilleros/Cis-mQTL-mapping-protocol-for-methylome/blob/main/example_bed_file_format.txt) is provided in this section of the Readme. 


