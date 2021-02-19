# Step 2. Methylome data quality control

## Step 2.1. Beta values quality control 
Alexandra Binder’s R package to be defined, but the main steps are to identify sample swaps and outliers, perform background and batch effect correction and normalize the beta values.

## Step 2.2. Prepare BED file for TensorQTL mapping
Once the betas have been pre-processed, you will obtain an ExpressionSet (ESet) object, which is a class holding M and/or Beta values together with associated genomic coordinates. Before starting filtering CpGs, you must fulfill these requirements: 
* Make sure the same sample names are the same in methylation and genotype files. Important: in the genotype file, the sample name is the IID, not FID_IID!
* Remove duplicates (in case it were necessary).
* Make sure the same samples are present in the methylation and genotype files.

Once you know for sure that you have the same samples in both datasets and that they have the same name, you can start filtering out the cross-hybridizing and SNPs containing (EUR MAF < 5%) CpGs according to [McCartney et al.2016](https://www.sciencedirect.com/science/article/pii/S221359601630071X), as well those located on sexual chromosomes. Once this has been done, we will need to annotate the CpGs using the information stored in the annotation data frame from the ESet.\
In the last step, once we have obtained the text file in a BED format, you will calculate the variances of each CpG and the difference between the 90% and the 10% percentiles of their betas. \
\
Finally, using the bash commands provided in the Readme, you will sort it, zip it and index it into a [BED UCSC file](http://fastqtl.sourceforge.net/pages/format_bed.html). An [example](https://github.com/ariadnacilleros/Cis-mQTL-mapping-protocol-for-methylome/blob/main/example_bed_file_format.txt) is provided in this section of the Readme. 


