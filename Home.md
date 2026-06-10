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

>=300 GB RAM (Kraken2 and Kaiju require large memory to handle bacteria, fungi, and viruses). 
If your computer has a small memory, like 64Gb or 128Gb, You can build small k-mer databases (<64Gb) 
using the kraken2 parameter --max-db-size and limiting Kaiju to the NCBI viral RefSeq database by the parameter -s virus. 
Or you can skip read classifications, just run 'Snakefile_runAnnotation'.
 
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
mamba env create -f /path/to/PhytoPipe/environment.yml python=3.8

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

#Install Kraken2.1.5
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
* Python >=3.8 is required for PhytoPipe (Spades v4.1.0 requirement). Python packages can be installed using pip
```shell
pip install biopython==1.81
pip install pandas==1.3.5
pip install pysam==0.2.0
pip install matplotlib==3.5.2
pip install Cython==3.0.5
```

* JAVA is required for some programs. If errors occur when using [open-jdk](https://openjdk.org/), please install [Oracle Java](https://www.oracle.com/java/technologies/javase-downloads.html) instead. Openjdk 11.0.13 is tested on Ubuntu.


* [Snakemake](https://snakemake.readthedocs.io/en/stable/)
 is a text-based workflow system. It is a tool to create reproducible and scalable data analyses. 
You can install snakemake (v7.18.0) through its [Github page](https://github.com/snakemake/snakemake) or pip. 
```shell
pip install snakemake==7.18
pip install setuptools>=61 
pip install versioneer[toml]
pip install pulp==2.7.0  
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
wget https://downloads.sourceforge.net/project/bbmap/BBMap_39.19.tar.gz
tar -xvzf BBMap_39.19.tar.gz
#link files to a bin folder in $PATH
ln -s /path/to/software/bbmap/*.sh ~/bin
```

* [Trimmomatic](http://www.usadellab.org/cms/?page=trimmomatic)
 is a flexible read trimming tool for Illumina NGS data.
```shell
cd /path/to/software
wget https://github.com/usadellab/Trimmomatic/files/5854859/Trimmomatic-0.39.zip
unzip Trimmomatic-0.39.zip
#trimmomatic is located in /path/to/software/Trimmomatic-0.39. This path should be used in the config.yaml file.
```

* [FastQC](https://www.bioinformatics.babraham.ac.uk/projects/fastqc/)
 is a quality control tool for high throughput sequence data.
```shell
cd /path/to/software
wget https://www.bioinformatics.babraham.ac.uk/projects/fastqc/fastqc_v0.12.1.zip
unzip fastqc_v0.12.1.zip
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

#or use pip
pip install quast==5.2
```

* [Multiqc](https://multiqc.info/)
 is a modular tool to aggregate results from bioinformatics analyses across many samples into a single report.
```shell
pip install multiqc==1.12
```

#### Assembly tools

* [SPAdes](https://github.com/ablab/spades)
  (St. Petersburg genome assembler) is an assembly toolkit for bacterial (both single-cell MDA and standard isolates), fungal and other small genomes.
```shell
cd /path/to/software
wget https://github.com/ablab/spades/releases/download/v4.1.0/SPAdes-4.1.0-Linux.tar.gz
tar -xzf SPAdes-4.1.0-Linux.tar.gz
ln -s /path/to/software/SPAdes-4.1.0-Linux/bin/spades.py ~/bin/spades.py
```

* [Trinity](https://github.com/trinityrnaseq/trinityrnaseq/wiki)
 assembles transcript sequences from Illumina RNA-Seq data.

To install Trinity required [jellyfish](https://github.com/gmarcais/Jellyfish)
```shell
cd /path/to/software
wget https://github.com/gmarcais/Jellyfish/releases/download/v2.3.1/jellyfish-2.3.1.tar.gz
tar -zxvf jellyfish-2.3.1.tar.gz
cd jellyfish-2.3.1
./configure –prefix=/path/to/software/Jellyfish2.3.1
make
make install
cd ..
rm -rf jellyfish-2.3.1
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
#install perl module DB_file
sudo apt-get install libdb-dev
sudo cpanm install DB_File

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
**Please do not install v2.1.4. It outputs incorrectly formatted unclassified sequences.**
```shell
cd /path/to/software
wget https://github.com/DerrickWood/kraken2/archive/refs/tags/v2.1.5.tar.gz
tar -xvzf v2.1.5.tar.gz
cd kraken2-2.1.5
./install_kraken2.sh /path/to/software/kraken2.1.5
ln -s /path/to/software/kraken2.1.5/kraken2* ~/bin/
cd ..
rm -rf kraken2-2.1.5
```

* [Kaiju](http://kaiju.binf.ku.dk/)
 is a program for the taxonomic classification of high-throughput sequencing reads. Reads are directly assigned to taxa using the NCBI taxonomy and a reference database of protein sequences from microbial and viral genomes.

```shell
cd /path/to/software
wget https://github.com/bioinformatics-centre/kaiju/archive/refs/tags/v1.10.1.tar.gz
tar -xvzf v1.10.1.tar.gz
cd kaiju-1.10.1/src
make
cd ../..
ln -s /path/to/software/kaiju-1.10.1/bin/* ~/bin
rm -rf v1.10.1.tar.gz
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
wget https://ftp.ncbi.nlm.nih.gov/blast/executables/blast+/LATEST/ncbi-blast-2.16.0+-x64-linux.tar.gz
tar -xvzf ncbi-blast-2.16.0+-x64-linux.tar.gz
ln -s /path/to/software/ncbi-blast-2.16.0+/bin/* ~/bin/.
```

* [DIAMOND](https://github.com/bbuchfink/diamond)
 is a fast and sensitive protein sequence aligner.

```shell
cd /path/to/software
wget https://github.com/bbuchfink/diamond/releases/download/v2.1.11/diamond-linux64.tar.gz
tar -xvzf diamond-linux64.tar.gz
mkdir diamond2.1.11
mv diamond diamond2.1.11/
ln -s /path/to/software/diamond2.1.11/diamond ~/bin/diamond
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
wget https://github.com/BenLangmead/bowtie2/releases/download/v2.5.4/bowtie2-2.5.4-linux-x86_64.zip
unzip bowtie2-2.5.4-linux-x86_64.zip
mv bowtie2-2.5.4-linux-x86_64 bowtie2-2.5.4
ln -s /path/to/software/bowtie2-2.5.4/bowtie2* ~/bin/.
```

* [BCFtools](https://github.com/samtools/bcftools)
 is a set of utilities for variant calling and manipulating VCFs and BCFs.
```shell
cd /path/to/software
wget https://github.com/samtools/bcftools/releases/download/1.21/bcftools-1.21.tar.bz2
tar -xvjf bcftools-1.21.tar.bz2
cd bcftools-1.21
autoheader 
autoconf -Wno-syntax 
./configure --prefix=/path/to/software/bcftools1.21
make 
make install
cd ..
ln -s /path/to/software/bcftools1.21/bin/bcftools ~/bin/bcftools
rm -rf bcftools-1.21
```

* [Samtools](https://github.com/samtools/samtools)
 is a set of utilities for handling SAM, BAM, CRAM.
```shell
cd /path/to/software
wget https://github.com/samtools/samtools/releases/download/1.21/samtools-1.21.tar.bz2
tar -xvjf samtools-1.21.tar.bz2
cd samtools-1.21
autoheader 
autoconf -Wno-syntax 
./configure --prefix=/path/to/software/samtools1.21
make 
make install
cd ..
ln -s /path/to/software/samtools1.21/bin/samtools ~/bin/samtools
rm -rf samtools-1.21
```


#### Other tools
* [Bedtools](https://bedtools.readthedocs.io/en/latest/)
 is a fast, flexible toolset for genome arithmetic.
```shell
cd /path/to/software
mkdir bedtools2
cd bedtools2
wget https://github.com/arq5x/bedtools2/releases/download/v2.31.0/bedtools.static.binary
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
If you meet a memory limitation for Kaiju, we recommend you to directly download the pre-build database nr_euk from [Kaiju server](https://bioinformatics-centre.github.io/kaiju/downloads.html) or build your virus only database (RVDB using kaiju-makedb -s rvdb or the NCBI viral RefSeq database by kaiju-makedb -s viruses).  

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

#or directly downloading nt files, suppose the ending number is 252. Run the following code
for i in `seq 0 9`
do
	echo $i
	wget https://ftp.ncbi.nlm.nih.gov/blast/db/nt.00$i.tar.gz
	wget https://ftp.ncbi.nlm.nih.gov/blast/db/nt.00$i.tar.gz.md5
	md5sum nt.00$i.tar.gz
	md5sum -c nt.00$i.tar.gz.md5
	tar -xvzf nt.00$i.tar.gz
done

for i in `seq 10 99`
do
	echo $i
	wget https://ftp.ncbi.nlm.nih.gov/blast/db/nt.0$i.tar.gz
	wget https://ftp.ncbi.nlm.nih.gov/blast/db/nt.0$i.tar.gz.md5
	md5sum nt.0$i.tar.gz
	md5sum -c nt.0$i.tar.gz.md5
	tar -xvzf nt.0$i.tar.gz
done

for i in `seq 100 252`
do
	echo $i
	wget https://ftp.ncbi.nlm.nih.gov/blast/db/nt.$i.tar.gz
	wget https://ftp.ncbi.nlm.nih.gov/blast/db/nt.$i.tar.gz.md5
	md5sum nt.$i.tar.gz
	md5sum -c nt.$i.tar.gz.md5
	tar -xvzf nt.$i.tar.gz
done

#Please use MD5 checksum keys to verify the integrity of your downloaded files. You should have the same values from md5sum and cat.
```

* [NCBI nr data](https://ftp.ncbi.nlm.nih.gov/blast/documents/blastdb.html)
 can be downloaded from NCBI and made into a [diamond](https://github.com/bbuchfink/diamond/wiki) database format.
```shell
cd /path/to/my/database/ncbi
wget ftp://ftp.ncbi.nlm.nih.gov/blast/db/FASTA/nr.gz
diamond makedb --in nr.gz -d nr
```

If you have difficulties to downalod nr.gz file, you can extract the protein sequences from the Blast nr database. 
```shell
mkdir -p /path/to/my/database/ncbi_nr
cd /path/to/my/database/ncbi_nr
update_blastdb.pl --decompress nr

#or directly downloading nr files, suppose the ending number is 118. Run the following code
for i in `seq 0 9`
do
	echo $i
	wget https://ftp.ncbi.nlm.nih.gov/blast/db/nr.00$i.tar.gz
	wget https://ftp.ncbi.nlm.nih.gov/blast/db/nr.00$i.tar.gz.md5
	md5sum nr.00$i.tar.gz
	md5sum -c nr.00$i.tar.gz.md5
	tar -xvzf nr.00$i.tar.gz
done

for i in `seq 10 99`
do
	echo $i
	wget https://ftp.ncbi.nlm.nih.gov/blast/db/nr.0$i.tar.gz
	wget https://ftp.ncbi.nlm.nih.gov/blast/db/nr.0$i.tar.gz.md5
	md5sum nr.0$i.tar.gz
	md5sum -c nr.0$i.tar.gz.md5
	tar -xvzf nr.0$i.tar.gz
done

for i in `seq 100 118`
do
	echo $i
	wget https://ftp.ncbi.nlm.nih.gov/blast/db/nr.$i.tar.gz
	wget https://ftp.ncbi.nlm.nih.gov/blast/db/nr.$i.tar.gz.md5
	md5sum nr.$i.tar.gz
	md5sum -c nr.$i.tar.gz.md5
	tar -xvzf nr.$i.tar.gz
done
#Please use MD5 checksum keys to verify the integrity of your downloaded files. You should have the same values from md5sum and cat.

#after the above downloading steps are done, you can extract the sequences
blastdbcmd -db ./nr -entry all -out nr.fasta

#and make the diamond protein database
diamond makedb --in nr.fasta -d /path/to/my/database/ncbi/nr

```



* [Kraken2 NCBI nt database](https://github.com/DerrickWood/kraken2/wiki/Manual#custom-databases)
 can be built using the following command. 

**While updating kraken_db, please use a different folder, ex. [database_dir]/kraken_db1, in case of a failure. When the new database is built, you can replace the old one.**

**Please use the newest [kraken2 Github version](https://github.com/DerrickWood/kraken2) in case of some errors from old versions.**
```shell
kraken2-build --download-taxonomy --threads 16 --db /path/to/my/database/kraken_db
kraken2-build --download-library nt --db /path/to/my/database/kraken_db
kraken2-build --build --threads 16 --db /path/to/my/database/kraken_db --max-db-size 256000000000
```
**If you have rsync or ftp errors, please try k2 (Kraken2 v2.17.1).**
```shell
k2 --download-taxonomy --threads 16 --db /path/to/my/database/kraken_db
k2 --download-library --library nt --db /path/to/my/database/kraken_db
k2 --build --threads 16 --db /path/to/my/database/kraken_db --max-db-size 256000000000
```
* [Kaiju nr+euk database](http://kaiju.binf.ku.dk/server)
 includes protein sequences from nr: Bacteria, Archaea, Viruses, Fungi and microbial eukaryotes. You can download the pre-built database from the [Kaiju server](https://bioinformatics-centre.github.io/kaiju/downloads.html) or build the newest one by following the below commands.
```shell
DBNAME=/path/to/my/database/kaiju_db
mkdir $DBNAME
cd $DBNAME
nohup /path/to/software/kaiju/bin/kaiju-makedb -t 16 -s nr_euk &
```

NCBI didn't frequently update protein nr sequences on the server (https://ftp.ncbi.nlm.nih.gov/blast/db/FASTA/). You can build Kaiju database using NCBI blast nr database you downloaded before (/path/to/my/database/ncbi_nr). 
```shell
cd $DBNAME
#copy taxonomy files from kraken db
krakendb=/path/to/my/database/kraken_db
cp $krakendb/taxonomy/names.dmp ./
cp $krakendb/taxonomy/nodes.dmp ./

#get interested microbe and virus taxon ids
get_species_taxids.sh -t 2 > bacteria.tids
get_species_taxids.sh -t 10239 > viruses.tids
get_species_taxids.sh -t 4751 > fungi.tids
get_species_taxids.sh -t 4762 > oomycetes.tids
cat fungi.tids bacteria.tids viruses.tids oomycetes.tids > microbial.tids

#taxonomy4blast.sqlite3 is required by Blast (>v2.13), make a softlink from $ncbi_nr to the work directory
ncbi_nr=/path/to/my/database/ncbi_nr
ln -s $ncbi_nr/taxonomy4blast.sqlite3 ./
#extract sequences
blastdbcmd -db $ncbi_nr/nr -dbtype prot -taxidlist $ncbi/microbial.tids -out nr_euk.faa

#Build kaiju database
kaiju-mkbwt -n 16 -a ACDEFGHIKLMNPQRSTVWY -t nodes.dmp nr_euk.faa
kaiju-mkfmi nr_euk.faa

#rename the file
mv nr_euk.faa.fmi kaiju_db_nr_euk.fmi

```

If you're just interested in viruses and your computer memory is small (<128G), you can download the RVDB database from [Kaiju server](https://bioinformatics-centre.github.io/kaiju/downloads.html)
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

wget https://ftp.ncbi.nlm.nih.gov/refseq/release/viral/viral.1.1.genomic.fna.gz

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
The above Eukaryote rRNA database is old. [Silva](https://www.arb-silva.de/) has the newest rRNA database. Please find the version number in the website and download sequences from [Silva download](https://www.arb-silva.de/no_cache/download/archive/current/Exports). Here are some commands
```
cd /path/to/my/database/rRNA
silva_version=138.1 #from Silva website
wget https://www.arb-silva.de/fileadmin/silva_databases/current/Exports/SILVA_${silva_version}_SSURef_NR99_tax_silva.fasta.gz
wget https://www.arb-silva.de/fileadmin/silva_databases/current/Exports/SILVA_${silva_version}_LSURef_NR99_tax_silva.fasta.gz

#get Eukaryote ribosomal RNA 
zcat SILVA_${silva_version}_SSURef_NR99_tax_silva.fasta.gz | grep Eukaryota | sed 's/>//' > silva_SSU.names.txt
zcat SILVA_${silva_version}_LSURef_NR99_tax_silva.fasta.gz | grep Eukaryota | sed 's/>//' > silva_LSU.names.txt

#extract sequences
seqtk subseq SILVA_${silva_version}_SSURef_NR99_tax_silva.fasta.gz silva_SSU.names.txt > silva-euk_SSU.fasta
seqtk subseq SILVA_${silva_version}_LSURef_NR99_tax_silva.fasta.gz silva_LSU.names.txt > silva-euk_LSU.fasta

#combine sequences
cat silva-euk_SSU.fasta silva-euk_LSU.fasta > silva-euk_combined_rRNA.fasta

#replace U with T
sed -i '/^[^>]/s/U/T/g' silva-euk_combined_rRNA.fasta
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
updateTaxonomy.sh [/path/to/krona/db]
updateAccessions.sh [/path/to/krona/db]
```
If these two scripts are not in the path, please find them by
```shell
find [your Krona folder or conda folder] -name updateAccessions.sh
```
If you have a ftp connection issue, please replace ftp to https in updateTaxonomy.sh, such as change "ftp://ftp.ncbi.nih.gov" to "https://ftp.ncbi.nih.gov". 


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

* **Custom blastn database.** Besides viral reference database and VirusDetect plant virus database, you can build your own virus database. We collected **3253 plant viruses (2025 June)** according to [ICTV Virus Metadata Resource (VMR)](https://ictv.global/vmr) and [Virus-Host DB](https://www.genome.jp/virushostdb/). You can modify the file [PhytoPipe]/db/plantvirus_taxon.txt to fit your needs and add suspicious virus sequence accession numbers you would like to exclude into the file db/unwantedSeqId.txt. Then, build your custom database using the following codes or our script [PhytoPipe]/scripts/buildBlastnDb.sh.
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

#taxonomy4blast.sqlite3 is required by Blast (>v2.13), make a softlink from $nt_db to the work directory
ln -s /path/to/my/database/ncbi_nt/taxonomy4blast.sqlite3 ./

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
To run the snakemake pipeline, you need to modify the config file config.yaml containing information on parameters for the analysis in yaml-format. **Note: this is updated for Phytopipe v2.**
The required keys/value pairs are: 
```
#For single-read file, please uncomment the following three lines
#seq_type: 'se'  #'se' for single-readd, 'pe' for paired-end  
#strand1: ''  #'' for single-read file name without R1, 'R1' for single-read file name end with R1, 'R1_001' for single-read file name end with R1_001
#strand2: 'R2'  # keep it even no pair R2 file

#For paired-end file, please comment the above three lines for single-read files
seq_type: 'pe'  #'se' for single-read, 'pe' for paired-end  
strand1: 'R1'  # 'R1' for pair-end R1 file; 'R1_001' for Illuminar default output R1 file; '1' for NCBI read1
strand2: 'R2'   #'R2' for pair-end R2 file, or 'R2_001' for Illumina default output R2 file; '2' for NCBI read2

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
blastEvalue: 1e-20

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
assembler: 'Spades' #Trinity 
#Spades parameters. Different kmers (k) may generate different results. 
spades_param: "" #" --only-assembler --phred-offset 33 -k 21,51,71,91 "

#to limit blastn (>=v2.15) search in interesting taxons, such as: 2 (bacteria), 10239 (viruses), 4751 (fungi), 4762 (oomycetes)
includeTaxids: "2,10239,4751,4762"
#to exclude unwanted taxons in blastn search (>=v2.15), such as 38018 (bacteriophage),  32630 (synthetic construct), 451344 (unclassified archaeal viruses), 12333 (unclassified bacterial viruses), 552364 (unclassified virophages), 186616 (environmental samples)
excludeTaxids: "38018,32630,451344,12333,552364,186616"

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
10. [The Python2 is on my Linux system, how can I install PhytoPipe?](#python2) 
11. [The file nohup.out size for the database build script updateDatabase.sh is very big, how can I do?](#databasebuild)
12. [How to reduce the Kraken2 database size?](#kraken2dbsize)

#### <a name="novel"></a>1. How to discover a novel virus?
PhytoPipe discovers a novel virus at the protein level based on Kaiju classification and Blastx annotation. In report.txt, the virus is possibly novel if BlastType is contig.blastx. The mapping graph can be viewed in the tag "Map reads to contigs" in report.html. The mapped read number to a known reference is very low (could be 0) in report.txt, but the one to the contig is high in report.html. The novel virus could be missed in report.txt if you built databases with different versions of taxonomy databases. In this circumstance, you can see a virus with high reads (e.g. >500) in the Kaiju report, but not in the Kraken2 report. Then you can check sample.blast.nx.txt to find novel contigs and further check the domains using [NCBI Conserved Domain Search](https://www.ncbi.nlm.nih.gov/Structure/cdd/wrpsb.cgi) or [InterPro](https://www.ebi.ac.uk/interpro/search/sequence/) or other tools.
 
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

There are four different BlastType in the report.txt: contig.blastn, consensus.blastn, contig.blastx, and consensus.blastx. The known viruses/viroids are given contig or consensus blastn results. The highly variable known viruses are given the consensus blastx result. The novel viruses are given the contig blastx result.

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

#2. Collect land plants (taxon id: 3193) and virus taxon id you need
get_species_taxids.sh -t 10239 > viral_taxIDs.txt
get_species_taxids.sh -t 3193 > plant_taxIDs.txt  

#3. Extract sequences from NCBI blast nt database
nt_db=/path/to/my/database/ncbi_nt/nt  #NCBI nt blast database

#taxonomy4blast.sqlite3 is required by Blast (>v2.13), make a softlink from $nt_db to the work directory
ln -s /path/to/my/database/ncbi_nt/taxonomy4blast.sqlite3 ./

blastdbcmd -db $nt_db -dbtype nucl -taxidlist viral_taxIDs -outfmt ">%a|kraken:taxid|%T %t#X#%s" | sed 's/#X#/\n/g' > viral.fasta
blastdbcmd -db $nt_db -dbtype nucl -taxidlist plant_taxIDs -outfmt ">%a|kraken:taxid|%T %t#X#%s" | sed 's/#X#/\n/g' > plant.fasta

#4. Add sequences to library
kraken2-build --add-to-library viral.fasta --db $DBNAME
kraken2-build --add-to-library plant.fasta --db $DBNAME

#5. Build the database for 64Gb mem
kraken2-build --build --threads 16 --db $DBNAME --max-db-size 64000000000

#6. Clean files
rm plant.fasta
rm viral.fasta
rm *_taxIDs.txt

#the database files (*.k2d) are in the folder /path/to/my/database/kraken_db_reduced. please edit krakenDb value in config.yaml
#krakenDb: /path/to/my/database/kraken_db_reduced
``` 

#### <a name="dbsize"></a>9. What's the best database size for Kraken2?
With NCBI nt data increasing, building Kraken2 database requires more and more memories. To solve this problem, Kraken2 offers a parameter "--max-db-size" to build the specific size database. If we can build the small database, why we need a large database? To answer this question, we run a simple experiment. We built the Kraken nt databases using different "--max-db-size": 32000000000 (32Gb), 64000000000 (64Gb), 128000000000 (128Gb), 256000000000 (256Gb), and full (around 761Gb). Then we run Kraken2 classification for Dataset_8 (PhytoPipe/test/data) using these different size databases. The following table shows our results.

| Database size (Gb) | Running time | Sequences classified | Sequences unclassified | PFBV sequence | CqMV1 sequence |
| :--: | :--: | :--: | :--: | :--: | :--: |
| 32 | 3m37.490s | 60386 (92.65%) | 4791 (7.35%) | 32027 | 152 |
| 64 | 7m28.414s | 64173 (98.46%) | 1004 (1.54%) | 33524 | 163 |
| 128 | 9m11.634s | 64810 (99.44%) | 367(0.56%) | 33889 | 163 |
| 256 | 23m9.780s | 65005 (99.74%) | 172 (0.26%) | 33948 | 163 |
| 761 | 79m52.879s | 65115 (99.90%) | 62 (0.10%) | 33982 | 163 |

We can see that 
1. The larger database requires longer time to run (including loading it into the memory).
2. The larger database has more sequences being classified.
3. For the virus detection (Pelargonium flower break virus (PFBV) and Chenopodium quinoa mitovirus 1 (CqMV1)), there are no big differences among the different sizes of databases.

So, we recommend to use 256Gb size of database. 

#### <a name="python2"></a>10. The Python2 is on my Linux system (not Ubuntu), how can I install PhytoPipe? 
The PhytoPipe codes are written in Python3 with the Snakemake pipeline language. If the Linux system only supports Python2, we recommend you to use our docker image or create a conda environment. Here is an example to create a PhytoPipe environment on RedHat7.  
After Miniconda is installed following the instruction (https://docs.conda.io/projects/miniconda/en/latest/index.html), you can create a conda environment,
```
conda create --name phytopipe python=3.13
```
Then activate it,
```
conda activate phytopipe
```
Now you can install python packages using pip,
```
pip install snakemake  #v9.8.1
pip install multiqc #v1.30
pip install quast #v5.2.0
pip install biopython #v1.85
pip install pandas #v2.3.1
pip install matplotlib #v3.10.3
pip install pysam #v0.23.3
pip install setuptools #v80.9.0 
#pip install versioneer[toml]
#pip install pulp==2.7.0 
```
"pip install" can be used for installing other missed python packages. For other software, we suggest you to follow the above "Dependencies" and software websites to install.  

After the python packages and software installed, you can run the PhytoPipe pipeline downloaded from Github following our tutorial.

#### <a name="databasebuild"></a>11. The file nohup.out size for the database build script updateDatabase.sh is very big, how can I do?
When Kraken2 and Kaiju download the NCBI databases, they keep the downloading progress message. There are no options to remove these messages in commands. You can reduce nohup.out size by removing these messages by running the following command.
```
sed -i '/.......... .......... .......... .......... ........../d' /path/to/nohup.out
```

#### <a name="kraken2dbsize"></a>12. How to reduce the Kraken2 database size?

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
#Bacteria (2), Fungi (4751),  Viruses (10239), Viridiplantae (plant) (33090), land plants (3193), Oomycota (4762), Phytomyxea (parasite) (27796069), Protostomia (group of animals, including insects) (33317)
get_species_taxids.sh -t 2 > bacteria_taxIDs.txt
get_species_taxids.sh -t 4751 > fungi_taxIDs.txt
get_species_taxids.sh -t 10239 > viral_taxIDs.txt
get_species_taxids.sh -t 4762 > oomycota_taxIDs.txt
get_species_taxids.sh -t 3193 > plant_taxIDs.txt
```

**step3**. Extract sequences from NCBI blast nt database
```shell
nt_db=/path/to/my/database/ncbi_nt/nt

#taxonomy4blast.sqlite3 is required by Blast (>v2.13), make a softlink from $nt_db to the work directory
ln -s /path/to/my/database/ncbi_nt/taxonomy4blast.sqlite3 ./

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