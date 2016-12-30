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

In `config.txt`, the condition has to be three alphabets long.   

## Example command  

    ~/.local/bin/mirdeep2_0_0_8/src/mapper.pl \
    2-1S_Bioo_S7_L002_R1_001_all.fastq \
    -e -h -j -m -p \
    /scratch/datasets/genome_indexes/ucsc/canFam3/bowtie_index/canFam3.fa \
    -s read_test.fa \
    -t genome_test.arf

## Output  
`bowtie.log`:  

    # reads processed: 98875
    # reads with at least one reported alignment: 51936 (52.53%)
    # reads that failed to align: 37363 (37.79%)
    # reads with alignments suppressed due to -m: 9576 (9.68%)
    Reported 84900 alignments to 1 output stream(s)

`genome.arf`:(showing first few lines)   

    WT3_0_x5448657	22	1	22	taccctgtagaaccgaatttgt	chr36	22	19958930	19958951	taccctgtagaaccgaatttgt	+	0	mmmmmmmmmmmmmmmmmmmmmm
    WT3_5448657_x670591	23	1	23	taccctgtagaaccgaatttgtg	chr36	23	19958930	19958952taccctgtagaaccgaatttgtg	+	0	mmmmmmmmmmmmmmmmmmmmmmm
    WT3_6119248_x498511	22	1	22	taccctgtagatccgaatttgt	chr9	22	24842212	24842233taccctgtagatccgaatttgt	-	0	mmmmmmmmmmmmmmmmmmmmmm

`mapper_logs/mapper.log_2655_1482962634`:  

    current dir:	/scratch/user/candicechu/genzyme/fastq
    mapper command:	/home/candicechu/.local/bin/mirdeep2_0_0_8/src/mapper.pl config.txt -d -e -h -j -m -p /scratch/da
    tasets/genome_indexes/ucsc/canFam3/bowtie_index/canFam3.fa -s read.fa -t genome.arf -v -n

    handling file '1.fq' with prefix 'WT3'

    timestamp:	28_12_2016_t_16_03_56

    parsing fastq to fasta format
    fastq2fasta.pl 1.fq > dir_mapper_WT3_1.fq_1835745450_28_12_2016_t_16_03_56/reads.fa
    discarding sequences with non-canonical letters
    fastaparse.pl dir_mapper_WT3_1.fq_1835745450_28_12_2016_t_16_03_56/reads.fa -b > dir_mapper_WT3_1.fq_1835745450_2
    8_12_2016_t_16_03_56/reads_letters.fa 2>dir_mapper_WT3_1.fq_1835745450_28_12_2016_t_16_03_56/reads_discarded.fa
    discarding short reads
    fastaparse.pl dir_mapper_WT3_1.fq_1835745450_28_12_2016_t_16_03_56/reads_letters.fa -a 18 > dir_mapper_WT3_1.fq_1
    835745450_28_12_2016_t_16_03_56/reads_no_short.fa 2>dir_mapper_WT3_1.fq_1835745450_28_12_2016_t_16_03_56/reads_to
    o_short
    collapsing reads
    collapse_reads_md.pl dir_mapper_WT3_1.fq_1835745450_28_12_2016_t_16_03_56/reads_no_short.fa WT3 > dir_mapper_WT3_
    1.fq_1835745450_28_12_2016_t_16_03_56/reads_nr.fa
    mapping reads to genome index
    bowtie -p 1 -f -n 0 -e 80 -l 18 -a -m 5 --best --strata /scratch/datasets/genome_indexes/ucsc/canFam3/bowtie_inde
    x/canFam3.fa  --al dir_mapper_WT3_1.fq_1835745450_28_12_2016_t_16_03_56/1.fq_mapped --un dir_mapper_WT3_1.fq_1835
    745450_28_12_2016_t_16_03_56/1.fq_not_mapped  dir_mapper_WT3_1.fq_1835745450_28_12_2016_t_16_03_56/reads_nr.fa di
    r_mapper_WT3_1.fq_1835745450_28_12_2016_t_16_03_56/mappings.bwt 2>bowtie.log

    convert_bowtie_output.pl dir_mapper_WT3_1.fq_1835745450_28_12_2016_t_16_03_56/mappings.bwt > dir_mapper_WT3_1.fq_
    1835745450_28_12_2016_t_16_03_56/mappings.arf
    trimming unmapped nts in the 3' ends
    parse_mappings.pl dir_mapper_WT3_1.fq_1835745450_28_12_2016_t_16_03_56/mappings.arf -j > dir_mapper_WT3_1.fq_1835
    745450_28_12_2016_t_16_03_56/mappings_trim.arf

    remove tmp dir
    rmtree(dir_mapper_WT3_1.fq_1835745450_28_12_2016_t_16_03_56)  

`mirdeep_mapper.3657760`:  

    handling file '1.fq' with prefix 'WT3'
    parsing fastq to fasta format
    discarding sequences with non-canonical letters
    discarding short reads
    collapsing reads
    mapping reads to genome index
    trimming unmapped nts in the 3' ends

`read.fa`:(showing first few lines)  

    >WT3_0_x5448657
    TACCCTGTAGAACCGAATTTGT
    >WT3_5448657_x670591
    TACCCTGTAGAACCGAATTTGTG
    >WT3_6119248_x498511
    TACCCTGTAGATCCGAATTTGT

# Use `miRDeep2.pl`    

## Output  

`mirdeep_mirdeep.3658561`:  

    miRDeep2 started at 16:23:17
    #Starting miRDeep2
    #testing input files
    #Quantitation of known miRNAs in data
    #parsing genome mappings
    #excising precursors
    #preparing signature
    #folding precursors
    #computing randfold p-values
    #running miRDeep core algorithm
    #running permuted controls
    #doing survey of accuracy
    #producing graphic results

    miRDeep runtime: 

    started: 16:23:17
    ended: 22:51:33
    total:6h:28m:16s

`mirdeep.log`: Detailed version of `mirdeep_mirdeep.3658561`  

`mirna_results_29_12_2016_t_16_23_17` folder: contains `.fa` and `.bed` results of known and novel miRNAs.  
`result_29_12_2016_t_16_23_17.bed`  
`result_29_12_2016_t_16_23_17.html`  
`result_29_12_2016_t_16_23_17.csv`  

`error_29_12_2016_t_16_23_17.log`: appears to be binary file(?) Unable to read.  
`mirdeep_runs` folder  

`dir_prepare_signature1483051245` folder: contains precursor bowtie index.   

`expression_29_12_2016_t_16_23_17.html`  
`miRNAs_expressed_all_samples_29_12_2016_t_16_23_17.csv`  
`expression_analyses` folder: contains `miRNA_expressed.csv`, `miRNA_not_expressed.csv`, and `expression_29_12_2016_t_16_23_17.html`  

`pdfs_29_12_2016_t_16_23_17` folder    

