After performing sequencing, we should have our data in fastq.gz (a compressed fastq file) format. This file type contains the raw sequencing reads that we will need to align to our reference genome, as well as information on the quality of each sequenced base. Note for paired end sequencing, we will often have two separate fastq.gz files for each run, corresponding to forward and reverse reads. 

For this work, we will use SARS-CoV-2 sequencing data, specifically the example fastq files that are available in the [Code](https://github.com/joshuailevy/NICD-tutorials/) part of this repository. As a first check, we can get some basic stats out about each of the samples using the seqkit package (you can replace "myfile" with the name of the file you're working with):

```seqkit stats myfile_R1_001.fastq.gz myfile_R2_001.fastq.gz```

This gives us basic information on the type of sequence quantity contained in each file.

```
file                          format  type  num_seqs     sum_len  min_len  avg_len  max_len
fastqs/test1_R1_001.fastq.gz  FASTQ   DNA     97,470  14,717,970      151      151      151
fastqs/test1_R2_001.fastq.gz  FASTQ   DNA     96,996  14,646,396      151      151      151
```
As a next step, we'll want to align these SARS-CoV-2 reads to the standard reference genome (Hu-1). This can be obtained via NCBI [here](https://www.ncbi.nlm.nih.gov/nuccore/1798174254) (note the send to option in the top right, click that, then file, which should offer you a fasta file output via the drop-down menu). Let's rename this file **NC_045512_Hu-1.fasta**.

We can perform the alignment step using a variety of tools including minimap2 and bwa. This can be accomplished by running the command:

```minimap2 -ax sr NC_045512_Hu-1.fasta myfile_R1_001.fastq.gz myfile_R2_001.fastq.gz > myfile.sam ```

where r1 and r2 are the names of the forward and reverse read fastq files (something like myfile_R1_001.fastq.gz and myfile_R2_001.fastq.gz), respectively. The -a option specifies that we are making an alignment, the x specifies the format, which here is "sr" (short read sequencing). However this output format is not particularly space-efficient, so in practice we will convert to a binary format called BAM using the ```samtools view``` function. Rather than breaking this down into two separate steps, we can do this all in one step like this 

```minimap2 -ax sr NC_045512_Hu-1.fasta myfile_R1_001.fastq.gz myfile_R2_001.fastq.gz | samtools view -bS - > myfile.bam ```

where the "|" symbol (called a "pipe") sends the output from the aligner to samtools view for compression into binary format (bam), without requiring that we first save the file in the bulky SAM format. 

At this point we can take a look at the reads visually using [IGV](https://igv.org/download/html/oldtempfixForDownload.html), which will require an additional sorting and indexing step. This can be accomplished using samtools as well, first using ``` samtools sort myfile.bam -o myfile.sorted.bam ``` to sort the reads, and then using ```samtools index myfile.sorted.bam```. Note, the ```-o``` indicates the name of the output file. 


