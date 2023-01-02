
![image](https://user-images.githubusercontent.com/61320660/156250025-f7c08bd6-b15e-4e5c-9949-e9f1afe56296.png)

## Inputs

### Preprocessing of sequenced data
The Caribou analysis pipeline takes as input a `.fasta` file containing sequences to be classified into bacterial species.
> The quality control steps following sequencing should be done according to the type of sequencing and platform used beforehand.

### Database preparation
The analysis pipeline was developed and tested using the [GTDB representatives database](https://data.gtdb.ecogenomic.org/releases/) using release 202 (latest available on 2021-06-23). This database is a currated version of the bacterial taxonomic representatives of the NCBI taxonomy database.
This database can be downloaded and built using the available scripts in this package.
> Any other database should work for training as long as the following file formats are respected : \
> Sequences : A `.fasta` file containing the same sequence IDs as the sequences present in the class file which can be gziped or not \
> Class : A tabulated file `.csv` containing a columns ID and a column for each known taxon identification

Another `.fasta` and `.csv` files can also be given if there is a known host which sequences should be removed from the analysed data if there is one

### Configuration file
A configuration file is necessary to run the Caribou analysis pipeline. This file regroups all user input necessary and is described in details in the section [Configuration file](https://github.com/bioinfoUQAM/Caribou/wiki/Configuration-file).

## Analysis steps
The Caribou analysis pipeline regroups 3 main steps for analysis.

These steps are designed to be used one after the other using the `Caribou.py` which implements the pipeline but any particular function or step can be used alone by importing it in another script.

### K-mers profile extraction
In this section, the inputed sequences are transformed into k-mers collections profiles.
Each k-mers of lenght k is stored into two files into the `outputs/community` folder specified by the user under the created `data` folder.
> * An `hdf5` file containing a table of the k-mers in the columns and the sequences IDs in the rows.
> * A `.npz` file containing a numpy array of the data associated with the k-mers profile

The `hdf5` file can be inspected using the command line functions packed with the [pytables package](https://www.pytables.org/index.html) using the following command to see a summary of the table:
```
ptdump -a /path/to/file.h5f
```
or using the following command to see the entire table (can be too large to read clearly by human eye if there is a lot of data)
```
ptdump -d /path/to/file.h5f
``` 

This step is performed on all inputed data and is necessary for further analysis.

### Binary classification of bacteria and host sequences
Here, the extracted k-mers profiles are used to train a machine-learning model to extract the sequences that can be identified as bacteria and can be compared to a host-removal step in classical analysis pipelines.

If host files supplied in the [configuration file](https://github.com/bioinfoUQAM/Caribou/wiki/Configuration-file) the host and bacteria sequences will be classified in this step using the default method if no other is supplied in the config file. The host sequences will be removed as well as any other sequences that cannot be classified as bacteria.

If there is no host file supplied, bacterias will be identified and extracted to only keep sequences that were classified as bacteria.

The accuracy of the classification depends greatly on the database used and it is recommended to use the GTDB representatives in the latest release available as described before.

The pretrained models available in this package were trained using the GTDB taxonomy representatives version 202 and can be used directly for both classification with (squash sequences) and without host. Should the user want to use another database or version of the GTDB taxonomy, there will be a training step which can vary in time and computing ressources needed according to its size and the length of the k-mers used.

> It is possible to reuse this analysis step to train and extract other taxas for analysis if wanted (ex: fungi, virus, protists, a specific bacterial taxa, etc.). But this feature was not implemented _per se_ and was not tested specifically.

At the end of this step, the k-mers profiles for sequences identified as bacteria are extracted to a new `hdf5` file and their associated data to a new `.npz` data file to keep track of every step if needed by the user.

Any sequence classified as host or unknown in this step will be remove from the k-mers profile. If the user wants to keep this data, it must be specified in the [configuration file](https://github.com/bioinfoUQAM/Caribou/wiki/Configuration-file).

### Multiclass classification of predicted bacterial sequences
In this section, the previously extracted bacteria sequences will be classified at each taxonomic rank available in the database class `.csv` file. If the GTDB database is used these ranks will correspond to species, genus, family, order, class and phylum. The Caribou pipeline starts classification from lower (species) level and goes up in the taxonomy to be able to classify the most sequences as possible and the most specific as possible.

As in the previous section, the default method used to classify the sequences is the one that was tested to be the most accurate and can be changed in the configuration file if wanted.

At each taxonomic rank classification step, the identified sequences will be saved into new `hdf5` and `.npz` files so that if there is a problem with a certain step, the previous results will be kept. Each new taxonomic rank classification step classifies only the sequences that were not classified in the previous rank or whose probability of classification was not high enough (see [settings](https://github.com/bioinfoUQAM/Caribou/wiki/Configuration-file#settings) section of the config file for more details).

As with the previous step, the pretrained models available in this package were trained using the GTDB taxonomy representatives version 202 and can be used directly for classification of the associated taxonomic levels. Should the user want to use another database or version of the GTDB taxonomy, there will be a training step which can vary in time and computing ressources needed according to its size and the length of the k-mers used. Moreover, the accuracy of the classification depends greatly on the database used and it is recommended to use the GTDB representatives in the latest release available as described before.

## Outputs

There are 4 possible outputs following the analysis that can be inserted in the [configuration file](https://github.com/bioinfoUQAM/Caribou/wiki/Configuration-file):

* Abundance statistics
> A tabulated file `.tsv` containing the following informations :
> * Taxon : Each taxon identified by Caribou
> * Number of reads : The number of reads identified for each taxon
> * Relative abundance : The relative abundance of each taxons in the original dataset

* Kronagram
> An interactive phylogenic tree in html format that can be visualized in any web browser using the [KronaTools](https://github.com/marbl/Krona/tree/master/KronaTools)\
> A tabulated file `.tsv` containing the following informations used to infer the kronagram:
> * Abundance : Number of reads associated to each identified taxon
> * Phylogenic classification : Multiple columns corresponding to taxonomic classification

* Full report
> A tabulated file `.tsv` containing the following informations :
> * Sequence ID : The ID of the sequences classified by Caribou
> * Phylogenic classification : Multiple columns corresponding to taxons associated to each ID

* Summary
> A tabulated file `.tsv` containing informations about the number of reads classified at each step and their relative abundace in the original dataset

## Supplement

### R interface
An R script is provided to execute the Caribou analysis pipeline entirely or in parts in an R script.\
The script is described on the page [R interface](https://github.com/bioinfoUQAM/Caribou/wiki/R-interface)

### Simulated data
There is a possibility of creating simulated sequencing data using the [InSilicoSeq](https://insilicoseq.readthedocs.io/en/latest/) package for python. The script can be used alone through Unix command line interface or the functions can be called from another script.

### Potential upgrades in future releases
* Pipeline refinement using [Nextflow](https://www.nextflow.io/) or [SnakeMake](https://snakemake.readthedocs.io/en/stable/)
* MAGs discovery using clustering methods
* Classification refinement
* Extraction of significative k-mers profile using Kevolve methods adapted to bacteria or methods similar to Clark.
* Outputs in [BIOM format](https://biom-format.org/)
* Outputs in [CAMI format](https://github.com/CAMI-challenge/contest_information/blob/master/file_formats/CAMI_TP_specification.mkd)
* Software engineering to improve code base. For example, refactoring your code to make functions smaller and more readable, writing docstrings and tests, CI/CD workflows for automation of linting, testing, etc.