# 1. Workflow of metagenomic analysis
<img src="https://github.com/user-attachments/assets/8b1a1643-cadf-4a1d-9eb5-a9b7ca9bb47e" width="800" height="500"> 

**Part1**: Raw sequencing data process (python script)  
**Part2**: Downstream Analysis (R script)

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
The scripts are stored under the folder **raw_sequencing_data_processing**

## 2.1 Step1: Trim reads 
### Trim low-quality bases and adaptors (if needed) in raw sequencing reads using **Trim Galore** 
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
Here we used a simulated toy example stored in **toy_example_dataset_20240715.RData** under the folder of **downstream_analysis**
## 3.1 Get phyloseq object
Transforms count data of OTUs (output of Kraken2) into phyloseq object using R package **phyloseq**
Tutorial of phyloseq:  
https://joey711.github.io/phyloseq/

## 3.1.1 Abundance composition
<img src="https://github.com/user-attachments/assets/a53a77fa-ba88-4f10-9aaf-13ba8cfa5655" width="600" height="500"> 

## 3.1.2 Alpha diversity
<img src="https://github.com/user-attachments/assets/f73505b7-e14d-47d4-8e8f-944fd0bd2900" width="600" height="400"> 

## 3.1.3 Beta diversity and PCoA plot
<img src="https://github.com/user-attachments/assets/388c8877-aa33-47ea-aa94-5b2520a6432c" width="700" height="400"> 

## 3.1.4 Differential OTUs
We tested the OTUs with different abundances between groups using **ANCOMBC2**.  
<img src="https://github.com/user-attachments/assets/9c69fa2d-d1f9-4c6b-ba3e-1bc193494776" width="500" height="450">  

Tutorial of ANCOMBC2:  
https://www.bioconductor.org/packages/release/bioc/vignettes/ANCOMBC/inst/doc/ANCOMBC2.html

## 3.2 Functional analysis
We tested the genes or pathways with different expressions between groups using **DESeq2**.  
<img src="https://github.com/user-attachments/assets/a14fd76a-0e25-4584-a2f8-d04a40ac1f62" width="600" height="600"> 

Tutorial of DESeq2:  
https://www.bioconductor.org/packages/release/bioc/vignettes/DESeq2/inst/doc/DESeq2.html

``` 
