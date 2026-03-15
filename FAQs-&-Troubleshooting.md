**I don't understand how this whole pipeline works!**

The goal of this pipeline is to streamline mNGS taxonomic classification and ensure you are getting the BEST taxonomic identification for EACH contig and read.
<img width="1086" height="1064" alt="MetaGP Pipeline" src="https://github.com/user-attachments/assets/088b5d0f-594c-4869-9f23-4049221e6ee2" />



**My data is creating a large amount of BLAST jobs, what is happening?**

The pipeline is designed for parallelisation, particularly for large compute clusters. To make the shorter read analysis faster the input for BLAST is split into smaller ~1MB chunks (10k reads) per job. If you have a large number of sequences entering this step consider changing your min- and max-read-length parameters.

**The pipeline fails at clean_mm2/clean_diamond/merge_nt_nr**

These steps require internet connection for the Entrez API, consider using a queue or node that has this capability. If the job is failing due to walltime limitations on HPCs, you can copy the JSON files from previous attempts into the new work directory.

