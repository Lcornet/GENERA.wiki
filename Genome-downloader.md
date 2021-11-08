# Genome-downloader  

![GE-DW](https://github.com/Lcornet/GENERA/blob/main/images/Genome-downloader.png)

## 1. Goal  
This tool download genomes from NCBI website, from Refseq and Genbank by default (Genbank can be deactivated).  

## 2. Usage 

The first step of **Genome-downloader** is to setup a local copy of the NCBI taxonomy, by default in the current directory.
A path to another version of the taxonomy, build with BMC tools, can be provided.

The two mandatory fields are the taxonomic level (Choice between five taxa levels: phylum, class, order, family, genus) and the name of the taxonomic group.

Genbank is activated by defaults but can be deactivated with 'no' in the field.

    $ cp /home/ulg/bioec/lcornet/GENERA/Nextflow-scripts/Genome-downloader.nf .
    $ nextflow run Genome-downloader.nf --taxolevel=genus --group=Trichophyton --genbank=yes

### 2.1 HPC usage

Create a new directory:

    $ mkdir GENOME-DW
    $ cd GENOME-DW

Copy the **Genome-downloader** suite from the shared directory:

    $ cp /home/ulg/bioec/lcornet/GENERA/Nextflow-scripts/Genome-downloader.* .

Get the path of your current directory, symlink and original path:

    $ pwd            # this command will produce a path like: /scratch/ulg/bioec/lcornet/GENOME-DW
    $ readlink -f .  # this command will produce a path like: /scratch/users/l/c/lcornet/GENOME-DW

Use the two paths to complete the nextflow config file

    $ mv Genome-downloader.config nextflow.config
    $ nano -w nextflow.config (ctrl -X to quit and save)
    The file should look like this:
         process.container = '/home/ulg/bioec/lcornet/GENERA/Genome-downloader.sif'
         singularity.enabled = true
         singularity.cacheDir = "$PWD"
         singularity.autoMounts = false
         singularity.runOptions = '-B /scratch/ulg/bioec/lcornet/GENOME-DW -B /scratch/users/l/c/lcornet/GENOME-DW'

Edit the <FIELDS> in the job file with your needs:

    $ nano -w Genome-downloader.job
    $ The file should look like this:
         #!/bin/bash
         # Submission script for Nic5
         #SBATCH --time=5-01:00:00 # days-hh:mm:ss
         #
         #SBATCH --ntasks=1
         #SBATCH --cpus-per-task=1
         #SBATCH --mem-per-cpu=2625 # megabytes
         #SBATCH --partition=bio

         /home/ulg/bioec/lcornet/nextflow run Genome-downloader.nf --taxolevel=genues --group=Trichophyton

Submit you job:

    $ sbatch Genome-downloader.job


## 3. Nextflow trace 

**Genome-downloader** will produce a trace of the Nextflow processes, updated during the run of the analyse.

    executor >  local (6)
    [6b/46e887] process > Taxonomy (1)          [100%] 1 of 1 ✔
    [c3/a9b9a9] process > RefSeq (1)            [100%] 1 of 1 ✔
    [8a/32b3b0] process > GenBank (1)           [100%] 1 of 1 ✔
    [08/b1536d] process > GetGenomesRefseq (1)  [100%] 1 of 1 ✔
    [e9/d36d83] process > GetGenomesGenbank (1) [100%] 1 of 1 ✔
    [42/cf5508] process > CombineGenomes (1)    [100%] 1 of 1 ✔
    Completed at: 08-nov.-2021 13:55:09
    Duration    : 8m 17s
    CPU hours   : 0.2
    Succeeded   : 6

## 4. Output  

**Genome-downloader** produce an output directory called _Genome-downloader_output_.

    Genome-downloader_output:
    *Genome-downloader.log   #Log of Genome-downloader
    *Genomes.taxomonomy      #Taxonomy of the Genomes
    *-abbreviate.fna         #Genomes with simplified deflines

### 4.1. Genome-downloader.log

    Genome-downloader started at Mon Nov  8 13:54:42 CET 2021
    Genomes dowloaded:
    52

### 4.2. Genomes.taxomonomy

    GCA_000151175.1 Trichophyton equinum_GCA_000151175.1    GCA_000151175.1 Ascomycota; Eurotiomycetes; 
         Onygenales; Arthrodermataceae; Trichophyton; Trichophyton equinum
    GCA_000151455.1 Trichophyton tonsurans_GCA_000151455.1  GCA_000151455.1 Ascomycota; Eurotiomycetes; 
         Onygenales; Arthrodermataceae; Trichophyton; Trichophyton tonsurans
    ...

### 4.3. *-abbreviate.fna


    #Shorten deflines, corresponding to BMC format:
    >GCA_000151175.1|DS995840.1
    ATGTGCGTTCAAAGATTCGATGATTCACGGAATTCTGCAATTCACATTACTTATCGCATT
    TCGCTGCGTTCTTCATCGATGCCGGAACCAAGAGATCCGTTGTTGAAAGTTTTAACTGAT
    TTTTGCTTGCTAACGCTCAGACTGACAGCTCTTCTGaaagaatttttttttgcgtcTGTC
    ....

## 5. Cleaning 

It is important to clean you directory avec the run of the script.  
Indeed, nextflow keep a directory who will not be used but story a large amount of data.

    $ rm -rf work

## 6. FAQ

Nothing reported.  









  







