A curated version of the [GTDB v.202 representatives](https://data.gtdb.ecogenomic.org/releases/release202/202.0/) was used for training the models used in Caribou.
The pipeline was also benchmarked by comparing it's performances with [Kraken2](https://github.com/DerrickWood/kraken2) and [MetaPhlan3](https://github.com/biobakery/MetaPhlAn).
All data is available under [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/) on a repo administered by [Canada's Federated Research Data Repository](https://www.frdr-dfdr.ca/repo/)

Dataset repo link: [https://doi.org/10.20383/103.01160](https://doi.org/10.20383/103.01160)

Dataset repo organisation:
```
- root
|- training
|- benchmark
  |- contigs
  |- GTDB-genomes
  |- simulated-reads
  |- whole-genomes
|- models
```