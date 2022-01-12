## Command Line Interface
The simulation script located at `Caribou/Caribou/supplement/simulation.py` can be used in Unix command line to simulate a metagenomic sequencing dataset using the InSilicoSeq package. This is a wrapper module for using InSilicoSeq with a fasta file of genomes in input.
For more information on the InSilicoSeq package please refer [here](https://insilicoseq.readthedocs.io/en/latest/).
```
usage: simulation.py [-h] -f FASTA -c CLASSES [-g GENOMES] [-a READS] [-t {miseq,hiseq,novaseq}] -p PREFIX

Simulate metagenomics sequencing reads using InSilicoSeq package

optional arguments:
  -h, --help            show this help message and exit
  -f FASTA, --fasta FASTA
                        PATH to a fasta file containing bacterial genomes to build simulation from
  -c CLASSES, --classes CLASSES
                        PATH to a csv file containing the classes associated to the fasta from which the simulation is built
  -g GENOMES, --genomes GENOMES
                        Integer. The number of genomes to use for simulation
  -a READS, --reads READS
                        Integer. The number of reads to simulate
  -t {miseq,hiseq,novaseq}, --type {miseq,hiseq,novaseq}
                        Type of Illumina sequencing to be simulated among : MiSeq, HiSeq and NovaSeq
  -p PREFIX, --prefix PREFIX
                        PATH to and filename prefix of outputed files
```

## Simulation functions
Takes a fasta file of genomes to simulate sequencing reads.\
Outputs an interleaved fasta of sequences.\
The arguments should be contained in a dictionnary where the key is the parameter and the value is the value that should be used.\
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