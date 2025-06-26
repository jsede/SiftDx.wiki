## Required Software
* Fastp https://github.com/OpenGene/fastp
* PrinSeq++ https://github.com/Adrian-Cantu/PRINSEQ-plus-plus
* Kraken2 https://github.com/DerrickWood/kraken2
* Bowtie2 https://github.com/BenLangmead/bowtie2
* Sortmerna https://github.com/sortmerna/sortmerna
* Samtools http://www.htslib.org/
* BBMap https://github.com/BioInfoTools/BBMap
* Sambamba https://github.com/biod/sambamba
* MEGAHIT https://github.com/voutcn/megahit
* minimap2 https://github.com/lh3/minimap2
* Python including Pandas, Numpy and Matplotlib

## Required Databases
Please note that these databases are extensively large so it is recommended to perform the database set up on the desired computer rather than including them in a repo.

|**Database**|**Link**|
|--------|----|
|Human Pangenome Database|https://zenodo.org/record/8339732/files/k2_HPRC_20230810.tar.gz|
|Kraken PlusPF|https://genome-idx.s3.amazonaws.com/kraken/k2_pluspf_20250402.tar.gz|
|Bowtie2 Index Human Genome|https://www.ncbi.nlm.nih.gov/datasets/genome/GCF_009914755.1/|
|Bowtie2 Index Human Genome with ERCC|Follow Guide Below|
|Sortmerna Database||
|Core NT Minimap2 Database|Follow Guide Below|
|Core NT Blast Database|https://ftp.ncbi.nlm.nih.gov/blast/db/core_nt|
|Diamond NR Clus90 Database||
|Accession2Taxid|https://ftp.ncbi.nih.gov/pub/taxonomy/accession2taxid/|
|Taxdump|https://ftp.ncbi.nlm.nih.gov/pub/taxonomy/taxdump.tar.gz|

### Bowtie2 Guide
1. Download .fna from https://www.ncbi.nlm.nih.gov/datasets/genome/GCF_009914755.1/
2. `bowtie2-build FASTA T2T-CHM13v2.0-IPD-IMGT-HLAv3.55-Mito`\
If you intend on spiking-in ERCC controls, it is advised to `cat` the ERCC sequences here.
3. `bowtie2-build FASTA T2T-CHM13v2.0-IPD-IMGT-HLAv3.55-Mito-ERCC`

### Core NT Minimap2 Database
1. Download the Core NT Blast Database (Aspera or whatever you prefer)
2. `blastdbcmd -entry all -db core_nt core_nt.fasta`
3. `minimap2 -d core_nt.mmi core_nt.fasta`





