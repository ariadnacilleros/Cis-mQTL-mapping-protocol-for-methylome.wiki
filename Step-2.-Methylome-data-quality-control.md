# Step 2. Methylome data quality control

## Step 2.1. Betas quality control 
Alexandra Binder’s R package to be defined, but the main steps are to identify sample swaps and outliers, perform background and batch effect correction and normalize the beta values.

## Step 2.2. Prepare BED file for FastQTL mapping
Once the betas have been pre-processed, you will obtain an ExpressionSet (ESet) object, which is a class holding M and/or Beta values together with associated genomic coordinates. Before starting filtering CpGs, you must fulfill these requirements: 
* Have the same sample names between methylation and genotype. Important: on the genotype, we understand as sample names the IID, not the FID_IID!
* Remove duplicates (in case of necessity).
* Have the same samples between methylation and genotype.

Once you know for sure that you have the same samples between both datasets and that, they have the same name, you can start filtering the cross-hybridizing and SNPs containing (EUR MAF < 5%) CpGs using [McCartney et al.2016](https://www.sciencedirect.com/science/article/pii/S221359601630071X), as well the ones located in sexual chromosomes. Once done this, we will need to annotate the CpGs by using the information stored inside the annotation data frame from the ESet.\
\
In the last step, once obtained the text file in a BED format, you will calculate the variances of each CpG and the difference between the 90% and the 10% percentiles of their betas. 
\
Finally, with bash commands give on the Readme, you will sort it, zip it and index it into a [BED UCSC file](http://fastqtl.sourceforge.net/pages/format_bed.html). An [example](https://github.com/ariadnacilleros/Cis-mQTL-mapping-protocol-for-methylome/blob/main/example_bed_file_format.txt) is provided in this section of the Readme. 


