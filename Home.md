# 1. Workflow of metagenomic analysis
![metagenomic_pipeline_fig_20240805](https://github.com/user-attachments/assets/8b1a1643-cadf-4a1d-9eb5-a9b7ca9bb47e)

**Part1** Raw sequencing data process (python script)
**Part2** Downstream Analysis (R script)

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
## 2.1 Step1 

## 2.2 Step2

1. Install the required software and packages mentioned above   
> Specifically, for the database of Kraken2. You can install the default database of Kraken2 (NCBI) or the GTDB database (*We suggest using GTBD*), which will affect the downstream analysis. No matter which one you download, you need to specify the corresponding one in the following steps according to our instructions.  
2. Download all files of LongStrain and deposit them under a specified directory `Dir_Path`  

***


# 3. Downstream Analysis (R script)
## 3.1 Transforms count data of OTUs into phyloseq object using R package **phyloseq**


``` 
