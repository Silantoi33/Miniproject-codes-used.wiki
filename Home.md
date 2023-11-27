# Documentation of Bioinformatics work.
### Done by Silantoi & Kelvin

# 'Genomic Analysis of Carbapenem-Resistant Pseudomonas aeruginosa Isolated From Urban Rivers Confirms Spread of Clone Sequence Type 277 Carrying Broad Resistome and Virulome Beyond the Hospital.'
- Whole genome sequencing was performed using an Illumina MiSeq platform with 300-bp read lengths. Reads were de novo assembled using SPAdes 3.13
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

### CARD & ResFinder
- CARD & ResFinder are dependencies of abricate tool

To install abricate-

`conda create -n abricate`

`conda activate abricate`

`conda install -c bioconda abricate`

To check abricate dependencies:- 

`abricate --list`

To run CARD:-

`abricate --db card --csv [name of the fasta file] > [output.csv]`

To run ResFinder:-

`abricate --db resfinder --csv [name of the fasta filee] > [output.csv]`


### Serotype using Past 1.0

- To check serotype you go to Past website
- Upload your fasta file and run to check the serotype 

### Strain typing using mlst

To install mlst:-

`conda create -n mlst`

`conda activate mlst`

`conda install -c bioconda mlst`

We used for loop to run mlst for our fasta files. 

`for sample in $(ls | cut -d _ -f 1,2,3); do echo $sample; mlst ${sample}_genomic.fasta | cut -f 1,2,3 >> mlst_output.csv; done`

The output will be name of the fasta file, Species name, and Stain type.

### Annotation using Prokka

To install:-

`conda create -n prokka -c conda-forge -c bioconda -c defaults`

To run:- 

`prokka --cpus 4 --prefix PA151 --kingdom Bacteria --locustag [name of fasta file]`


### Artemis for visualizing sequence features 

To install:-

`conda create -n artemis -c conda-forge -c bioconda -c defaults`

To run:-

`art`

The software tool will appear on the screen.
- go file / file manager / select .gff file 
- go again to file / open in DNA Plotter / Graph / pgc plot / draw


### BRIG

- To install we follow this youtube tutorial to install BRIG. Click [here](https://youtu.be/dWqypXMmar4?si=senrGHNkICaRABRr)
- After installing we still used youtube tutorial to run BRIG. Click [here](https://youtu.be/pobQgE4z-5Q?si=Tdff_a9ba__QErxH)
 


### pending
- Pangenome annotation- (Roary)
- Phylogenetic construction- (RAxML)