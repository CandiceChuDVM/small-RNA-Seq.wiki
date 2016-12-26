# Preface  

Howdy all!  

I am going to share how I analyze small RNA-Seq data using miRDeep2 in supercomputer's Linux system at Texas A&M University.  

To know more about miRDeep2, please go to its [Official Website](https://www.mdc-berlin.de/8551903/en/research/research_teams/systems_biology_of_gene_regulatory_elements/projects/miRDeep).  

The [Documentation](https://www.mdc-berlin.de/36105849/en/research/research_teams/systems_biology_of_gene_regulatory_elements/projects/miRDeep/documentation) and [Sample Tutorial](http://petang.cgu.edu.tw/Bioinfomatics/Lecture/0_HTS/04/20120316.pdf) are available, however, there are still some trivial problems when using the tool. Therefore, I thought it would be beneficial if I can share the exact steps of how I analyzing my data.     

## Purpose  

To discover novel and known miRNAs in my samples.  

## Prerequisite knowledge  

Familiarity with Linux or UNIX computing environment.  

# Install miRDeep2 on the supercomputer  

An easy way to install the tool is to download [miRDeep2.0.0.8](https://www.mdc-berlin.de/45995549/en/research/research_teams/systems_biology_of_gene_regulatory_elements/projects/miRDeep/mirdeep2_0_0_8.zip) to `~/.local/bin` folder in the supercomputer by using the following command:  
    
    cd ~/.local/bin
    wget https://www.mdc-berlin.de/45995549/en/research/research_teams/systems_biology_of_gene_regulatory_elements/projects/miRDeep/mirdeep2_0_0_8.zip  
    unzip mirdeep2_0_0_8.zip  
    cd mirdeep2_0_0_8

To install the file, run command `perl install.pl`.  Once install successfully, you will get a file named `install_successful` in the same folder.  

Two main scripts in the `mirdeep2_0_0_8` folder that we are going to use are `mapper.pl` and `miRDeep2.pl`.   

# Use `mapper.pl`  

The function of `mapper.pl` is to map (1) your small RNA-Seq data (in `fasta` or `fastq` file format) to (2) pre-made bowtie index to produce (3) read.fa and (4) read_vs_genome.arf as the input for `miRDeep2.pl`.  

## Required files for using `mapper.pl`  

1. Your small RNA-Seq data (in `fasta` or `fastq` file format)  
2. Pre-made bowtie index: available at `/scratch/datasets/genome_indexes/ucsc/` for TAMU supercomputer users.  

## Understand the commands for 

## Example command  

    ~/.local/bin/mirdeep2_0_0_8/src/mapper.pl \
    2-1S_Bioo_S7_L002_R1_001_all.fastq \
    -e -h -j -m -p \
    /scratch/datasets/genome_indexes/ucsc/canFam3/bowtie_index/canFam3.fa \
    -s read_test.fa \
    -t genome_test.arf
