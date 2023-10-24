## PhytoPipe: A Phytosanitary Pipeline for plant pathogen discovery using RNA-seq data

Welcome to the PhytoPipe wiki!  Here you will learn to install dependencies, set up databases, run the pipeline, and understand outputs.


## Table of Contents
1. [System Requirements](#system-requirements)
2. [Dependencies](#dependencies)
3. [Databases](#databases)
4. [Configuration](#configuration)
5. [Run PhytoPipe](#run-PhytoPipe)
6. [Test installation](#test-installation)
7. [Output](#output)
8. [Detailed output description](#detailed-output-description)
9. [Frequently asked questions](#faq)

## System Requirements
The following are the minimum specifications for running PhytoPipe:
```
Linux, Mac OS, or Windows (Docker only) operating system
>=300 GB RAM (Kraken2 requirement, depending on the Kraken2 database size)
multiple core CPU (>=32 cores is best)
1TB fast storage (SSD is best)
```
High speed CPU and multiple cores will allow more operations to be run in parallel.


## Dependencies
**We have a script (scripts/installTools.sh) to install all tools on an Ubuntu system**. The sudo user (having root privileges) is required for the installation. For other Linux or Mac systems, please install compiling required libraries and comment these libraries in installTools.sh, then run

```
sudo bash /path/to/PhytoPipe/scripts/installTools.sh /path/to/software
```

**Our PhytoPipe Docker image** is on [Docker hub](https://hub.docker.com/r/healthyplant/phytopipe). You can pull it to avoid manually installing software.

**For a Conda user**, [Mamba](https://mamba.readthedocs.io/en/latest/installation.html) is recommended for installing dependencies. The PhytoPipe environment can be created through the file environment.yml. Since Kraken2.1.2 can't be installed by Conda, please follow the Kraken2 installation below to install it. Suppose you're in a Conda base environment, here are commands to create the environment.
```shell
#install Mamba
conda install -c conda-forge mamba

#create a phytopipe environment with independencies:
mamba env create -f /path/to/PhytoPipe/environment.yml

# activate the environment:
conda activate phytopipe

#to quit the Phytopipe environment:
#conda deactivate phytopipe

#to remove PhytoPipe
#conda env remove --name phytopipe

#Krona is installed in [conda folder]/envs/phytopipe/opt/krona, you can set up softlinks for updateAccessions.sh and updateTaxonomy.sh
ln -s [conda folder]/envs/phytopipe/opt/krona/updateAccessions.sh ~/bin/updateAccessions.sh
ln -s [conda folder]/envs/phytopipe/opt/krona/updateTaxonomy.sh ~/bin/updateTaxonomy.sh

#update Krona taxonomy when you install/update databases
#updateTaxonomy.sh
#updateAccessions.sh

#Install Kraken2.1.2
#see below
```
Trimmomatic is in the folder [conda folder]/envs/phytopipe/share/trimmomatic-0.39-2.
You can edit the trimmomatic variable values in config.yaml.
``` 
trimmomatic: [conda folder]/envs/phytopipe/share/trimmomatic-0.39-2/trimmomatic.jar
adapters: [conda folder]/envs/phytopipe/share/trimmomatic-0.39-2/adapters/TruSeq3-SE.fa
```
---
Below are the required tools for PhytoPipe, you can install them according to your needs.

#### General tools
* Python3 is required for PhytoPipe. Python packages can be installed using pip
```shell
pip install versioneer
pip install biopython
pip install pandas
pip install pysam
pip install matplotlib
pip install Cython
```

* JAVA is required for some programs. If errors occur when using [open-jdk](https://openjdk.org/), please install [Oracle Java](https://www.oracle.com/java/technologies/javase-downloads.html) instead. Openjdk 11.0.13 is tested on Ubuntu.


* [Snakemake](https://snakemake.readthedocs.io/en/stable/)
 is a text-based workflow system. It is a tool to create reproducible and scalable data analyses. 
You can install the latest version of snakemake (v7.18.0) through its [Github page](https://github.com/snakemake/snakemake). 
```shell
cd /path/to/software
git clone https://github.com/snakemake/snakemake.git
cd snakemake
python setup.py install
snakemake -v
```

#### QC tools
* [BBTools](https://jgi.doe.gov/data-and-tools/bbtools/)
 is a suite of fast, multithreaded bioinformatics tools designed for the analysis of DNA and RNA sequence data. Five programs are used in the pipeline:
 ```
  bbduk.sh is used for removing host ribosomal RNA reads.
  clumpify.sh is used for removing duplicate reads.
  bbsplit.sh is used for removing control ex. Phix174 reads.
  reformat.sh is used for selecting >200bp contigs.
  filterbyname.sh is used for filtering sequences by id
```

BBTools can be installed using the following commands.
```shell
cd /path/to/software
wget https://sourceforge.net/projects/bbmap/files/BBMap_39.01.tar.gz
tar -xvzf BBMap_39.01.tar.gz
#link files to a bin folder in $PATH
ln -s /path/to/software/bbmap/*.sh ~/bin
```

* [Trimmomatic](http://www.usadellab.org/cms/?page=trimmomatic)
 is a flexible read trimming tool for Illumina NGS data.
```shell
cd /path/to/software
wget http://www.usadellab.org/cms/uploads/supplementary/Trimmomatic/Trimmomatic-0.39.zip
unzip Trimmomatic-0.39.zip
#trimmomatic is located in /path/to/software/Trimmomatic-0.39. This path should be used in the config.yaml file.
```

* [FastQC](https://www.bioinformatics.babraham.ac.uk/projects/fastqc/)
 is a quality control tool for high throughput sequence data.
```shell
cd /path/to/software
wget https://www.bioinformatics.babraham.ac.uk/projects/fastqc/fastqc_v0.11.9.zip 
unzip fastqc_v0.11.9.zip
chmod 755 /path/to/software/FastQC/fastqc 
ln -s /path/to/software/FastQC/fastqc ~/bin
```

* [QUAST](http://quast.sourceforge.net/quast)
 evaluates genome assemblies.
```shell
cd /path/to/software
wget https://github.com/ablab/quast/releases/download/quast_5.2.0/quast-5.2.0.tar.gz 
tar -xvzf quast-5.2.0.tar.gz 
cd quast-5.2.0
python setup.py install
```

* [Multiqc](https://multiqc.info/)
 is a modular tool to aggregate results from bioinformatics analyses across many samples into a single report.
```shell
pip install multiqc
```

#### Assembly tools

* [SPAdes](https://github.com/ablab/spades)
  (St. Petersburg genome assembler) is an assembly toolkit for bacterial (both single-cell MDA and standard isolates), fungal and other small genomes.
```shell
cd /path/to/software
wget http://cab.spbu.ru/files/release3.15.5/SPAdes-3.15.5-Linux.tar.gz
tar -xzf SPAdes-3.15.5-Linux.tar.gz
ln -s /path/to/software/SPAdes-3.15.5-Linux/bin/spades.py ~/bin/spades.py
```

* [Trinity](https://github.com/trinityrnaseq/trinityrnaseq/wiki)
 assembles transcript sequences from Illumina RNA-Seq data.

To install Trinity required [jellyfish](https://github.com/gmarcais/Jellyfish)
```shell
cd /path/to/software
wget https://github.com/gmarcais/Jellyfish/releases/download/v2.3.0/jellyfish-2.3.0.tar.gz
tar -zxvf jellyfish-2.3.0.tar.gz
cd jellyfish-2.3.0
./configure –prefix=/path/to/software/Jellyfish2.3.0
make
make install
cd ..
rm -rf jellyfish-2.3.0
```

To install Trinity required [salmon](https://github.com/COMBINE-lab/salmon)
```shell
cd /path/to/software
wget https://github.com/COMBINE-lab/salmon/releases/download/v1.9.0/salmon-1.9.0_linux_x86_64.tar.gz
tar -zxvf salmon-1.9.0_linux_x86_64.tar.gz
ln -s /path/to/software/salmon-1.9.0_linux_x86_64/bin/salmon ~/bin/salmon
```

To install [Cmake](https://cmake.org/)
```shell
cd /path/to/software
wget https://github.com/Kitware/CMake/releases/download/v3.25.2/cmake-3.25.2-linux-x86_64.tar.gz
tar -xvzf cmake-3.25.2-linux-x86_64.tar.gz
cd cmake-3.25.2-linux-x86_64
sudo ln -s /path/to/software/cmake-3.25.2-linux-x86_64/bin/* ~/.
```

To install autoconf-2.69 (this version is required by Trinity2.15)
```shell
cd /path/to/software
wget ftp://ftp.gnu.org/gnu/autoconf/autoconf-2.69.tar.gz 
tar zxvf autoconf-2.69.tar.gz
cd autoconf-2.69
./configure --prefix=/usr/
make
sudo make install  #sudo account is required
```

To install [Trinity](https://github.com/trinityrnaseq/trinityrnaseq/wiki)
```shell
cd /path/to/software
wget https://github.com/trinityrnaseq/trinityrnaseq/releases/download/Trinity-v2.15.1/trinityrnaseq-v2.15.1.FULL.tar.gz
tar -xvzf trinityrnaseq-v2.15.1.FULL.tar.gz
cd trinityrnaseq-v2.15.1 
make && make plugins
#sudo make install  #for sudo user to install executable files under /usr/local/bin
ln -s /path/to/software/trinityrnaseq-v2.15.1/bin/* ~/.   #setup softlinks in user bin
```

#### Read classification tools
* [Kraken2](http://ccb.jhu.edu/software/kraken2/)
 is a taxonomic classification system using exact k-mer matches to achieve high accuracy and fast classification speeds. 

```shell
cd /path/to/software
git clone https://github.com/DerrickWood/kraken2.git
cd kraken2
./install_kraken2.sh /path/to/software/kraken2.1.3
ln -s /path/to/software/kraken2.1.3/kraken2* ~/bin/
cd ..
rm -rf kraken2
```

* [Kaiju](http://kaiju.binf.ku.dk/)
 is a program for the taxonomic classification of high-throughput sequencing reads. Reads are directly assigned to taxa using the NCBI taxonomy and a reference database of protein sequences from microbial and viral genomes.

```shell
cd /path/to/software
wget https://github.com/bioinformatics-centre/kaiju/archive/refs/tags/v1.9.2.tar.gz
tar -xvzf v1.9.2.tar.gz
rm -rf v1.9.2.tar.gz
cd kaiju-1.9.2/src
make
cd ../..
ln -s /path/to/software/kaiju-1.9.2/bin/* ~/bin
```

* [Krona](https://github.com/marbl/Krona/wiki)
 allows hierarchical data to be explored with zooming, multi-layered pie charts.

```shell
cd /path/to/software
wget https://github.com/marbl/Krona/releases/download/v2.8.1/KronaTools-2.8.1.tar
tar -xvf KronaTools-2.8.1.tar
cd KronaTools-2.8.1
./install.pl -prefix=/path/to/software/KronaTools-2.8.1
ln -s /path/to/software/KronaTools-2.8.1/bin/* ~/bin/.
ln -s /path/to/software/KronaTools-2.8.1/updateAccessions.sh ~/bin/updateAccessions.sh
ln -s /path/to/software/KronaTools-2.8.1/updateTaxonomy.sh ~/bin/updateTaxonomy.sh
```

#### Annotation tools
* [NCBI Blast+](https://blast.ncbi.nlm.nih.gov/Blast.cgi?PAGE_TYPE=BlastDocs)
 finds regions of similarity between biological sequences. 

```shell
cd /path/to/software
wget https://ftp.ncbi.nlm.nih.gov/blast/executables/blast+/LATEST/ncbi-blast-2.13.0+-x64-linux.tar.gz
tar -xvzf ncbi-blast-2.13.0+-x64-linux.tar.gz
ln -s /path/to/software/ncbi-blast-2.13.0+/bin/* ~/bin/.
```

* [DIAMOND](https://github.com/bbuchfink/diamond)
 is a fast and sensitive protein sequence aligner.

```shell
cd /path/to/software
wget https://github.com/bbuchfink/diamond/releases/download/v2.1.1/diamond-linux64.tar.gz
tar -xvzf diamond-linux64.tar.gz
mkdir diamond2.1.1
mv diamond diamond2.1.1/
ln -s /path/to/software/diamond2.1.1/diamond ~/bin/diamond
```

#### Mapping tools
* [BWA](https://github.com/lh3/bwa)
 is a software package for mapping DNA sequences against a reference genome.
```shell
cd /path/to/software
git clone https://github.com/lh3/bwa.git
cd bwa 
make
sudo ln -s /path/to/software/bwa/bwa ~/bin/bwa
```

* [Bowtie2](http://bowtie-bio.sourceforge.net/bowtie2/index.shtml)
 is an ultrafast and memory-efficient tool for aligning sequencing reads to reference sequences. 
The default mapping tool is BWA. Bowtie2 is optional.
```shell
cd /path/to/software
wget https://sourceforge.net/projects/bowtie-bio/files/bowtie2/2.4.2/bowtie2-2.4.2-sra-linux-x86_64.zip
unzip bowtie2-2.4.2-sra-linux-x86_64.zip
mv bowtie2-2.4.2-sra-linux-x86_64 bowtie2-2.4.2
ln -s /path/to/software/bowtie2-2.4.2/bowtie2* ~/bin/.
```

* [BCFtools](https://github.com/samtools/bcftools)
 is a set of utilities for variant calling and manipulating VCFs and BCFs.
```shell
cd /path/to/software
wget https://github.com/samtools/bcftools/releases/download/1.16/bcftools-1.16.tar.bz2
tar -xvjf bcftools-1.16.tar.bz2
cd bcftools-1.16
autoheader 
autoconf -Wno-syntax 
./configure --prefix=/path/to/software/bcftools1.16
make 
make install
cd ..
ln -s /path/to/software/bcftools1.16/bin/bcftools ~/bin/bcftools
rm -rf bcftools-1.16
```

* [Samtools](https://github.com/samtools/samtools)
 is a set of utilities for handling SAM, BAM, CRAM.
```shell
cd /path/to/software
wget https://github.com/samtools/samtools/releases/download/1.16.1/samtools-1.16.1.tar.bz2
tar -xvjf samtools-1.16.1.tar.bz2
cd samtools-1.16.1
autoheader 
autoconf -Wno-syntax 
./configure --prefix=/path/to/software/samtools1.16.1
make 
make install
cd ..
ln -s /path/to/software/samtools1.16.1/bin/samtools ~/bin/samtools
rm -rf samtools-1.16.1
```


#### Other tools
* [Bedtools](https://bedtools.readthedocs.io/en/latest/)
 is a fast, flexible toolset for genome arithmetic.
```shell
cd /path/to/software
mkdir bedtools2
cd bedtools2
wget https://github.com/arq5x/bedtools2/releases/download/v2.30.0/bedtools.static.binary
mv bedtools.static.binary bedtools
chmod a+x bedtools
cd ..
ln -s /path/to/software/bedtools2/bedtools ~/bin/bedtools
```

* [MUMmer4](https://mummer4.github.io/)
 is a fast and versatile genome alignment system. To use orderOreint.py in [Viral-NGS](https://github.com/broadinstitute/viral-ngs), mummer4 must be installed by conda.
```shell
cd /path/to/software
wget https://github.com/mummer4/mummer/releases/download/v4.0.0rc1/mummer-4.0.0rc1.tar.gz
tar -xvzf mummer-4.0.0rc1.tar.gz
cd mummer-4.0.0rc1
./configure --prefix=/path/to/software/mummer4.0.0rc1
make
make install
cd ..
ln -s /path/to/software/mummer4.0.0rc1/bin/* ~/bin/.
rm -rf mummer-4.0.0rc1
ldconfig
```

* [Seqtk](https://github.com/lh3/seqtk)
 is a fast and lightweight tool for processing sequences in the FASTA or FASTQ format.
```shell
cd /path/to/software
git clone https://github.com/lh3/seqtk.git
cd seqtk
make
ln -s /path/to/software/seqtk/seqtk ~/bin/seqtk
```

* [GNU parallel](https://www.gnu.org/software/parallel/) is a shell tool for executing jobs in parallel using one or more computers.
```shell
cd /path/to/software
wget http://ftp.gnu.org/gnu/parallel/parallel-latest.tar.bz2
tar xjf parallel-latest.tar.bz2
cd parallel-yyyymmdd #parallel-20230122
./configure --prefix=/path/to/software/parallel
make
make install
cd ..
ln -s /path/to/software/parallel/parallel ~/bin/parallel
rm -rf parallel-yyyymmdd #parallel-20230122
```

* The NCBI [Entrez Programming Utilities](https://www.ncbi.nlm.nih.gov/books/NBK25500/) 
are a set of eight server-side programs that provide a stable interface into the Entrez query and database system at the NCBI.
```shell
cd /path/to/software
wget ftp://ftp.ncbi.nlm.nih.gov/entrez/entrezdirect/edirect.tar.gz
gunzip -c edirect.tar.gz | tar xf -
cd edirect
./nquire -dwn ftp.ncbi.nlm.nih.gov entrez/entrezdirect xtract.Linux.gz
gunzip -f xtract.Linux.gz
chmod +x xtract.Linux
cd ..
find /path/to/software/edirect -type f -executable -exec ln -s {} ~/bin/ \;
```

* **assembly.py order_and_orient** in Broadinstitute [Viral-NGS](https://github.com/broadinstitute/viral-ngs) is used to generate pseudo-contigs. It is integrated with the pipeline.

* **extract_kraken_reads.py** in [KrakenTools](http://ccb.jhu.edu/software/krakentools) is used to remove host reads (not completely). It is integrated with the pipeline.


## Databases
**We have a script (scripts/updateDatabase.sh) to install/update all databases**.  Please find the newest RVDB version from [RVDB database, protein version](https://rvdb-prot.pasteur.fr/) and use the full paths in the following command.
```
nohup bash /path/to/PhytoPipe/scripts/updateDatabase.sh /path/to/PhytoPipe /path/to/my/database RVDB_version(ex. v25.0) &
```
This script could take several days to run Kraken2 database building. Please check nohup log file in your running folder for the progress
```shell
tail nohup.out
ls -ltr /path/to/my/database
```
If the existing kraken_db are found, the new folder kraken_db.1 will be used to build the database. Since it will take several days to build, please make sure the new database works before you rename them.  
```shell
mv /path/to/my/database/kraken_db.1 /path/to/my/database/kraken_db
```
With the NCBI nt database size is increasing, kraken2 database building requires more and more memory. We use the option "--max-db-size 128000000000" to limit the memory usage to 128Gb. You can change the number according to your computer memory, such as 256000000000 for 256Gb, 64000000000 for 64Gb, 32000000000 for 32Gb.  
If you meet a memory limitation for Kaiju, we recommend you to directly download the pre-build database nr_euk from [Kaiju server](https://kaiju.binf.ku.dk/server) or build your virus only database (rvdb or viruses).  

After you finish the database building, please update database paths in config.yaml.
```
krakenDb: /path/to/my/database/kraken_db
kaijuDb: /path/to/my/database/kaiju_db/kaiju_db_nr_euk.fmi
blastnDb: /path/to/my/database/ncbi_nt/nt
blastxDb: /path/to/my/database/ncbi/nr.dmnd
#blastnViralDb: /path/to/my/database/ncbi/refseq_viral_genomic.fa
blastnViralDb: /path/to/my/database/ncbi/plantvirus.fa
#blastnViralTaxonDb: /path/to/my/database/ncbi/taxonomy/refseq_viral.gb_taxon.txt
blastnViralTaxonDb: /path/to/my/database/ncbi/taxonomy/plantvirus.gb_taxon.txt
blastxViralDb: /path/to/my/database/ncbi/rvdb.dmnd
blastxViralTaxonDb: /path/to/my/database/ncbi/taxonomy/rvdb.gb_taxon.txt
euk_rRNA: /path/to/my/database/rRNA/silva-euk_combined_rRNA.fasta
taxDb: /path/to/my/database/ncbi/taxonomy
microbialTaxon: /path/to/my/database/ncbi/microbial.tids
acronymDb: /path/to/PhytoPipe/db/ICTV_virus_acronym2019.txt
monitorPathogen: /path/to/PhytoPipe/db/monitorPathogen.txt
control: /path/to/PhytoPipe/db/phi-X174.fasta
```

---
Here are all databases and the commands to build them separately.
* [NCBI blastdb nt database](https://ftp.ncbi.nlm.nih.gov/blast/documents/blastdb.html)
 can be retrieved automatically with update_blastdb.pl, which is part of the BLAST+ suite.

```shell
mkdir -p /path/to/my/database/ncbi_nt
cd /path/to/my/database/ncbi_nt
update_blastdb.pl --decompress nt

#or directly downloading nt files, suppose ending number is 82. Run the following code
for i in `seq 0 9`
do
	echo $i
	wget ftp://ftp.ncbi.nlm.nih.gov/blast/db/nt.0$i.tar.gz
	wget ftp://ftp.ncbi.nlm.nih.gov/blast/db/nt.0$i.tar.gz.md5
	tar -xvzf nt.0$i.tar.gz
done

for i in `seq 10 82`
do
	echo $i
	wget ftp://ftp.ncbi.nlm.nih.gov/blast/db/nt.$i.tar.gz
	wget ftp://ftp.ncbi.nlm.nih.gov/blast/db/nt.$i.tar.gz.md5
	tar -xvzf nt.$i.tar.gz
done
```

* [NCBI nr data](https://ftp.ncbi.nlm.nih.gov/blast/documents/blastdb.html)
 can be downloaded from NCBI and made into a [diamond](https://github.com/bbuchfink/diamond/wiki) database format.
```shell
cd /path/to/my/database/ncbi
wget ftp://ftp.ncbi.nlm.nih.gov/blast/db/FASTA/nr.gz
diamond makedb --in nr.gz -d nr
```

* [Kraken2 NCBI nt database](https://github.com/DerrickWood/kraken2/wiki/Manual#custom-databases)
 can be built using the following command. 

**While updating kraken_db, please use a different folder, ex. [database_dir]/kraken_db1, in case of a failure. When the new database is built, you can replace the old one.**

**Please use [kraken2 Github version](https://github.com/DerrickWood/kraken2). If the step "kraken2-build --build" is stuck, please try [v2.0.8-beta](https://ccb.jhu.edu/software/kraken2/index.shtml?t=downloads) to run this step**
```shell
kraken2-build --download-taxonomy --threads 16 --db /path/to/my/database/kraken_db
kraken2-build --download-library nt --db /path/to/my/database/kraken_db
kraken2-build --build --threads 16 --db /path/to/my/database/kraken_db
```

**If you have a memory limitation for kraken2, you can try the following methods to reduce the memory usage.**

**First method**: increasing k-mer length. Run kraken2-build --build with --kmer-len NUM. The default is 35. You may try 37, 39, 41
```shell
kraken2-build --build --threads 16 --kmer-len 39 --db /path/to/my/database/kraken_db
```

**Second method**: limiting the kraken2 hash table size by --max-db-size 128000000000 (this limits the database to 128GB) 
```shell
kraken2-build --build --threads 32 --db /path/to/my/database/kraken_db --max-db-size 128000000000
```

**Third method**: downloading the [pre-built Kraken2 databases](https://benlangmead.github.io/aws-indexes/k2) 

**Fourth method**: reducing database contents following [Kraken2 custom database building](https://github.com/DerrickWood/kraken2/blob/master/docs/MANUAL.markdown).

Here are some steps for building a custom Kraken2 database:

**step1**. Download taxonomy
```shell
DBNAME=/path/to/my/database/kraken_db
kraken2-build --download-taxonomy --db $DBNAME
```

**step2**. Collect taxon id you need
```shell
#Bacteria (2), Fungi (4751),  Viruses (10239), Viridiplantae (plant) (33090), Oomycota (4762), Phytomyxea (parasite) (27796069), Protostomia (group of animals, including insects) (33317)
get_species_taxids.sh -t 2 > bacteria_taxIDs.txt
get_species_taxids.sh -t 4751 > fungi_taxIDs.txt
get_species_taxids.sh -t 10239 > viral_taxIDs.txt
get_species_taxids.sh -t 4762 > oomycota_taxIDs.txt
get_species_taxids.sh -t 33090 > plant_taxIDs.txt
```

**step3**. Extract sequences from NCBI blast nt database
```shell
nt_db=/path/to/my/database/ncbi_nt/nt
blastdbcmd -db $nt_db -dbtype nucl -taxidlist bacteria_taxIDs -outfmt ">%a|kraken:taxid|%T %t#X#%s" | sed 's/#X#/\n/g' > bacteria.fasta
blastdbcmd -db $nt_db -dbtype nucl -taxidlist fungi_taxIDs -outfmt ">%a|kraken:taxid|%T %t#X#%s" | sed 's/#X#/\n/g' > fungi.fasta
blastdbcmd -db $nt_db -dbtype nucl -taxidlist viral_taxIDs -outfmt ">%a|kraken:taxid|%T %t#X#%s" | sed 's/#X#/\n/g' > viral.fasta
blastdbcmd -db $nt_db -dbtype nucl -taxidlist oomycota_taxIDs -outfmt ">%a|kraken:taxid|%T %t#X#%s" | sed 's/#X#/\n/g' > oomycota.fasta
blastdbcmd -db $nt_db -dbtype nucl -taxidlist plant_taxIDs -outfmt ">%a|kraken:taxid|%T %t#X#%s" | sed 's/#X#/\n/g' > plant.fasta
```

**step4**. Add sequences to library (You can change k-mer size here using --kmer-len NUM)
```shell
kraken2-build --add-to-library bacteria.fasta --db $DBNAME
kraken2-build --add-to-library fungi.fasta --db $DBNAME
kraken2-build --add-to-library viral.fasta --db $DBNAME
kraken2-build --add-to-library oomycota.fasta --db $DBNAME
kraken2-build --add-to-library plant.fasta --db $DBNAME
```

**step5**. Remove fasta files and tax id files
```shell
rm plant.fasta
rm viral.fasta
rm oomycota.fasta
rm fungi.fasta
rm bacteria.fasta
rm *_taxIDs.txt
```

**step6**. Build the database
```shell
kraken2-build --build --threads 16 --db $DBNAME
```

* [Kaiju nr+euk database](http://kaiju.binf.ku.dk/server)
 includes protein sequences from nr: Bacteria, Archaea, Viruses, Fungi and microbial eukaryotes. You can download the pre-built database from the [Kaiju server](https://kaiju.binf.ku.dk/server) or build the newest one by following the below commands.
```shell
DBNAME=/path/to/my/database/kaiju_db
mkdir $DBNAME
cd $DBNAME
nohup /path/to/software/kaiju/bin/kaiju-makedb -t 16 -s nr_euk &
```

If you're just interested in viruses and your computer memory is small (<128G), you can download the RVDB database from [Kaiju server](https://kaiju.binf.ku.dk/server)
```shell
cd $DBNAME
wget https://kaiju.binf.ku.dk/database/kaiju_db_rvdb_2022-04-07.tgz
tar -xvzf kaiju_db_rvdb_2022-04-07.tgz
```
Or you can build yours
```shell
cd $DBNAME
/path/to/software/kaiju/bin/kaiju-makedb -t 16 -s rvdb #Viral proteins from RVDB-prot
/path/to/software/kaiju/bin/kaiju-makedb -t 16 -s viruses #Viral genomes from NCBI RefSeq
```

After it's done, You also need to set up the new kaijuDb value in config.yaml file.
```
#kaiju database file
kaijuDb: /path/to/my/database/kaiju_db/rvdb/kaiju_db_rvdb.fmi
#kaijuDb: /path/to/my/database/kaiju_db/viruses/kaiju_db_viruses.fmi  #if you prefer NCBI RefSeq, please uncomment this line by deleting "#" and comment the above line by adding "#" at the beginning.
```

* [Viral reference](https://ftp.ncbi.nlm.nih.gov/refseq/release/viral/)
 can be downloaded from NCBI refseq and made into a blast db. Note: If you want the strain level viruses, please use "blastDbType: 'all' " in config.yml or plant virus database or your own database (see below). 
```shell
cd /path/to/my/database/ncbi

wget -r -nd -np -A '*.genomic.fna.gz' ftp://ftp.ncbi.nlm.nih.gov/refseq/release/viral

zcat viral.*.genomic.fna.gz > refseq_viral_genomic.fa

makeblastdb -in refseq_viral_genomic.fa -dbtype nucl
```

* [Reference Viral Database (RVDB-prot)](https://rvdb-prot.pasteur.fr/)
 were developed by Thomas Bigot in Marc Eloit’s Pathogen Discovery group in collaboration with Center of Bioinformatics, Biostatistics and Integrative Biology (C3BI) at Institut Pasteur, for enhancing virus detection using next-generation sequencing (NGS) technologies. They are based on the [Reference Viral DataBase](https://rvdb.dbi.udel.edu/). Please find the newest version to download.
```shell
cd /path/to/my/database/ncbi
wget https://rvdb-prot.pasteur.fr/files/U-RVDBv#-prot.fasta.xz  #v25.0
xz --decompress U-RVDBv#-prot.fasta.xz
ln -s U-RVDBv#-prot.fasta RVDB.fasta
diamond makedb --in RVDB.fasta -d rvdb
```

* [Eukaryote ribosomal RNA database](https://github.com/biocore/sortmerna/tree/master/data/rRNA_databases)
 can be downloaded from the sortmerna website. Ribosomal RNA removal is implemented in the sample preparation procedure. It's best to remove them in the QC step.
```shell
cd /path/to/my/database/rRNA
wget https://github.com/biocore/sortmerna/raw/master/data/rRNA_databases/silva-euk-18s-id95.fasta
wget https://github.com/biocore/sortmerna/raw/master/data/rRNA_databases/silva-euk-28s-id98.fasta

cat silva-euk-* > silva-euk_combined_rRNA.fasta
```

* Virus name abbreviation(s)
 can be extracted from [ICTV Virus Metadata Repository (VMR)](https://ictv.global/vmr) file ex. VMR 010820 MSL35.xlsx. Just copy columns "Species" and "Virus name abbreviation(s)" to a text file named "ICTV_virus_acronym.txt". This file is in the /path/to/phytopipe/db folder now. You can edit or make your own one and set it up in config.yaml file.
```
acronymDb: /path/to/phytopipe/db/ICTV_virus_acronym.txt
```

* Monitor pathogens
 are your targeted pathogens (for example, PCR and ELISA test). The example file (monitorPathogen.txt) is in /path/to/phytopipe/db folder now. The National priority pest list in [CAPS website](https://caps.ceris.purdue.edu/pest-surveillance-guidelines/priority-pest-list-excel/2023) is included. You can modify this file based on your interests, then set it up in config.yaml file.
```
monitorPathogen: /path/to/phytopipe/db/monitorPathogen.txt
```

* Work with [NCBI Taxnomy](https://ftp.ncbi.nih.gov/pub/taxonomy/taxdump_readme.txt)

After installing Krona, please update taxonomy
```shell
updateTaxonomy.sh
updateAccessions.sh
```
If these two scripts are not in the path, please find them by
```shell
find [your Krona folder or conda folder] -name updateAccessions.sh
```

Download NCBI taxonomy and generate RVDB and viral reference taxon files.
```shell
mkdir -p /path/to/my/database/ncbi/taxonomy
cd /path/to/my/database/ncbi/taxonomy
wget https://ftp.ncbi.nih.gov/pub/taxonomy/taxdump.tar.gz
tar -xvzf taxdump.tar.gz

wget https://ftp.ncbi.nih.gov/pub/taxonomy/accession2taxid/prot.accession2taxid.gz
gunzip prot.accession2taxid.gz

wget https://ftp.ncbi.nih.gov/pub/taxonomy/accession2taxid/nucl_gb.accession2taxid.gz
gunzip nucl_gb.accession2taxid.gz

#get RVDB accession taxonomy using kaiju-addTaxonNames
grep ">" ../RVDB.fasta | cut -d "|" -f 3 > RVDB-prot.id.txt
parallel -k --pipepart -a prot.accession2taxid --block 100M fgrep -F -f RVDB-prot.id.txt | cut -f 2,3 > RVDB-prot.taxonId.txt
awk -v FS='\t' -v OFS='\t'  '{print "C",$1,$2}'  RVDB-prot.taxonId.txt > RVDB-prot.kaiju.out 
kaiju-addTaxonNames -t nodes.dmp -n names.dmp -i RVDB-prot.kaiju.out -o RVDB-prot.gb_taxon1.txt -p
cut -f 2- RVDB-prot.gb_taxon1.txt > rvdb.gb_taxon.txt
rm -f RVDB-prot.id.txt
rm -f RVDB-prot.taxonId.txt
rm -f RVDB-prot.gb_taxon1.txt
rm -f RVDB-prot.kaiju.out

#get viral reference taxonomy using kaiju-addTaxonNames
grep ">" ../refseq_viral_genomic.fa | cut -d " " -f 1 | sed 's/>//g' > refseq_viral_genomic.id.txt
parallel -k --pipepart -a nucl_gb.accession2taxid --block 100M fgrep -F -f refseq_viral_genomic.id.txt | cut -f 2,3 > refseq_viral_genomic.taxonId.txt
awk -v FS='\t' -v OFS='\t'  '{print "C",$1,$2}'  refseq_viral_genomic.taxonId.txt > refseq_viral_genomic.kaiju.out 
kaiju-addTaxonNames -t nodes.dmp -n names.dmp -i refseq_viral_genomic.kaiju.out -o refseq_viral_genomic.gb_taxon1.txt -p
cut -f 2- refseq_viral_genomic.gb_taxon1.txt > refseq_viral.gb_taxon.txt
rm -f refseq_viral_genomic.id.txt
rm -f refseq_viral_genomic.taxonId.txt
rm -f refseq_viral_genomic.gb_taxon1.txt
rm -f refseq_viral_genomic.kaiju.out
```

Blastn against NCBI nt is slow. Shrinking database to microbes (bacteria, fungi) and viruses can speed up blastn.
Get microbial taxon id using get_species_taxids.sh in [entrez-direct](https://anaconda.org/bioconda/entrez-direct).
```shell
cd /path/to/my/database/ncbi
get_species_taxids.sh -t 2 > bacteria.tids
get_species_taxids.sh -t 10239 > viruses.tids
get_species_taxids.sh -t 4751 > fungi.tids
get_species_taxids.sh -t 4762 > oomycetes.tids
cat fungi.tids bacteria.tids viruses.tids oomycetes.tids > microbial.tids

#please add microbial.tids in the config.yaml file
#microbialTaxon: /path/to/my/database/ncbi/microbial.tids
```

* [Plant Viral Database (VirusDetect)](http://virusdetect.feilab.net/cgi-bin/virusdetect/index.cgi) were collected by Cornell University. They can be downloaded from their [ftp server](http://bioinfo.bti.cornell.edu/ftp/program/VirusDetect/virus_database/). The script createPlantViralDb.py can convert VirusDetect database to the PhytoPipe required format.
```shell
python [PhytoPipe path]/scripts/createPlantViralDb.py -db /path/to/output/database/directory -n2 /path/to/taxonomy/nucl_gb.accession2taxid -p2 /path/to/taxonomy/prot.accession2taxid -nd /path/to/taxonomy/nodes.dmp -nm /path/to/taxonomy/names.dmp -ni /path/to/VirusDetect/Plants_248_U95/vrl_Plants_248_U95 -a /path/to/VirusDetect/Plants_248_U95/vrl_Plants_248_U95_prot -g /path/to/VirusDetect/Plants_248_U95/vrl_genbank.info.gz -i /path/to/VirusDetect/Plants_248_U95/vrl_idmapping.gz --nuc_prefix vrl_Plants_248_U95
--prot_prefix vrl_Plants_248_U95_pro 
#the input files are from NCBI taxonomy (see below) and VirusDetect (suppose Plants_248_U95.tar.gz and its annotation files are downloaded)
#several output files are in the desired database folder: vrl_Plants_248_U95_annotated.fasta and its formated blast database, vrl_Plants_248_U95.gb_taxon.txt, vrl_Plants_248_U95_prot_annotated.fasta and its diamond formatted database: vrl_Plants_248_U95_prot.dmnd, vrl_Plants_248_U95_prot.gb_taxon.txt
```
Please use the above plant virus databases to replace Viral reference and RVDB in config.yaml if you prefer the plant viruses:
```
blastnViralDb: /path/to/database/directory/vrl_Plants_248_U95_annotated.fasta
blastnViralTaxonDb: /path/to/database/directory/vrl_Plants_248_U95.gb_taxon.txt
blastxViralDb: /path/to/database/directory/vrl_Plants_248_U95_prot.dmnd
blastxViralTaxonDb: /path/to/database/directory/taxonomy/vrl_Plants_248_U95_prot.gb_taxon.txt
```

* **Custom blastn database.** Besides viral reference database and VirusDetect plant virus database, you can build your own virus database. We collected **2627 plant viruses** according to [ICTV Virus Metadata Resource (VMR)](https://ictv.global/vmr) and [Virus-Host DB](https://www.genome.jp/virushostdb/). You can modify the file [PhytoPipe]/db/plantvirus_taxon.txt to fit your needs and add suspicious virus sequence accession numbers you would like to exclude into the file db/unwantedSeqId.txt. Then, build your custom database using the following codes or our script [PhytoPipe]/scripts/buildBlastnDb.sh.
```shell
#input files
taxonFile=/path/to/phytopipe/db/plantvirus_taxon.txt
excludeSeqId=/path/to/phytopipe/db/unwantedSeqId.txt
nt_db=/path/to/my/database/ncbi_nt/nt
taxonomy_db=/path/to/my/database/ncbi/taxonomy

#go to work directory
cd /path/to/my/database/ncbi

#get virus taxon id
cut -f1 $taxonFile | sed '/TaxonId/d'> $taxonomy_db/taxIDs

#extract virus sequences from NCBI nt database
blastdbcmd -db $nt_db -dbtype nucl -taxidlist $taxonomy_db/taxIDs -out plantvirus.0.fasta

#remove unwanted sequences
/path/to/bbmap/filterbyname.sh ow=t include=f in=plantvirus.0.fasta out=plantvirus.fasta names=$excludeSeqId

#make blastn database
makeblastdb -in plantvirus.fasta -dbtype nucl

#get sequence taxonomy information
#get viral reference taxonomy using kaiju-addTaxonNames
grep ">" plantvirus.fasta | cut -d " " -f 1 | sed 's/>//g' > $taxonomy_db/seqid
parallel -k --pipepart -a $taxonomy_db/nucl_gb.accession2taxid --block 100M fgrep -F -f $taxonomy_db/seqid | cut -f 2,3 > $taxonomy_db/taxonId.txt
awk -v FS='\t' -v OFS='\t'  '{print "C",$1,$2}'  $taxonomy_db/taxonId.txt > $taxonomy_db/kaiju.out 
kaiju-addTaxonNames -t $taxonomy_db/nodes.dmp -n $taxonomy_db/names.dmp -i $taxonomy_db/kaiju.out -o $taxonomy_db/gb_taxon1.txt -p
cut -f 2- $taxonomy_db/gb_taxon1.txt > $taxonomy_db/plantvirus.gb_taxon.txt

#remove temp files
rm -rf plantvirus.0.fasta
rm -rf $taxonomy_db/taxIDs
rm -f $taxonomy_db/seqid
rm -f $taxonomy_db/taxonId.txt
rm -f $taxonomy_db/gb_taxon1.txt
rm -f $taxonomy_db/kaiju.out
```
Please use the above plant virus databases to replace Viral reference in config.yaml if you prefer your own plant viruses:
```
blastnViralDb: /path/to/my/database/ncbi/plantvirus.fasta
blastnViralTaxonDb: /path/to/my/database/ncbi/taxonomy/plantvirus.gb_taxon.txt
```

**Important: please frequently update databases to the latest version and use the same taxonomy database. It's better to run all updates in the same day.**


## Configuration
To run the snakemake pipeline, you need to modify the config file config.yaml containing information on parameters for the analysis in yaml-format. 
The required keys/value pairs are: 
```
#For single-read file, please uncomment the following three lines
#seq_type: 'se'  #'se' for single-readd, 'pe' for paired-end  
#strand1: ''  #'' for single-read file name without R1, 'R1' for single-read file name end with R1 or R1_001
#strand2: 'R2'  # keep it even no pair R2 file

#For paired-end file, please comment the above three lines for single-read files
seq_type: 'pe'  #'se' for single-read, 'pe' for paired-end  
strand1: 'R1'  # for pair-end file name with R1 and R2 or R1_001 and R2_001
strand2: 'R2'   #for R2 or R2_001

#here is your fastq file extension
input_format: 'fastq.gz'  #read file format. 'fq.gz' is also an option 

##number of computer cores or threads
number_of_threads: 16 

#please check wiki to see how to build the databases
#kraken2 database folder
krakenDb: /path/to/my/database/ncbi/kraken_db
#kaiju database file
kaijuDb: /path/to/my/database/kaiju_db/kaiju_db_nr_euk.fmi
#NCBI blastn nt database downloaded from NCBI
blastnDb: /path/to/my/database/ncbi_nt/nt
#NCBI nr database made by Diamond
blastxDb: /path/to/my/database/ncbi/nr.dmnd
#RVDB viral protein database made by Diamond
blastxViralDb: /path/to/my/database/ncbi/rvdb.dmnd
#RVDB viral protein sequences taxonomy information
blastxViralTaxonDb: /path/to/my/database/ncbi/taxonomy/rvdb.gb_taxon.txt
#SILVA 18S and 28S Eukaryote ribosomal RNA database
euk_rRNA: /path/to/my/database/rRNA/silva-euk_combined_rRNA.fasta
#NCBI taxonomy database
taxDb: /path/to/my/database/ncbi/taxonomy
#microbial taxon ids
microbialTaxon: /path/to/my/database/ncbi/microbial.tids

#you have three options to choose viral blastn database. Please uncomment only the database of your choosing, and comment the unchosen ones
#First database: plant virus database made by us or you, it's good for the strain level viruses
blastnViralDb: /path/to/my/database/ncbi/plantvirus.fa
#viral reference taxonomy onformation
blastnViralTaxonDb: /path/to/my/database/ncbi/taxonomy/plantvirus.gb_taxon.txt

#Second database: viral reference database
#blastnViralDb: /path/to/my/database/ncbi/refseq_viral_genomic.fa
#blastnViralTaxonDb: /path/to/my/database/ncbi/taxonomy/refseq_viral.gb_taxon.txt

#Third database: VirusDetect plant viruses
#blastnViralDb: /path/to/database/directory/vrl_Plants_248_U95_annotated.fasta
#blastnViralTaxonDb: /path/to/database/directory/vrl_Plants_248_U95.gb_taxon.txt
#blastxViralDb: /path/to/database/directory/vrl_Plants_248_U95_prot.dmnd
#blastxViralTaxonDb: /path/to/database/directory/taxonomy/vrl_Plants_248_U95_prot.gb_taxon.txt

#spike-in or contorl sequence file 
control: /path/to/phytopipe/db/phi-X174.fasta

#Virus acronym from ICTV
acronymDb: /path/to/phytopipe/db/ICTV_virus_acronym.txt

#your monitored pathogens, if you don't have them, leave the file empty
#the file is a tab delimited
#column titles are:TaxonId Species
#each line have a taxonomy ID and species name
monitorPathogen: /path/to/phytopipe/db/monitorPathogen.txt

#Blast database type
#'virus' is for blasting against RVDB and viral references.
#'all' is for blasting NCBI nt and nr. It could take a long time to finish
blastDbType: virus # or 'all' 

#Blast E-value cutoff 
blastEvalue: 1e-10

#reads used for assembly or mapping to a reference
#'trimmed' is for all trimmed reads including host reads
#'clean' is for all possible pathogen reads. host reads are supposed to be removed
mapReadType: 'clean' #'trimmed'

#trimmomatic, its adapters and parameters
trimmomatic: /path/to/software/Trimmomatic-0.39/trimmomatic-0.39.jar
adapters: /path/to/software/Trimmomatic-0.39/adapters/TruSeq3-SE.fa
trimmomatic_param: " LEADING:3 TRAILING:3 SLIDINGWINDOW:4:20 MINLEN:36 "

#de novo genome assembly tool
#'Trinity' or 'Spades'
assembler: Trinity # 'Spades'
#Spades parameters. Different kmers (k) may generate different results. 
spades_param: " --only-assembler --phred-offset 33 -k 21,51,71,91 "

#mapping tool
#'bwa' or 'bowtie'
mappingTool: bwa # 'bowtie2'
#mapping tool parameters
bwa_param: " -B 4 "  #default bwa setting #" -k 12 -A 1 -B 3 -O 1 -E 1 " #bwa loose mapping; 
bowtie2_param: " --very-sensitive-local -k 100 --score-min L,20,1.0 " #bowtie2 sensitive mapping; " --mp 20  --score-min L,-0.1,-0.1 " #bowtie2 very stringent mapping

#clumpify parameters
clumpify_param: "dedupe=t subs=0 passes=2 " #dupedist=40 optical=t # These parameters identify reads as duplicated only if they are an exact match (i.e., no substitution allowed).

#gobal variables, please do not change
#they can be changed in the command line
fastqDir: ""
flowCellDir: ""
workDir: ""
samples: ""

run_info:
  raw: raw                                #raw fastq file directoy
  log: logs                               #log files diretory
  qc: qc                                  #fastqc and multiqc directory
  trim: trimmed                           #trimmed directory
  clean: cleaned                          #clean reads after host, control ex. Phx174, duplicates removal
  assemble: assembly                      #assemble directory
  classify: classification                #read classification directory
  annotate: annotation                    #blast annotation directory  
  map: mapping                            #mapping reads directory   
  report: report                          #report directory    
  novel: novelVirus                       #novelVirus directory      
```

## Run PhytoPipe

Download PhytoPipe from github
```shell
cd /path/to/software
git clone https://github.com/healthyPlant/PhytoPipe.git
```

The fastq files need to follow one of the following specific naming conventions:

For single reads:
```
sampleName_R1_001.fastq.gz #Illumina default output
sampleName_R1.fastq.gz
sampleName.fastq.gz
```

For paired-end reads:
```
sampleName_R1_001.fastq.gz, sampleName_R2_001.fastq.gz #Illumina default output
sampleName_R1.fastq.gz, sampleName_R2.fastq.gz
sampleName_1.fq.gz, sampleName_2.fq.gz
```
**Important: Please do not include any "_R1", "_R2", ".", "_S1" or other "_S#" in the sampleName.**

**Important: Please do not mix paired-end and single read files in the same fastq folder.**

After setting up sequence file type and database paths in config.yaml file, PhytoPipe can be run as the input as a fastq folder (contains fastq.gz files) or an Illumina run folder.

**Important:** For workDir and fastqDir paths, full paths must be used.

For a fastq folder input:
```shell
snakemake  --configfile /path/to/software/PhytoPipe/config.yaml -s /path/to/software/PhytoPipe/Snakefile --config workDir=/path/to/output/folder fastqDir=/path/to/input/fastq/folder --cores [number of cores ex. 32]
```

For a raw Illumina run folder input:
```shell
snakemake  --configfile /path/to/software/PhytoPipe/config.yaml -s /path/to/software/PhytoPipe/Snakefile --config workDir=/path/to/output/folder flowCellDir=/path/to/Illumina/run --cores [number of cores ex. 32]
#Note: Illumina bcl2fastq must be installed and in $PATH for convert Binary Base Call (BCL) files to fastq files.
```

## Test installation
You can just test the virus detection by following our [test notebook](https://github.com/healthyPlant/PhytoPipe/blob/main/test/quick_test.ipynb). It should be done in a few hours. 

If you're interested in bacteria, fungi, and viruses, you can use the Illumina sequencing data (GenBank BioProject PRJNA562540) published by [Wright et al., 2020](https://journals.plos.org/plosone/article?id=10.1371/journal.pone.0227669) to test. They can be downloaded using fastq-dump in the NCBI tool [sratoolkit](https://www.ncbi.nlm.nih.gov/sra/docs/sradownload/).
```shell
#make a work directory
myworkdir=/my/phytopipe/test
mkdir -p $myworkdir/raw

#download files from NCBI and put all fastq.gz files in $myworkdir/raw folder
cd $myworkdir/raw
fastq-dump --split-files --defline-seq '@$ac:$sl:$si:$sn:$si $ri:N:0:$sg' --defline-qual '+'  --gzip SRX6762507
fastq-dump --split-files --defline-seq '@$ac:$sl:$si:$sn:$si $ri:N:0:$sg' --defline-qual '+'  --gzip SRX6762511

#rename files
mv SRX6762507_1.fastq.gz SRX6762507_R1.fastq.gz
mv SRX6762507_2.fastq.gz SRX6762507_R2.fastq.gz
mv SRX6762511_1.fastq.gz SRX6762511_R1.fastq.gz
mv SRX6762511_2.fastq.gz SRX6762511_R2.fastq.gz

ls -al $myworkdir/raw
#you should see four fastq.gz files

#modify the config file: /path/to/software/PhytoPipe/config.yaml
nano /path/to/software/PhytoPipe/config.yaml

#change the following lines
seq_type: 'pe'  
strand1: 'R1'  
strand2: 'R2'  

#Blast database type
blastDbType: 'all' 

#run PhytoPipe
#first dry-run
snakemake  --configfile /path/to/software/PhytoPipe/config.yaml -s /path/to/software/PhytoPipe/Snakefile --config workDir=$myworkdir --cores 32 -n
#if no errors in the above dry-run, then
nohup snakemake  --configfile /path/to/software/PhytoPipe/config.yaml -s /path/to/software/PhytoPipe/Snakefile --config workDir=$myworkdir --cores 32 &
# It could take several days to run since blastn against NCBI nt is so slow. The result is in the folder /my/phytopipe/test. The report files are in the folder /my/phytopipe/test/report.

#you can check the progress by viewing nohup.log file
tail nohup.out
```

The example report files are in [the test_report folder](https://github.com/healthyPlant/PhytoPipe/tree/main/doc/test_report.zip). Please download them and view.

## Output

The pipeline will create a folder-structure containing results from each part of the analysis in the given workDir.

### workDir/  
- raw/
  - fastq files or soft links for fastq files
- qc/
  - FastqQC, multiQC, and assembly evaluation quast results
- trimmed/
  - reads after removing rRNAs, duplicates, controls, and low quality bases 
- classification/
   - Kraken2 and Kaiju classification results: sample.kraken2.report.txt and sample.kaiju.table.txt, which can be used to find interesting pathogens. 
- cleaned/
   - possible pathogen reads including classified microbial and viral reads, and unclassified reads from Kraken2
- assembly/
  - contigs.fasta from assembler ex. Spades or Trinity
- annotation/
  - Output from blasting contigs against databases. The file sample.blastn.txt is from blastn against the viral references. The file sample.blastx.txt is from diamond-blastx against RVDB. The file sample.blast.nx.txt is a merged file for sample.blastn.txt and sample.blastx.txt. The file sample.blastnr.txt is from diamond-blastx against NCBI nr. The file sample.blastnt.txt is from blastn against NCBI nt. sample.blastnr.txt and sample.blastnt.txt are available when "blastDbType: all" is set in config.yaml.
- mapping/
  - Output from mapping reads to a virus genome. The bam file, consensus sequence, and coverage graphs are in the subfolder map2Ref. 
- novelVirus/
  - If a possible novel virus is discovered, its final contig (either a contig or pseudoContig from Viral-NGS) and its mapping files (bam file, coverage graph) are in the subfolder map2Contig.
- report/
  - report files: report.txt and report.html with all hyperlinked files
  - read qc track file: qcReadNumber.txt
  - contig blast result folder: blastnx
- logs/ 
  - Individual log files for each tool

## Detailed output description

### qcReadNumber.txt 
This file contains read numbers at each QC step. The fields in the file are:
```
    1. Sample
    2. RawReads 
    3. RawYield(Mbases) 
    4. Percent>=Q30Bases 
    5. RawMeanQualityScore 
    6. RibosomalRNA(%) 
    7. ReadsAfterRemoveDuplicates 
    8. ControlReads 
    9. ReadsAfterTrim 
    10. PossiblePathogenReads #include classified microbial and viral reads, and unclassified reads
```
### report.txt
This file contains five parts: read number, virus taxon information, mapping, blast, and sequence.
```
    1. Read number: ReadLength, TotalReads, CleanReadLength, CleanReads(Read# after trimming)
    2. Virus taxon information: RefId, TaxonId, Species, Taxonomy, Acronym
    3. Virus mapping information: RefTitle, RefLen, MappedReads, RPKM, PercentMappedreads, PercentGenomeCovered, MeanCoverage
    4. Blast: BlastType (consensus.blastn for a known virus; contig.blastn or contig.blastx for a novel virus), BlastEvalue, BlastIdentity, BlastDescription
    5. Sequnece: Consensus for a known virus; contig or pseudoContig for a novel virus
```
All mapping data are based on a known viral reference. If the virus is novel, BlastIdentity is low (usually < 80%) and MappedReads is low. But contig or pseudoContig is generated.

RPKM calculation:  MappedReads / ( RefLen/1000 * CleanReads/1,000,000 )

### report.html
This file contains a read fastQC report, Krona report for Kraken2 and Kaiju classification, tables for top blast results, and virus coverage graphs.

The main report (report.txt and report.html) summarizes viruses at the species level.

## <a name="faq"></a> Frequently asked questions (FAQs)

1. [How to discover a novel virus?](#novel)
2. [How to identify different viral strains?](#strains)
3. [How to map reads to a reference genome?](#map)
4. [How to find my monitored pathogens?](#monitor)
5. [How to find bacteria and fungus?](#bacteria)
6. [What's the difference between contig and consensus in report.txt?](#sequence)
7. [How to choose viral databases?](#database)
8. [Could I run PhytoPipe on a computer with a limited memory (e.g., 128Gb)?](#memory)
9. [What's the best database size for Kraken2?](#dbsize)

#### <a name="novel"></a>1. How to discover a novel virus?
PhytoPipe discover a novel virus at the protein level based on Kaiju classification and Blastx annotation. In report.txt, if BlastType is contig.blastx, the virus is possibly novel. The mapping graph can be viewed in the tag "Map reads to contigs" in report.html. The mapped read number to a known reference is very low (could be 0) in report.txt, but the one to the contig is high in report.html. The novel virus could be missed in report.txt if you built databases with different versions of taxonomy databases. In this circumstance, you can see a virus with high reads (e.g. >500) in the Kaiju report, but not in the Kraken2 report. Then you can check sample.blast.nx.txt to find novel contigs and further check the domains using [NCBI Conserved Domain Search](https://www.ncbi.nlm.nih.gov/Structure/cdd/wrpsb.cgi) or [InterPro](https://www.ebi.ac.uk/interpro/search/sequence/) or other tools.
 
The pipeline uses two criteria to identify a novel virus.
```
Identity of a contig Blastn against the closet viral reference < 80%
E-value of a contig Blastx against the closet viral protein < 1e-100
``` 
You can use the sample.blastnx.txt file in the annotation folder to manually apply different criteria.

These thresholds can be changed in scripts/selectCondidate.py.
```
evalue_cutoff_blastx = 1e-100
identity_cutoff = 80
```

#### <a name="strains"></a>2. How to identify different viral strains?
If you're interested in virus strains, please use plant virus databases (your custom database or VirusDetect database) and setup blastnViralDb and blastnViralTaxonDb in config.yaml. 
```
blastnViralDb: /my/database/ncbi/plantvirus.fasta  #or /path/to/database/vrl_Plants_248_U95_annotated.fasta
blastnViralTaxonDb: /my/database/taxonomy/plantvirus.gb_taxon.txt #or /path/to/database/vrl_Plants_248_U95.gb_taxon.txt
```
If you see a viral segment is missed in report.txt, please check sample.blastnt.txt which contains viral strain and segment information.


#### <a name="map"></a>3. How to map reads to a reference genome?
The bash script mapRead2Ref.sh in the scripts folder can be used to map reads to the reference and draw a coverage graph.
```
bash /path/to/PhytoPipe/scripts/mapRead2Ref.sh [script directory] [viral reference fasta file]  [sample name] [read1] [read2]
```
For example,
```
bash /path/to/PhytoPipe/scripts/mapRead2Ref.sh /path/to/PhytoPipe/scripts ref.fasta sampleA /workDir/cleaned/sampleA_R1.pathogen.fastq.gz /workDir/cleaned/sampleA_R2.pathogen.fastq.gz
```

The default mapping tool is BWA. Bowtie2 can be enabled in the script.

There are several options for both mapping tools.
```
bwaOption=" -k 12 -A 1 -B 3 -O 1 -E 1 " # good for read length <=100, Viral-NGS use it.
bwaOption=" -B 4 " #default bwa options. It's good for read length >=150 or paired-end
bwaOption=" -B 9 -O 16 " #BWA strict mapping
bowtieOption=" --mp 20  --score-min L,-0.1,-0.1 " #reads almost exactly match to the reference. It's good for mapping very similar virus genomes
bowtieOption=" --very-sensitive-local -k 100 --score-min L,20,1.0 " #mapping reads with mismatches. Pathoscope2 used it. 
```

#### <a name="monitor"></a>4. How to find my monitored pathogens?
The monitored pathogens can be found in Kraken2 and Kaiju read classification results in report.html. Please be cautious about the results with low reads support since low reads support means high false positives. PCR validation is needed for these pathogens.  

#### <a name="bacteria"></a>5. How to find bacteria and fungus?
The identified bacteria and fungi can be viewed in the Kraken2 and Kaiju Krona pie chart in report.html. If you want their sequences, please setup blastDbTye as 'all' in config.yaml. 

The result files sample.blastnt.txt and sample.blastnr.txt in the annotation folder contain all contig annotations. The file sample.blastnt.txt integrates NCBI blast nt and Kraken2 pathogen results. The file sample.blastnr.txt integrates NCBI blast nr and Kaiju tables. By simply sorting "Read number by classification" in the file, you can see the possible bacteria or fungi in the sample on the top. The file sample.blastnt.summary.txt summarizes read number and contig number for each taxon id at the nucleotide level. Since most bacterial and fungal sequences are rRNAs, you can get more accurate taxon information in this file. The file sample.blastnr.summary.txt summarizes read number and contig number for each taxon id at the protein level. This file is good for novel pathogen discovery. The NCBI nt and nr databases affect the result. It's better to use your positive controls and negative controls to adjust your threshold.   

If you have interested pathogens (e.g., phytoplasma), please put them in "/db/monitorPathogen.txt". You can view them in the Kraken table and Kaiju table in report.html. Even if some pathogens' titer is very low, you can still see the classified read for them.  

#### <a name="sequence"></a>6. What's the difference between contig and consensus in report.txt?
A contig is from de novo assembly or a pseudocontig from order_and_orient using MUMmer4 in Broadinstitute [Viral-NGS](https://github.com/broadinstitute/viral-ngs). A consensus sequence is from mapping reads to a reference and generated by Samtools and Bcftools. The pipeline compares two sequences for the same reference, and if the contig length is longer than the consensus sequence length (without N) 90%, the contig is reported. Otherwise the consensus is reported, which often occurs with viruses that have several short contigs. You can get all contigs and their annotations from sample.blastnx.txt, or sample.blastnt.txt and sample.blastnr.txt if you setup "blastDbType: 'all' " in config.yaml.

#### <a name="database"></a>7. How to choose viral databases?
If you want to know what viruses are in the sample, please use NCBI viral reference sequences (refseq_viral_genomic.fa). If you want to know different viral strains or novel viruses, please use VirusDetect plant virus database (ex. vrl_Plants_248_U95*), or our plant virus database plantvirus.fa, or your own database. If you only focus on plant viruses and don't want to see other viruses (e.g, insect viruses, fungal viruses), please use VirusDetect protein database in config.yml. Here are their values.
```
blastnViralDb: /path/to/database/directory/vrl_Plants_248_U95_annotated.fasta
blastnViralTaxonDb: /path/to/database/directory/vrl_Plants_248_U95.gb_taxon.txt
blastxViralDb: /path/to/database/directory/vrl_Plants_248_U95_prot.dmnd
blastxViralTaxonDb: /path/to/database/directory/taxonomy/vrl_Plants_248_U95_prot.gb_taxon.txt
```  

#### <a name="memory"></a>8. Could I run PhytoPipe in a computer with a limited memory (e.g., 128Gb)?
Both Kraken2 and Kaiju in PhytoPipe require a large memory (e.g., >300Gb) to run if you're interested in all pathogens (bacteria, fungi, and viruses). However, if you're just interested in viruses, you can reduce the database size by building virus only databases. Here are some commands.
```shell
#build Kaiju RVDB viral database
kaiju-makedb -s rvdb 
#the database file is kaiju_db_rvdb.fmi. please edit kaijuDb value in config.yaml
#kaijuDb: /path/to/my/database/kaiju_db/kaiju_db_rvdb.fmi

#build Kraken2 database
#1. Download taxonomy
DBNAME=/path/to/my/database/kraken_db_reduced
kraken2-build --download-taxonomy --db $DBNAME

#2. Collect plant and virus taxon id you need
get_species_taxids.sh -t 10239 > viral_taxIDs.txt
get_species_taxids.sh -t 33090 > plant_taxIDs.txt

#3. Extract sequences from NCBI blast nt database
nt_db=/path/to/my/database/ncbi_nt/nt  #NCBI nt blast database
blastdbcmd -db $nt_db -dbtype nucl -taxidlist viral_taxIDs -outfmt ">%a|kraken:taxid|%T %t#X#%s" | sed 's/#X#/\n/g' > viral.fasta
blastdbcmd -db $nt_db -dbtype nucl -taxidlist plant_taxIDs -outfmt ">%a|kraken:taxid|%T %t#X#%s" | sed 's/#X#/\n/g' > plant.fasta

#4. Add sequences to library
kraken2-build --add-to-library viral.fasta --db $DBNAME
kraken2-build --add-to-library plant.fasta --db $DBNAME

#5. Build the database
kraken2-build --build --threads 16 --db $DBNAME

#6. Clean files
rm plant.fasta
rm viral.fasta
rm *_taxIDs.txt

#the database files (*.k2d) are in the folder /path/to/my/database/kraken_db_reduced. please edit krakenDb value in config.yaml
#krakenDb: /path/to/my/database/kraken_db_reduced
``` 

#### <a name="dbsize"></a>9. What's the best database size for Kraken2?
With NCBI nt data are increasing, building Kraken2 database requires more and more memories. To solve this problem, Kraken2 offers a parameter "--max-db-size" to build the specific size database. If we can build the small database, why we need a large database? To answer this question, we run a simple experiment. We built the Kraken nt databases using different "--max-db-size": 32000000000 (32Gb), 64000000000 (64Gb), 128000000000 (128Gb), 256000000000 (356Gb), and full (around 761Gb). Then we run Kraken2 classification for Dataset_8 (PhytoPipe/test/data) using these different size databases.
<html xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:w="urn:schemas-microsoft-com:office:word"
xmlns:m="http://schemas.microsoft.com/office/2004/12/omml"
xmlns="http://www.w3.org/TR/REC-html40">

<head>

<meta name=ProgId content=Word.Document>
<meta name=Generator content="Microsoft Word 15">
<meta name=Originator content="Microsoft Word 15">
<link rel=File-List
href="file:///C:/Users/XHu/AppData/Local/Temp/23/msohtmlclip1/01/clip_filelist.xml">
<!--[if gte mso 9]><xml>
 <o:OfficeDocumentSettings>
  <o:RelyOnVML/>
  <o:AllowPNG/>
 </o:OfficeDocumentSettings>
</xml><![endif]-->
<link rel=themeData
href="file:///C:/Users/XHu/AppData/Local/Temp/23/msohtmlclip1/01/clip_themedata.thmx">
<link rel=colorSchemeMapping
href="file:///C:/Users/XHu/AppData/Local/Temp/23/msohtmlclip1/01/clip_colorschememapping.xml">
<!--[if gte mso 9]><xml>
 <w:WordDocument>
  <w:View>Normal</w:View>
  <w:Zoom>0</w:Zoom>
  <w:TrackMoves/>
  <w:TrackFormatting/>
  <w:PunctuationKerning/>
  <w:ValidateAgainstSchemas/>
  <w:SaveIfXMLInvalid>false</w:SaveIfXMLInvalid>
  <w:IgnoreMixedContent>false</w:IgnoreMixedContent>
  <w:AlwaysShowPlaceholderText>false</w:AlwaysShowPlaceholderText>
  <w:DoNotPromoteQF/>
  <w:LidThemeOther>EN-US</w:LidThemeOther>
  <w:LidThemeAsian>ZH-CN</w:LidThemeAsian>
  <w:LidThemeComplexScript>X-NONE</w:LidThemeComplexScript>
  <w:Compatibility>
   <w:BreakWrappedTables/>
   <w:SnapToGridInCell/>
   <w:WrapTextWithPunct/>
   <w:UseAsianBreakRules/>
   <w:DontGrowAutofit/>
   <w:SplitPgBreakAndParaMark/>
   <w:EnableOpenTypeKerning/>
   <w:DontFlipMirrorIndents/>
   <w:OverrideTableStyleHps/>
   <w:UseFELayout/>
  </w:Compatibility>
  <m:mathPr>
   <m:mathFont m:val="Cambria Math"/>
   <m:brkBin m:val="before"/>
   <m:brkBinSub m:val="&#45;-"/>
   <m:smallFrac m:val="off"/>
   <m:dispDef/>
   <m:lMargin m:val="0"/>
   <m:rMargin m:val="0"/>
   <m:defJc m:val="centerGroup"/>
   <m:wrapIndent m:val="1440"/>
   <m:intLim m:val="subSup"/>
   <m:naryLim m:val="undOvr"/>
  </m:mathPr></w:WordDocument>
</xml><![endif]--><!--[if gte mso 9]><xml>
 <w:LatentStyles DefLockedState="false" DefUnhideWhenUsed="false"
  DefSemiHidden="false" DefQFormat="false" DefPriority="99"
  LatentStyleCount="376">
  <w:LsdException Locked="false" Priority="0" QFormat="true" Name="Normal"/>
  <w:LsdException Locked="false" Priority="9" QFormat="true" Name="heading 1"/>
  <w:LsdException Locked="false" Priority="9" SemiHidden="true"
   UnhideWhenUsed="true" QFormat="true" Name="heading 2"/>
  <w:LsdException Locked="false" Priority="9" SemiHidden="true"
   UnhideWhenUsed="true" QFormat="true" Name="heading 3"/>
  <w:LsdException Locked="false" Priority="9" SemiHidden="true"
   UnhideWhenUsed="true" QFormat="true" Name="heading 4"/>
  <w:LsdException Locked="false" Priority="9" SemiHidden="true"
   UnhideWhenUsed="true" QFormat="true" Name="heading 5"/>
  <w:LsdException Locked="false" Priority="9" SemiHidden="true"
   UnhideWhenUsed="true" QFormat="true" Name="heading 6"/>
  <w:LsdException Locked="false" Priority="9" SemiHidden="true"
   UnhideWhenUsed="true" QFormat="true" Name="heading 7"/>
  <w:LsdException Locked="false" Priority="9" SemiHidden="true"
   UnhideWhenUsed="true" QFormat="true" Name="heading 8"/>
  <w:LsdException Locked="false" Priority="9" SemiHidden="true"
   UnhideWhenUsed="true" QFormat="true" Name="heading 9"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="index 1"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="index 2"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="index 3"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="index 4"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="index 5"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="index 6"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="index 7"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="index 8"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="index 9"/>
  <w:LsdException Locked="false" Priority="39" SemiHidden="true"
   UnhideWhenUsed="true" Name="toc 1"/>
  <w:LsdException Locked="false" Priority="39" SemiHidden="true"
   UnhideWhenUsed="true" Name="toc 2"/>
  <w:LsdException Locked="false" Priority="39" SemiHidden="true"
   UnhideWhenUsed="true" Name="toc 3"/>
  <w:LsdException Locked="false" Priority="39" SemiHidden="true"
   UnhideWhenUsed="true" Name="toc 4"/>
  <w:LsdException Locked="false" Priority="39" SemiHidden="true"
   UnhideWhenUsed="true" Name="toc 5"/>
  <w:LsdException Locked="false" Priority="39" SemiHidden="true"
   UnhideWhenUsed="true" Name="toc 6"/>
  <w:LsdException Locked="false" Priority="39" SemiHidden="true"
   UnhideWhenUsed="true" Name="toc 7"/>
  <w:LsdException Locked="false" Priority="39" SemiHidden="true"
   UnhideWhenUsed="true" Name="toc 8"/>
  <w:LsdException Locked="false" Priority="39" SemiHidden="true"
   UnhideWhenUsed="true" Name="toc 9"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Normal Indent"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="footnote text"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="annotation text"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="header"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="footer"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="index heading"/>
  <w:LsdException Locked="false" Priority="35" SemiHidden="true"
   UnhideWhenUsed="true" QFormat="true" Name="caption"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="table of figures"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="envelope address"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="envelope return"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="footnote reference"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="annotation reference"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="line number"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="page number"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="endnote reference"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="endnote text"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="table of authorities"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="macro"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="toa heading"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="List"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="List Bullet"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="List Number"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="List 2"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="List 3"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="List 4"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="List 5"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="List Bullet 2"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="List Bullet 3"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="List Bullet 4"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="List Bullet 5"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="List Number 2"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="List Number 3"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="List Number 4"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="List Number 5"/>
  <w:LsdException Locked="false" Priority="10" QFormat="true" Name="Title"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Closing"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Signature"/>
  <w:LsdException Locked="false" Priority="1" SemiHidden="true"
   UnhideWhenUsed="true" Name="Default Paragraph Font"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Body Text"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Body Text Indent"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="List Continue"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="List Continue 2"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="List Continue 3"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="List Continue 4"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="List Continue 5"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Message Header"/>
  <w:LsdException Locked="false" Priority="11" QFormat="true" Name="Subtitle"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Salutation"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Date"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Body Text First Indent"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Body Text First Indent 2"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Note Heading"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Body Text 2"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Body Text 3"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Body Text Indent 2"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Body Text Indent 3"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Block Text"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Hyperlink"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="FollowedHyperlink"/>
  <w:LsdException Locked="false" Priority="22" QFormat="true" Name="Strong"/>
  <w:LsdException Locked="false" Priority="20" QFormat="true" Name="Emphasis"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Document Map"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Plain Text"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="E-mail Signature"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="HTML Top of Form"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="HTML Bottom of Form"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Normal (Web)"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="HTML Acronym"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="HTML Address"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="HTML Cite"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="HTML Code"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="HTML Definition"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="HTML Keyboard"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="HTML Preformatted"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="HTML Sample"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="HTML Typewriter"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="HTML Variable"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Normal Table"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="annotation subject"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="No List"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Outline List 1"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Outline List 2"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Outline List 3"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Simple 1"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Simple 2"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Simple 3"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Classic 1"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Classic 2"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Classic 3"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Classic 4"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Colorful 1"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Colorful 2"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Colorful 3"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Columns 1"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Columns 2"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Columns 3"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Columns 4"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Columns 5"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Grid 1"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Grid 2"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Grid 3"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Grid 4"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Grid 5"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Grid 6"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Grid 7"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Grid 8"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table List 1"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table List 2"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table List 3"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table List 4"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table List 5"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table List 6"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table List 7"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table List 8"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table 3D effects 1"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table 3D effects 2"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table 3D effects 3"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Contemporary"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Elegant"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Professional"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Subtle 1"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Subtle 2"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Web 1"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Web 2"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Web 3"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Balloon Text"/>
  <w:LsdException Locked="false" Priority="39" Name="Table Grid"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Theme"/>
  <w:LsdException Locked="false" SemiHidden="true" Name="Placeholder Text"/>
  <w:LsdException Locked="false" Priority="1" QFormat="true" Name="No Spacing"/>
  <w:LsdException Locked="false" Priority="60" Name="Light Shading"/>
  <w:LsdException Locked="false" Priority="61" Name="Light List"/>
  <w:LsdException Locked="false" Priority="62" Name="Light Grid"/>
  <w:LsdException Locked="false" Priority="63" Name="Medium Shading 1"/>
  <w:LsdException Locked="false" Priority="64" Name="Medium Shading 2"/>
  <w:LsdException Locked="false" Priority="65" Name="Medium List 1"/>
  <w:LsdException Locked="false" Priority="66" Name="Medium List 2"/>
  <w:LsdException Locked="false" Priority="67" Name="Medium Grid 1"/>
  <w:LsdException Locked="false" Priority="68" Name="Medium Grid 2"/>
  <w:LsdException Locked="false" Priority="69" Name="Medium Grid 3"/>
  <w:LsdException Locked="false" Priority="70" Name="Dark List"/>
  <w:LsdException Locked="false" Priority="71" Name="Colorful Shading"/>
  <w:LsdException Locked="false" Priority="72" Name="Colorful List"/>
  <w:LsdException Locked="false" Priority="73" Name="Colorful Grid"/>
  <w:LsdException Locked="false" Priority="60" Name="Light Shading Accent 1"/>
  <w:LsdException Locked="false" Priority="61" Name="Light List Accent 1"/>
  <w:LsdException Locked="false" Priority="62" Name="Light Grid Accent 1"/>
  <w:LsdException Locked="false" Priority="63" Name="Medium Shading 1 Accent 1"/>
  <w:LsdException Locked="false" Priority="64" Name="Medium Shading 2 Accent 1"/>
  <w:LsdException Locked="false" Priority="65" Name="Medium List 1 Accent 1"/>
  <w:LsdException Locked="false" SemiHidden="true" Name="Revision"/>
  <w:LsdException Locked="false" Priority="34" QFormat="true"
   Name="List Paragraph"/>
  <w:LsdException Locked="false" Priority="29" QFormat="true" Name="Quote"/>
  <w:LsdException Locked="false" Priority="30" QFormat="true"
   Name="Intense Quote"/>
  <w:LsdException Locked="false" Priority="66" Name="Medium List 2 Accent 1"/>
  <w:LsdException Locked="false" Priority="67" Name="Medium Grid 1 Accent 1"/>
  <w:LsdException Locked="false" Priority="68" Name="Medium Grid 2 Accent 1"/>
  <w:LsdException Locked="false" Priority="69" Name="Medium Grid 3 Accent 1"/>
  <w:LsdException Locked="false" Priority="70" Name="Dark List Accent 1"/>
  <w:LsdException Locked="false" Priority="71" Name="Colorful Shading Accent 1"/>
  <w:LsdException Locked="false" Priority="72" Name="Colorful List Accent 1"/>
  <w:LsdException Locked="false" Priority="73" Name="Colorful Grid Accent 1"/>
  <w:LsdException Locked="false" Priority="60" Name="Light Shading Accent 2"/>
  <w:LsdException Locked="false" Priority="61" Name="Light List Accent 2"/>
  <w:LsdException Locked="false" Priority="62" Name="Light Grid Accent 2"/>
  <w:LsdException Locked="false" Priority="63" Name="Medium Shading 1 Accent 2"/>
  <w:LsdException Locked="false" Priority="64" Name="Medium Shading 2 Accent 2"/>
  <w:LsdException Locked="false" Priority="65" Name="Medium List 1 Accent 2"/>
  <w:LsdException Locked="false" Priority="66" Name="Medium List 2 Accent 2"/>
  <w:LsdException Locked="false" Priority="67" Name="Medium Grid 1 Accent 2"/>
  <w:LsdException Locked="false" Priority="68" Name="Medium Grid 2 Accent 2"/>
  <w:LsdException Locked="false" Priority="69" Name="Medium Grid 3 Accent 2"/>
  <w:LsdException Locked="false" Priority="70" Name="Dark List Accent 2"/>
  <w:LsdException Locked="false" Priority="71" Name="Colorful Shading Accent 2"/>
  <w:LsdException Locked="false" Priority="72" Name="Colorful List Accent 2"/>
  <w:LsdException Locked="false" Priority="73" Name="Colorful Grid Accent 2"/>
  <w:LsdException Locked="false" Priority="60" Name="Light Shading Accent 3"/>
  <w:LsdException Locked="false" Priority="61" Name="Light List Accent 3"/>
  <w:LsdException Locked="false" Priority="62" Name="Light Grid Accent 3"/>
  <w:LsdException Locked="false" Priority="63" Name="Medium Shading 1 Accent 3"/>
  <w:LsdException Locked="false" Priority="64" Name="Medium Shading 2 Accent 3"/>
  <w:LsdException Locked="false" Priority="65" Name="Medium List 1 Accent 3"/>
  <w:LsdException Locked="false" Priority="66" Name="Medium List 2 Accent 3"/>
  <w:LsdException Locked="false" Priority="67" Name="Medium Grid 1 Accent 3"/>
  <w:LsdException Locked="false" Priority="68" Name="Medium Grid 2 Accent 3"/>
  <w:LsdException Locked="false" Priority="69" Name="Medium Grid 3 Accent 3"/>
  <w:LsdException Locked="false" Priority="70" Name="Dark List Accent 3"/>
  <w:LsdException Locked="false" Priority="71" Name="Colorful Shading Accent 3"/>
  <w:LsdException Locked="false" Priority="72" Name="Colorful List Accent 3"/>
  <w:LsdException Locked="false" Priority="73" Name="Colorful Grid Accent 3"/>
  <w:LsdException Locked="false" Priority="60" Name="Light Shading Accent 4"/>
  <w:LsdException Locked="false" Priority="61" Name="Light List Accent 4"/>
  <w:LsdException Locked="false" Priority="62" Name="Light Grid Accent 4"/>
  <w:LsdException Locked="false" Priority="63" Name="Medium Shading 1 Accent 4"/>
  <w:LsdException Locked="false" Priority="64" Name="Medium Shading 2 Accent 4"/>
  <w:LsdException Locked="false" Priority="65" Name="Medium List 1 Accent 4"/>
  <w:LsdException Locked="false" Priority="66" Name="Medium List 2 Accent 4"/>
  <w:LsdException Locked="false" Priority="67" Name="Medium Grid 1 Accent 4"/>
  <w:LsdException Locked="false" Priority="68" Name="Medium Grid 2 Accent 4"/>
  <w:LsdException Locked="false" Priority="69" Name="Medium Grid 3 Accent 4"/>
  <w:LsdException Locked="false" Priority="70" Name="Dark List Accent 4"/>
  <w:LsdException Locked="false" Priority="71" Name="Colorful Shading Accent 4"/>
  <w:LsdException Locked="false" Priority="72" Name="Colorful List Accent 4"/>
  <w:LsdException Locked="false" Priority="73" Name="Colorful Grid Accent 4"/>
  <w:LsdException Locked="false" Priority="60" Name="Light Shading Accent 5"/>
  <w:LsdException Locked="false" Priority="61" Name="Light List Accent 5"/>
  <w:LsdException Locked="false" Priority="62" Name="Light Grid Accent 5"/>
  <w:LsdException Locked="false" Priority="63" Name="Medium Shading 1 Accent 5"/>
  <w:LsdException Locked="false" Priority="64" Name="Medium Shading 2 Accent 5"/>
  <w:LsdException Locked="false" Priority="65" Name="Medium List 1 Accent 5"/>
  <w:LsdException Locked="false" Priority="66" Name="Medium List 2 Accent 5"/>
  <w:LsdException Locked="false" Priority="67" Name="Medium Grid 1 Accent 5"/>
  <w:LsdException Locked="false" Priority="68" Name="Medium Grid 2 Accent 5"/>
  <w:LsdException Locked="false" Priority="69" Name="Medium Grid 3 Accent 5"/>
  <w:LsdException Locked="false" Priority="70" Name="Dark List Accent 5"/>
  <w:LsdException Locked="false" Priority="71" Name="Colorful Shading Accent 5"/>
  <w:LsdException Locked="false" Priority="72" Name="Colorful List Accent 5"/>
  <w:LsdException Locked="false" Priority="73" Name="Colorful Grid Accent 5"/>
  <w:LsdException Locked="false" Priority="60" Name="Light Shading Accent 6"/>
  <w:LsdException Locked="false" Priority="61" Name="Light List Accent 6"/>
  <w:LsdException Locked="false" Priority="62" Name="Light Grid Accent 6"/>
  <w:LsdException Locked="false" Priority="63" Name="Medium Shading 1 Accent 6"/>
  <w:LsdException Locked="false" Priority="64" Name="Medium Shading 2 Accent 6"/>
  <w:LsdException Locked="false" Priority="65" Name="Medium List 1 Accent 6"/>
  <w:LsdException Locked="false" Priority="66" Name="Medium List 2 Accent 6"/>
  <w:LsdException Locked="false" Priority="67" Name="Medium Grid 1 Accent 6"/>
  <w:LsdException Locked="false" Priority="68" Name="Medium Grid 2 Accent 6"/>
  <w:LsdException Locked="false" Priority="69" Name="Medium Grid 3 Accent 6"/>
  <w:LsdException Locked="false" Priority="70" Name="Dark List Accent 6"/>
  <w:LsdException Locked="false" Priority="71" Name="Colorful Shading Accent 6"/>
  <w:LsdException Locked="false" Priority="72" Name="Colorful List Accent 6"/>
  <w:LsdException Locked="false" Priority="73" Name="Colorful Grid Accent 6"/>
  <w:LsdException Locked="false" Priority="19" QFormat="true"
   Name="Subtle Emphasis"/>
  <w:LsdException Locked="false" Priority="21" QFormat="true"
   Name="Intense Emphasis"/>
  <w:LsdException Locked="false" Priority="31" QFormat="true"
   Name="Subtle Reference"/>
  <w:LsdException Locked="false" Priority="32" QFormat="true"
   Name="Intense Reference"/>
  <w:LsdException Locked="false" Priority="33" QFormat="true" Name="Book Title"/>
  <w:LsdException Locked="false" Priority="37" SemiHidden="true"
   UnhideWhenUsed="true" Name="Bibliography"/>
  <w:LsdException Locked="false" Priority="39" SemiHidden="true"
   UnhideWhenUsed="true" QFormat="true" Name="TOC Heading"/>
  <w:LsdException Locked="false" Priority="41" Name="Plain Table 1"/>
  <w:LsdException Locked="false" Priority="42" Name="Plain Table 2"/>
  <w:LsdException Locked="false" Priority="43" Name="Plain Table 3"/>
  <w:LsdException Locked="false" Priority="44" Name="Plain Table 4"/>
  <w:LsdException Locked="false" Priority="45" Name="Plain Table 5"/>
  <w:LsdException Locked="false" Priority="40" Name="Grid Table Light"/>
  <w:LsdException Locked="false" Priority="46" Name="Grid Table 1 Light"/>
  <w:LsdException Locked="false" Priority="47" Name="Grid Table 2"/>
  <w:LsdException Locked="false" Priority="48" Name="Grid Table 3"/>
  <w:LsdException Locked="false" Priority="49" Name="Grid Table 4"/>
  <w:LsdException Locked="false" Priority="50" Name="Grid Table 5 Dark"/>
  <w:LsdException Locked="false" Priority="51" Name="Grid Table 6 Colorful"/>
  <w:LsdException Locked="false" Priority="52" Name="Grid Table 7 Colorful"/>
  <w:LsdException Locked="false" Priority="46"
   Name="Grid Table 1 Light Accent 1"/>
  <w:LsdException Locked="false" Priority="47" Name="Grid Table 2 Accent 1"/>
  <w:LsdException Locked="false" Priority="48" Name="Grid Table 3 Accent 1"/>
  <w:LsdException Locked="false" Priority="49" Name="Grid Table 4 Accent 1"/>
  <w:LsdException Locked="false" Priority="50" Name="Grid Table 5 Dark Accent 1"/>
  <w:LsdException Locked="false" Priority="51"
   Name="Grid Table 6 Colorful Accent 1"/>
  <w:LsdException Locked="false" Priority="52"
   Name="Grid Table 7 Colorful Accent 1"/>
  <w:LsdException Locked="false" Priority="46"
   Name="Grid Table 1 Light Accent 2"/>
  <w:LsdException Locked="false" Priority="47" Name="Grid Table 2 Accent 2"/>
  <w:LsdException Locked="false" Priority="48" Name="Grid Table 3 Accent 2"/>
  <w:LsdException Locked="false" Priority="49" Name="Grid Table 4 Accent 2"/>
  <w:LsdException Locked="false" Priority="50" Name="Grid Table 5 Dark Accent 2"/>
  <w:LsdException Locked="false" Priority="51"
   Name="Grid Table 6 Colorful Accent 2"/>
  <w:LsdException Locked="false" Priority="52"
   Name="Grid Table 7 Colorful Accent 2"/>
  <w:LsdException Locked="false" Priority="46"
   Name="Grid Table 1 Light Accent 3"/>
  <w:LsdException Locked="false" Priority="47" Name="Grid Table 2 Accent 3"/>
  <w:LsdException Locked="false" Priority="48" Name="Grid Table 3 Accent 3"/>
  <w:LsdException Locked="false" Priority="49" Name="Grid Table 4 Accent 3"/>
  <w:LsdException Locked="false" Priority="50" Name="Grid Table 5 Dark Accent 3"/>
  <w:LsdException Locked="false" Priority="51"
   Name="Grid Table 6 Colorful Accent 3"/>
  <w:LsdException Locked="false" Priority="52"
   Name="Grid Table 7 Colorful Accent 3"/>
  <w:LsdException Locked="false" Priority="46"
   Name="Grid Table 1 Light Accent 4"/>
  <w:LsdException Locked="false" Priority="47" Name="Grid Table 2 Accent 4"/>
  <w:LsdException Locked="false" Priority="48" Name="Grid Table 3 Accent 4"/>
  <w:LsdException Locked="false" Priority="49" Name="Grid Table 4 Accent 4"/>
  <w:LsdException Locked="false" Priority="50" Name="Grid Table 5 Dark Accent 4"/>
  <w:LsdException Locked="false" Priority="51"
   Name="Grid Table 6 Colorful Accent 4"/>
  <w:LsdException Locked="false" Priority="52"
   Name="Grid Table 7 Colorful Accent 4"/>
  <w:LsdException Locked="false" Priority="46"
   Name="Grid Table 1 Light Accent 5"/>
  <w:LsdException Locked="false" Priority="47" Name="Grid Table 2 Accent 5"/>
  <w:LsdException Locked="false" Priority="48" Name="Grid Table 3 Accent 5"/>
  <w:LsdException Locked="false" Priority="49" Name="Grid Table 4 Accent 5"/>
  <w:LsdException Locked="false" Priority="50" Name="Grid Table 5 Dark Accent 5"/>
  <w:LsdException Locked="false" Priority="51"
   Name="Grid Table 6 Colorful Accent 5"/>
  <w:LsdException Locked="false" Priority="52"
   Name="Grid Table 7 Colorful Accent 5"/>
  <w:LsdException Locked="false" Priority="46"
   Name="Grid Table 1 Light Accent 6"/>
  <w:LsdException Locked="false" Priority="47" Name="Grid Table 2 Accent 6"/>
  <w:LsdException Locked="false" Priority="48" Name="Grid Table 3 Accent 6"/>
  <w:LsdException Locked="false" Priority="49" Name="Grid Table 4 Accent 6"/>
  <w:LsdException Locked="false" Priority="50" Name="Grid Table 5 Dark Accent 6"/>
  <w:LsdException Locked="false" Priority="51"
   Name="Grid Table 6 Colorful Accent 6"/>
  <w:LsdException Locked="false" Priority="52"
   Name="Grid Table 7 Colorful Accent 6"/>
  <w:LsdException Locked="false" Priority="46" Name="List Table 1 Light"/>
  <w:LsdException Locked="false" Priority="47" Name="List Table 2"/>
  <w:LsdException Locked="false" Priority="48" Name="List Table 3"/>
  <w:LsdException Locked="false" Priority="49" Name="List Table 4"/>
  <w:LsdException Locked="false" Priority="50" Name="List Table 5 Dark"/>
  <w:LsdException Locked="false" Priority="51" Name="List Table 6 Colorful"/>
  <w:LsdException Locked="false" Priority="52" Name="List Table 7 Colorful"/>
  <w:LsdException Locked="false" Priority="46"
   Name="List Table 1 Light Accent 1"/>
  <w:LsdException Locked="false" Priority="47" Name="List Table 2 Accent 1"/>
  <w:LsdException Locked="false" Priority="48" Name="List Table 3 Accent 1"/>
  <w:LsdException Locked="false" Priority="49" Name="List Table 4 Accent 1"/>
  <w:LsdException Locked="false" Priority="50" Name="List Table 5 Dark Accent 1"/>
  <w:LsdException Locked="false" Priority="51"
   Name="List Table 6 Colorful Accent 1"/>
  <w:LsdException Locked="false" Priority="52"
   Name="List Table 7 Colorful Accent 1"/>
  <w:LsdException Locked="false" Priority="46"
   Name="List Table 1 Light Accent 2"/>
  <w:LsdException Locked="false" Priority="47" Name="List Table 2 Accent 2"/>
  <w:LsdException Locked="false" Priority="48" Name="List Table 3 Accent 2"/>
  <w:LsdException Locked="false" Priority="49" Name="List Table 4 Accent 2"/>
  <w:LsdException Locked="false" Priority="50" Name="List Table 5 Dark Accent 2"/>
  <w:LsdException Locked="false" Priority="51"
   Name="List Table 6 Colorful Accent 2"/>
  <w:LsdException Locked="false" Priority="52"
   Name="List Table 7 Colorful Accent 2"/>
  <w:LsdException Locked="false" Priority="46"
   Name="List Table 1 Light Accent 3"/>
  <w:LsdException Locked="false" Priority="47" Name="List Table 2 Accent 3"/>
  <w:LsdException Locked="false" Priority="48" Name="List Table 3 Accent 3"/>
  <w:LsdException Locked="false" Priority="49" Name="List Table 4 Accent 3"/>
  <w:LsdException Locked="false" Priority="50" Name="List Table 5 Dark Accent 3"/>
  <w:LsdException Locked="false" Priority="51"
   Name="List Table 6 Colorful Accent 3"/>
  <w:LsdException Locked="false" Priority="52"
   Name="List Table 7 Colorful Accent 3"/>
  <w:LsdException Locked="false" Priority="46"
   Name="List Table 1 Light Accent 4"/>
  <w:LsdException Locked="false" Priority="47" Name="List Table 2 Accent 4"/>
  <w:LsdException Locked="false" Priority="48" Name="List Table 3 Accent 4"/>
  <w:LsdException Locked="false" Priority="49" Name="List Table 4 Accent 4"/>
  <w:LsdException Locked="false" Priority="50" Name="List Table 5 Dark Accent 4"/>
  <w:LsdException Locked="false" Priority="51"
   Name="List Table 6 Colorful Accent 4"/>
  <w:LsdException Locked="false" Priority="52"
   Name="List Table 7 Colorful Accent 4"/>
  <w:LsdException Locked="false" Priority="46"
   Name="List Table 1 Light Accent 5"/>
  <w:LsdException Locked="false" Priority="47" Name="List Table 2 Accent 5"/>
  <w:LsdException Locked="false" Priority="48" Name="List Table 3 Accent 5"/>
  <w:LsdException Locked="false" Priority="49" Name="List Table 4 Accent 5"/>
  <w:LsdException Locked="false" Priority="50" Name="List Table 5 Dark Accent 5"/>
  <w:LsdException Locked="false" Priority="51"
   Name="List Table 6 Colorful Accent 5"/>
  <w:LsdException Locked="false" Priority="52"
   Name="List Table 7 Colorful Accent 5"/>
  <w:LsdException Locked="false" Priority="46"
   Name="List Table 1 Light Accent 6"/>
  <w:LsdException Locked="false" Priority="47" Name="List Table 2 Accent 6"/>
  <w:LsdException Locked="false" Priority="48" Name="List Table 3 Accent 6"/>
  <w:LsdException Locked="false" Priority="49" Name="List Table 4 Accent 6"/>
  <w:LsdException Locked="false" Priority="50" Name="List Table 5 Dark Accent 6"/>
  <w:LsdException Locked="false" Priority="51"
   Name="List Table 6 Colorful Accent 6"/>
  <w:LsdException Locked="false" Priority="52"
   Name="List Table 7 Colorful Accent 6"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Mention"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Smart Hyperlink"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Hashtag"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Unresolved Mention"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Smart Link"/>
 </w:LatentStyles>
</xml><![endif]-->
<style>
<!--
 /* Font Definitions */
 @font-face
	{font-family:"Cambria Math";
	panose-1:2 4 5 3 5 4 6 3 2 4;
	mso-font-charset:0;
	mso-generic-font-family:roman;
	mso-font-pitch:variable;
	mso-font-signature:-536869121 1107305727 33554432 0 415 0;}
@font-face
	{font-family:Calibri;
	panose-1:2 15 5 2 2 2 4 3 2 4;
	mso-font-charset:0;
	mso-generic-font-family:swiss;
	mso-font-pitch:variable;
	mso-font-signature:-469750017 -1073732485 9 0 511 0;}
@font-face
	{font-family:Menlo;
	mso-font-alt:DokChampa;
	mso-font-charset:0;
	mso-generic-font-family:modern;
	mso-font-pitch:fixed;
	mso-font-signature:-436198657 -771687941 33554472 0 479 0;}
 /* Style Definitions */
 p.MsoNormal, li.MsoNormal, div.MsoNormal
	{mso-style-unhide:no;
	mso-style-qformat:yes;
	mso-style-parent:"";
	margin:0in;
	mso-pagination:widow-orphan;
	font-size:12.0pt;
	font-family:"Times New Roman",serif;
	mso-fareast-font-family:"Times New Roman";
	mso-fareast-language:EN-US;}
.MsoChpDefault
	{mso-style-type:export-only;
	mso-default-props:yes;
	font-size:12.0pt;
	mso-ansi-font-size:12.0pt;
	mso-bidi-font-size:12.0pt;
	font-family:"Calibri",sans-serif;
	mso-ascii-font-family:Calibri;
	mso-ascii-theme-font:minor-latin;
	mso-fareast-font-family:SimSun;
	mso-fareast-theme-font:minor-fareast;
	mso-hansi-font-family:Calibri;
	mso-hansi-theme-font:minor-latin;
	mso-bidi-font-family:"Times New Roman";
	mso-bidi-theme-font:minor-bidi;}
@page WordSection1
	{size:8.5in 11.0in;
	margin:1.0in 1.0in 1.0in 1.0in;
	mso-header-margin:.5in;
	mso-footer-margin:.5in;
	mso-paper-source:0;}
div.WordSection1
	{page:WordSection1;}
-->
</style>
<!--[if gte mso 10]>
<style>
 /* Style Definitions */
 table.MsoNormalTable
	{mso-style-name:"Table Normal";
	mso-tstyle-rowband-size:0;
	mso-tstyle-colband-size:0;
	mso-style-noshow:yes;
	mso-style-priority:99;
	mso-style-parent:"";
	mso-padding-alt:0in 5.4pt 0in 5.4pt;
	mso-para-margin:0in;
	mso-pagination:widow-orphan;
	font-size:12.0pt;
	font-family:"Calibri",sans-serif;
	mso-ascii-font-family:Calibri;
	mso-ascii-theme-font:minor-latin;
	mso-hansi-font-family:Calibri;
	mso-hansi-theme-font:minor-latin;
	mso-bidi-font-family:"Times New Roman";
	mso-bidi-theme-font:minor-bidi;}
</style>
<![endif]-->
</head>

<body lang=EN-US style='tab-interval:.5in;word-wrap:break-word'>
<!--StartFragment-->



Database   size (Gb) | Running   time | sequences classified | sequences unclassified | PFBV   sequence | CqMV1 sequence
-- | -- | -- | -- | -- | --
32 | 3m37.490s | 60386 (92.65%) | 4791 (7.35%) | 32027 | 152
64 | 7m28.414s | 64173 (98.46%) | 1004 (1.54%) | 33524 | 163
128 | 9m11.634s | 64810 (99.44%) | 367(0.56%) | 33889 | 163
256 | 23m9.780s | 65005 (99.74%) | 172 (0.26%) | 33948 | 163
761 | 79m52.879s | 65115 (99.90%) | 62 (0.10%) | 33982 | 163



<!--EndFragment-->
</body>

</html>

 
