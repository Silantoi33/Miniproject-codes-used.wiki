# Documentation of Bioinformatics work done for this paper 'Genomic Analysis of Carbapenem-Resistant Pseudomonas aeruginosa Isolated From Urban Rivers Confirms Spread of Clone Sequence Type 277 Carrying Broad Resistome and Virulome Beyond the Hospital.'
- sequences were downloaded directly from Genbank using the accession number provided.
- sequences were already assembled. They were fasta files.
## Whole Genome Sequencing and Genomic Analysis
1. AMR (CARD & ResFinder)
2. annotation using NCBI-PGAP
3. serotype using Past 1.0
4. virulence
5. strain typing
6. SNP-based Phylogenetic- (Prokka)
7. Pangenome annotation- (Roary)
8. Phylogenetic construction- (RAxML)
9. Comparative genomic analysis- (BRIG)

### AMR
abritamr was the tool that was used to check virulence and AMR genes
#### codes used for abritamr in linux
To install:-

`conda create -n abritamr`

`conda activate abritamr`

`conda install -c bioconda abritamr`

To run:-

`abritamr run -c [name of file]`


`


