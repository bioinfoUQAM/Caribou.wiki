The Caribou pipeline can be used in multiple ways.

As mentionned in the [Home page](Home.md), the pipeline consists of 4 steps:
1. [K-mers representation of genetic sequences](#k-mers-representation-of-genetic-sequences)
2. [Bacterial sequences identification and host sequences exclusion](#bacterial-sequences-identification-or-host-sequences-exclusion)
3. [Top-down bacterial sequences classification](#top-down-bacterial-sequences-classification)
4. [Output to user](#outputs)

Since it is a pipeline, the basic usage is to use it as such and launch the whole analysis in one step by using the [whole pipeline](#whole-pipeline).

However, should the user want to run certain steps separately it is also possible to use [steps individually](#pipeline-steps).

Finaly, should the user want to run steps separately and then launch the whole pipeline, the already completed steps will be skipped and the pipeline will continue forward.

For example, let's consider the case where *k-mers* would have been extracted first and then we would want to get a classification for these *k-mers*. In this case, launching the whole pipeline and supplying the same arguments provided for extracting *k-mers* would make software detect the files and read them directly instead of parsing everything from source.

## Whole pipeline
The Caribou analysis pipeline requires only a [configuration file](Configuration-file.md) to be executed.

All the informations required by the pipeline are located in this configuration file and are described in the [according section](Configuration-file.md).

A template config file is available in the repo for the user to complete: [`Caribou/configs/template_config.ini`](https://github.com/bioinfoUQAM/Caribou/blob/main/configs/template_config.ini).

Once the configuration file is filled, the following command can be used to launch the pipeline:
```
Caribou_pipeline.py -c path/to/your/config.ini
```

## Pipeline steps
Partial scripts can be used to execute certain steps individually.

### *K-mers* representation of genetic sequences
The inputed sequences are transformed into *k-mers* collections profiles.
All *k-mers* profiles extracted are stored on disk under `data/{dataset}` in `parquet` file format. In these profiles, the *k-mers* are represented into a tensor of shape n, where n is the number of unique *k-mers* found in the training database.

This step is performed on all inputed data and is necessary for further analysis.
The pre-extracted *k-mers* profiles with k = 6 from the GTDB taxonomy representatives version 202 can be used directly for classification and bacteria detection. However, for host removal, the user should extract their host's reference sequences *k-mers* profiles, steps are described in the [*building database* section of this wiki](Building-database.md). 

**Files produced**:
> One of each file is produced for each dataset (database, host, dataset).
* A profile folder containing `parquet` files of a *k-mers* profile table in tensor form and an ID column.
* A `.npz` file containing a numpy array of the metadata associated with the *k-mers* profile

If extracting a new database:
* A *k-mers* list in `.txt` format containing one *k-mer* per line.

If extracting a new database and a host at the same time:
* A new profile folder containing `parquet` files of a *k-mers* profile table in tensor form and an ID column containing bacteria and host sequences.
* A `.npz` file containing a numpy array of the metadata associated with the *k-mers* profile containing bacteria and host sequences.

### Bacterial sequences identification and host sequences exclusion
The extracted k-mers profiles are used to extract the sequences that can be identified as bacteria and can be compared to a host-removal step in classical analysis pipelines.

If host files are supplied, the host and bacteria sequences will be classified in this step. The host sequences will be filtered out as well as any other sequences that cannot be classified as bacteria.

If there is no host file supplied, bacteria will be identified and extracted to only keep sequences that were classified as such.

> It is possible to reuse this analysis step to train and extract other taxas for analysis if wanted (ex: fungi, virus, protists, a specific bacterial taxa, etc.). But this feature was not implemented *per se* and was not tested specifically.

**Files produced**:
* A `.csv` file containing the classification at domain level of each sequence ID in the `results` folder

If training a new model:
* A model file in `.pkl` or `.hdf5` format in the `models` folder
* A folder containing the training distributed information in the `models` folder

If cross-validating a new model:
* A `.csv` file containing the comparison of true and predicted classification of each sequence ID in the `models` folder

### Top-down bacterial sequences classification
The previously extracted bacteria sequences will be classified at each taxonomic rank available in the database class `.csv` file. If the GTDB database is used these ranks will correspond to species, genus, family, order, class and phylum.

The Caribou pipeline uses a top-down approach to classify at a higher taxonomic rank first and filters out sequences that could not be classified as it descends ranks. This is done to be able to classify the most sequences as possible and produce a classification as specific as possible.

**Files produced**:
> The following files are produced for each taxa.
* A `.csv` file containing the classification of each sequence ID in the `results` folder

If training a new model:
* A model file in `.pkl` or `.hdf5` format in the `models` folder
* A folder containing the training distributed information in the `models` folder

If cross-validating a new model:
* A `.csv` file containing the comparison of true and predicted classification of each sequence ID in the `models` folder

### Outputs
Outputs are files of interest for subsequent biological analysis. 4 options are available:

**mpa-style file**
A tabulated file `.tsv` similar to MetaPhlan's output containing the following informations:
* Taxonomy: Each taxa identified by Caribou
* Number of reads: The number of reads identified for each taxa
* Relative abundance: The relative abundance of each taxa in the original dataset

**Kronagram**
An interactive phylogenic tree in `html` format that can be visualized in any web browser using the [KronaTools](https://github.com/marbl/Krona/tree/master/KronaTools)

A tabulated file `.tsv` containing the following informations used to infer the kronagram:
* Abundance: Number of reads associated to each identified taxon
* Phylogenic classification: Multiple columns corresponding to taxonomic classification

**Abundance report**
A tabulated file `.tsv` containing the following informations:
* Sequence ID: The ID of the sequences classified by Caribou
* Phylogenic classification: Multiple columns corresponding to taxas associated to each ID

**Summary**
A tabulated file `.tsv` containing informations about the number of reads classified at each step and their relative abundace in the original dataset