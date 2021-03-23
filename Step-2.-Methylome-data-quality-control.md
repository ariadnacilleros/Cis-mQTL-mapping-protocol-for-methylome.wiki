# Step 2. Methylome data quality control

## Step 2.1. Beta values quality control 
The first step to be done with the methylation data is the Quality Control and preprocess, to do so, we will use the PACEanalysis R package by A.Binder. Before anything else, we will execute the `loadingSamples` function to load the IDAT files into an RGset with raw microarray intensity values. Next, with the function `ExploratoryDataAnalysis`, we will identify possible sample swaps and technical outliers. This function will return a list that includes a character vector with the samples to be removed, a matrix used to mask methylation values with a poor detection p-value, a character vector of CpGIDs to exclude, and the average log-odds from the SNP posterior probabilities from the outlier component. And finally, with `preprocessingofData` we will perform a sample pre-processing so that the data is ready for analysis. For more information regarding the outputs, inputs, and arguments of the functions, have a look at the reference manual of the PACEanalysis package. 

## Step 2.2. Prepare BED file for TensorQTL mapping
Once the betas have been pre-processed, you will obtain an ExpressionSet (ESet) object, which is a class holding M and/or Beta values together with associated genomic coordinates. Before starting filtering CpGs, you must fulfill these requirements: 
* Make sure the same sample names are the same in methylation and genotype files. Important: in the genotype file, the sample name is the IID, not FID_IID!
* Remove duplicates (in case it were necessary).
* Make sure the same samples are present in the methylation and genotype files.

Once you know for sure that you have the same samples in both datasets and that they have the same name, you can start filtering out the cross-hybridizing and SNPs containing (EUR MAF < 5%) CpGs according to [McCartney et al.2016](https://www.sciencedirect.com/science/article/pii/S221359601630071X), as well those located on sexual chromosomes. Once this has been done, we will need to annotate the CpGs using the information stored in the annotation data frame from the ESet.\
In the last step, once we have obtained the text file in a BED format, you will write the Planet values in a text file and calculate the variances of each CpG and the difference between the 90% and the 10% percentiles of their betas. \
\
Finally, using the bash commands provided in the Readme, you will sort it, zip it and index it into a [BED UCSC file](http://fastqtl.sourceforge.net/pages/format_bed.html). An [example](https://github.com/ariadnacilleros/Cis-mQTL-mapping-protocol-for-methylome/blob/main/example_bed_file_format.txt) is provided in this section of the Readme. 


