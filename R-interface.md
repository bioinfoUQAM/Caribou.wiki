R wrapper functions are packed within the Caribou package.

To use the R interface in an R script, the script must be imported into the working environment as follows :
```
source(path/to/Caribou/Caribou/environments/R_interface/interface.R)
```

Then, there are 3 options available:

## Caribou analysis pipeline
Runnnin the pipeline using the function `caribou(config_file)`. The argument `config_file` is the same described in the section [Configuration file](https://github.com/bioinfoUQAM/Caribou/wiki/Configuration-file) of this wiki.

## Using the functions alone
Using one of the 4 major functions of the pipeline to run partial or custom analysis.

#### build_data()
Extracts k-mers profiles from sequences.\
Returns a python dictionnary containing the sequences, classes, kmers_list, ids, and taxas of the passed dataset.\
Arguments:
* file
> String. PATH to a `fasta` file corresponding to the database or the community to analyse sequences fasta
* host_file
> String or None. PATH to a `fasta` file corresponding to the host sequences if there is one.\
> Can only be used jointly with the database file
* prefix
> String. PATH to and filename prefix of outputed files
* dataset
> String. Name of the dataset.
* kmers_list
> List or None. List of k-mers previously extracted in another dataset, defaults to None.\
> This option must be used when extracting k-mers of host data or of a community after having extracted the one from the training database.
* k
> Integer. Length of the k-mers to extract, defaults to 4.
* low_var_threshold
> Float. The variance threshold that should be used to keep significatively different k-mers in profiles, defaults to 'None'.
This parameter should be used with full_kmers = False and should be located between 0 and 1.

#### bacteria_extraction()
Classifies sequences into bacteria and host (or only bacteria if there is no known host) using the specified machine learning model.\
Returns a python dictionnary containing the sequences, classes, kmers_list, ids, and taxas of the classified bacteria sequences.\
Arguments:
* metagenome_k_mers
* database_k_mers
* k length
* outdirs
* dataset
* classifier
* batch_size
* verbose
* cross-validation
* saving_host
* saving_unclassified
* n_jobs

#### classification()
Classifies sequences into multiple bacteria classes using the specified machine learning model.\
Returns a python dictionnary containing the sequences, classes, kmers_list, ids, and taxas of the classified sequences by taxons.\
Arguments:
* classified_data
* database_k_mers
* k length
* outdirs
* dataset
* classifier
* batch_size
* threshold
* verbose
* cross-validation
* n_jobs

#### outputs()
Creates output files and graphs.\
Available outputs are Kronagram, Abundance table and Full report of classification.\
Arguments:
* database_kmers
* results_dir
* k length
* classifier
* dataset
* host
* classified_data
* seq_file
* abundance_stats
* kronagram
* full_report

## Simulation
Using the `simulation()` function to simulate a sequencing dataset from a `fasta` file containing bacterial genomes before using the first 2 options to analyse the data.

#### simulation()
Takes a fasta file of genomes to simulate sequencing reads.\
Outputs an interleaved fasta of sequences.\
Arguments:
* fasta
> PATH to a fasta file containing bacterial genomes to build simulation from
* classes
> PATH to a csv file containing the classes associated to the fasta from which the simulation is built
* genomes
> Integer. The number of genomes to use for simulation
* reads
> Integer. The number of reads to simulate
* type
> Type of Illumina sequencing to be simulated among : MiSeq, HiSeq and NovaSeq
* prefix
> PATH to and filename prefix of outputed files