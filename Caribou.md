Welcome to the Caribou wiki!

## Inputs

### Preprocessing of sequenced data
The Caribou analysis pipeline takes as input a `.fasta` file containing sequences to be classified into bacterial species. \
> The quality control steps following sequencing should be done according to the type of sequencing and platform used beforehand. \

### Database preparation

### Configuration file

## Analysis steps

### K-mers profile extraction

### Binary classification of bacteria and host sequences

### Multiclass classification of predicted bacterial sequences

## Outputs

There are 4 possible outputs following the analysis that can be inserted in the [configuration file](https://github.com/bioinfoUQAM/Caribou/wiki/Configuration-file):

* Abundance statistics
> A tabulated file (.tsv) containing the following informations :\
> * Taxon : Each taxon identified by Caribou
> * Number of reads : The number of reads identified for each taxon
> * Relative abundance : The relative abundance of each taxons in the original dataset

* Kronagram
> An interactive phylogenic tree in html format that can be visualized in any web browser using the [KronaTools](https://github.com/marbl/Krona/tree/master/KronaTools)
> A tabulated file (.tsv) containing the following informations used to infer the kronagram:\
> * Abundance : Number of reads associated to each identified taxon
> * Phylogenic classification : Multiple columns corresponding to taxonomic classification

* Full report
> A tabulated file (.tsv) containing the following informations :\
> * Sequence ID : The ID of the sequences classified by Caribou
> * Phylogenic classification : Multiple columns corresponding to taxons associated to each ID

* Summary
> A tabulated file (.tsv) containing informations about the number of reads classified at each step and their relative abundace in the original dataset

## R interface

An R script is provided to execute the Caribou analysis pipeline entirely or in parts in an R script. \
The script is described on the page [R interface](https://github.com/bioinfoUQAM/Caribou/wiki/R-interface)

## Potential upgrades in future releases
* MAGs discovery
* Classification refinement
* Extraction of significative k-mers profile using Kevolve methods