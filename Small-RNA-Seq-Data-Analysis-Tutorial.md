# Preface  

Howdy all!  

I am going to share how I analyze small RNA-Seq data using miRDeep2 in supercomputer's Linux system at Texas A&M University.  

To know more about miRDeep2, please go to its [Official Website](https://www.mdc-berlin.de/8551903/en/research/research_teams/systems_biology_of_gene_regulatory_elements/projects/miRDeep).  

The [Documentation](https://www.mdc-berlin.de/36105849/en/research/research_teams/systems_biology_of_gene_regulatory_elements/projects/miRDeep/documentation) and [Sample Tutorial](http://petang.cgu.edu.tw/Bioinfomatics/Lecture/0_HTS/04/20120316.pdf) are available, however, there are still some trivial problems when using the tool. Therefore, I thought it would be beneficial if I can share the exact steps of how I analyzing my data.     

# Install miRDeep2 on the supercomputer  

An easy way to install the tool is to download [miRDeep2.0.0.8](https://www.mdc-berlin.de/45995549/en/research/research_teams/systems_biology_of_gene_regulatory_elements/projects/miRDeep/mirdeep2_0_0_8.zip) to `~/.local/bin` folder in the supercomputer by using the following command:  
    
    cd ~/.local/bin
    wget https://www.mdc-berlin.de/45995549/en/research/research_teams/systems_biology_of_gene_regulatory_elements/projects/miRDeep/mirdeep2_0_0_8.zip  
    unzip mirdeep2_0_0_8.zip  