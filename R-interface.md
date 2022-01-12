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
> This parameter should be used with full_kmers = False and should be located between 0 and 1.

#### bacteria_extraction()
Classifies sequences into bacteria and host (or only bacteria if there is no known host) using the specified machine learning model.\
Returns a python dictionnary containing the sequences, classes, kmers_list, ids, and taxas of the classified bacteria sequences.\
Arguments:
* metagenome_k_mers
> Python dictionnary containing the k-mers profile data of the metagenome to classify
* database_k_mers
> Python dictionnary containing the k-mers profile data of the database used for training
* k
> Integer. Length of the k-mers of the profiles.
* outdirs
> Python dictionnary containing the PATH to folders to save data.\
> It should at least contain `data_dir` and `models_dir`
* dataset
> String. Name of the dataset.
* classifier
> String. Name of the classifier to use, defaults to "deeplstm".
* batch_size
> Integer. The size of the batches to be used, defaults to 32. \
> The classifiers will be trained by using only parts of the data at one time. \
> This parameter is mainly used to deal with big data on smaller RAM.
* verbose
> Boolean. If the program should be verbose and send to stdout wich step it is doing, defaults to "True". \
> If '1', 'yes', 'true', 'on' or 'True' are used, the program will be verbose. \
> If '0', 'no', 'false', 'off' or 'False' are used, the program will not be verbose.
* cv
> Boolean, if cross-validation statistics should be computed and saved into graphs, defaults to "True". \
> If '1', 'yes', 'true', 'on' or 'True' are used, cross-validation will be computed. \
> If '0', 'no', 'false', 'off' or 'False' are used, cross-validation will not be computed. \
> If this option is used, the folder `outdir/plots` will be created and the graphs containing the cross-validation statistics saved there.
* saving_host
> Boolean. If the sequences identified as host should be extracted to a file, defaults to "True". \
> If '1', 'yes', 'true', 'on' or 'True' are used, the host sequences will be saved to a file. \
> If '0', 'no', 'false', 'off' or 'False' are used, the host sequences will not be saved to a file.
* saving_unclassified
> Boolean, If the unclassified sequences in host extraction step should be extracted to a file, defaults to "True". \
> If '1', 'yes', 'true', 'on' or 'True' are used, the unclassified sequences will be saved to a file. \
> If '0', 'no', 'false', 'off' or 'False' are used, the unclassified sequences will not be saved to a file.
* n_jobs
> Integer. Number of cross-validation jobs to run, defaults to 1. \
> This option should be used with the cross_validation option as it will be ignored otherwise. \
> If multiple cross-validation jobs are ran, the program will keep the one with the best statistics and discard the others after having produced the graphs. \
> If there is a GPU enabled on the machine used, the program will parallelise the training by using multiple cores. Otherwise, it will try to run on multiple threads at the same time. Finally, if no parallelisation can be done, all training and cross-validation will be done back-to-back.

#### classification()
Classifies sequences into multiple bacteria classes using the specified machine learning model.\
Returns a python dictionnary containing the sequences, classes, kmers_list, ids, and taxas of the classified sequences by taxons.\
Arguments:
* classified_data
> Python dictionnary containing the k-mers profile data of the previously classified data.
> One key per taxa should be used.
* database_k_mers
> Python dictionnary containing the k-mers profile data of the database used for training.
* k
> Integer. Length of the k-mers of the profiles.
* outdirs
> Python dictionnary containing the PATH to folders to save data.\
> It should at least contain `data_dir` and `models_dir`
* dataset
> String. Name of the dataset.
* classifier
> String. Name of the classifier to use, defaults to "lstm_attention".
* batch_size
> Integer. The size of the batches to be used, defaults to 32. \
> The classifiers will be trained by using only parts of the data at one time. \
> This parameter is mainly used to deal with big data on smaller RAM.
* Threshold
> Float. The threshold that should be used to determine if a sequence is classified or not depending on the probability of being assigned a class, defaults to 0.8 (80% confidence or higher to be classified).
> This parameter should be located between 0 and 1.
* verbose
> Boolean. If the program should be verbose and send to stdout wich step it is doing, defaults to "True". \
> If '1', 'yes', 'true', 'on' or 'True' are used, the program will be verbose. \
> If '0', 'no', 'false', 'off' or 'False' are used, the program will not be verbose.
* cv
> Boolean, if cross-validation statistics should be computed and saved into graphs, defaults to "True". \
> If '1', 'yes', 'true', 'on' or 'True' are used, cross-validation will be computed. \
> If '0', 'no', 'false', 'off' or 'False' are used, cross-validation will not be computed. \
> If this option is used, the folder `outdir/plots` will be created and the graphs containing the cross-validation statistics saved there.
* n_jobs
> Integer. Number of cross-validation jobs to run, defaults to 1. \
> This option should be used with the cross_validation option as it will be ignored otherwise. \
> If multiple cross-validation jobs are ran, the program will keep the one with the best statistics and discard the others after having produced the graphs. \
> If there is a GPU enabled on the machine used, the program will parallelise the training by using multiple cores. Otherwise, it will try to run on multiple threads at the same time. Finally, if no parallelisation can be done, all training and cross-validation will be done back-to-back.

#### outputs()
Creates output files and graphs.\
Available outputs are Kronagram, Abundance table and Full report of classification.\
Arguments:
* database_kmers
> Python dictionnary containing the k-mers profile data of the database used for training
* results_dir
> String. PATH to a directory where outputs will be stored
* k
> Integer. Length of the k-mers of the profiles.
* classifier
> String. Name of the classifier used, defaults to "lstm_attention".
* dataset
> String. Name of the dataset.
* host
> String. Name of the host.
* classified_data
> Python dictionnary containing the k-mers profile data of the previously classified data.
> One key per taxa should be used.
* seq_file
> String. PATH to the seq_file created by the `build_data()` function.
* abundance_stats
> Boolean, if abundance staticstics table should be outputed, defaults to "True". \
> If '1', 'yes', 'true', 'on' or 'True' are used, the table will be created. \
> If '0', 'no', 'false', 'off' or 'False' are used, the table will not be created. \
* kronagram
> Boolean, if the Kronagram should be outputed, defaults to "True". \
> If '1', 'yes', 'true', 'on' or 'True' are used, the Kronagram will be created. \
> If '0', 'no', 'false', 'off' or 'False' are used, the Kronagram will not be created. \
* full_report
> Boolean, if a full report table should be outputed, defaults to "True". \
> If '1', 'yes', 'true', 'on' or 'True' are used, the table will be created. \
> If '0', 'no', 'false', 'off' or 'False' are used, the table will not be created. \

## Simulation
Using the `simulation()` function to simulate a sequencing dataset from a `fasta` file containing bacterial genomes before using the first 2 options to analyse the data.

#### simulation()
Takes a fasta file of genomes to simulate sequencing reads.\
Outputs an interleaved fasta of sequences.\
Arguments:
* fasta
> String. PATH to a fasta file containing bacterial genomes to build simulation from
* classes
> String. PATH to a csv file containing the classes associated to the fasta from which the simulation is built
* genomes
> Integer. The number of genomes to use for simulation
* reads
> Integer. The number of reads to simulate
* type
> String. Type of Illumina sequencing to be simulated among : MiSeq, HiSeq and NovaSeq
* prefix
> String. PATH to and filename prefix of outputed files