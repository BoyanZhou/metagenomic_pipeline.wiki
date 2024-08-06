# 1. Workflow of metagenomic analysis
![metagenomic_pipeline_fig_20240805](https://github.com/user-attachments/assets/8b1a1643-cadf-4a1d-9eb5-a9b7ca9bb47e)

## **Part1** Raw sequencing data process (python script)  
## **Part2** Downstream Analysis (R script)

## 1.1 Requirements
1.  Kraken2 (tested with 2.0.8)  
https://ccb.jhu.edu/software/kraken2/
2.  Bowtie2 (tested with 0.16.0.1)  
http://bowtie-bio.sourceforge.net/bowtie2/index.shtml
3.  samtools (tested with 1.9)  
http://www.htslib.org/doc/
4.  This code was written and tested on python 3.6.5, and requires the following packages:
    - numpy (tested with 1.19.5)
    - pysam (tested with 0.16.0.1)
    - pandas (tested with 1.1.5)

**Note:** 

---

# 2. Raw sequencing data process (python script)
## 2.1 Step1: Trim reads 
### Trim low-quality bases and adaptors (if need) in raw sequencing reads using **Trim Galore** 
Tutorial of Trim Galore:  
https://github.com/FelixKrueger/TrimGalore


## 2.2 Step2 (optional): Quality evaluation
### Generate the sequence quality report using **fastqc**

## 2.3 Step3: Filter reads
### Remove potential reads from hosts using **kneaddata**
Tutorial of kneaddata:  
https://huttenhower.sph.harvard.edu/kneaddata/

## 2.4 Step4: Taxonomic profiling
### Get the read counts of OTUs in the microbial community using **Kraken2**
Tutorial of Kraken2:  
https://ccb.jhu.edu/software/kraken2/

## 2.5 Step5: Functional profiling
### Get the read counts of genes & pathways in the microbial community using **HUMAnN3**
Tutorial of HUMAnN3:  
https://huttenhower.sph.harvard.edu/humann/




***



# 3. Downstream Analysis (R script)
## 3.1 Get phyloseq object
Transforms count data of OTUs  into phyloseq object using R package **phyloseq**

https://joey711.github.io/phyloseq/
https://www.bioconductor.org/packages/release/bioc/vignettes/ANCOMBC/inst/doc/ANCOMBC2.html
https://www.bioconductor.org/packages/release/bioc/vignettes/DESeq2/inst/doc/DESeq2.html

``` 
