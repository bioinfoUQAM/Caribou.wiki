## Python environment
To avoid conflicting versions packages, it is recomended to use a separate virtual environment to run the simulations because the InSilicoSeq package requires biopython <= 1.78 and the rest of Caribou was developped using biopython == 1.79.\
To do so, the following lines can be executed :
```
# Create a new virtual environment
ENV_DIR=/path/to/your/environment/folder
python3 -m venv $ENV_DIR/simulation

# Install the simulation requirements
source $ENV_DIR/simulations/bin/activate
pip install --no-index --upgrade pip
pip install -r Caribou/Caribou/supplement/sim_requirements.txt

# Run the simulation
python3 simulation.py [-h] -f FASTA -c CLASSES [-g GENOMES] [-a READS] [-t {miseq,hiseq,novaseq}] -p PREFIX
```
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
The arguments should be contained in a dictionnary where the keys are the arguments and the values should be used.\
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