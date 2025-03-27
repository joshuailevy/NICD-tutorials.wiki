While in principle we could manually run every single command at the command line, that would be very time consuming and subject to user error. Instead, we often want to make "scripts" that contain each of these steps and can be run using bash (a command language for UNIX operating systems including Linux and Mac OS). These scripts allow for a lot of flexibility for our analyses, and can be used to run the same workflow on many samples. We define key variables for our analyses (or use the local filesystem) in order to supply necessary inputs to each command. 

For the purposes of our example, we'll do a simple workflow to align SARS-CoV-2 sequencing reads to a reference. For paired-read sequencing data (i.e. separate forward and reverse reads) we can write the names of these files into our script as below:
```bash
baseName="my-basename"
r1="${baseName}_R1_001.fastq.gz"
r2="${baseName}_R2_001.fastq.gz"
```
A simple bash script to perform alignment to the reference would look like: 
```bash
# perform alignment
minimap2 -ax sr NC_045512_Hu-1.fasta $r1 $r2 | samtools view -bS - > "${baseName}.bam"
```
where the ```#``` symbol denotes a comment that is not processed by the machine. 

We can extend this further to contain all of the core functions described in the previous wiki page,  

```bash
baseName="fastqs/test1"
r1="${baseName}_R1_001.fastq.gz"
r2="${baseName}_R2_001.fastq.gz"
# perform alignment
minimap2 -ax sr NC_045512_Hu-1.fasta $r1 $r2 | samtools view -bS - > "${baseName}.bam"

# sort the aligned reads
samtools sort -o "${baseName}.sorted.bam" "${baseName}.bam"

# index the aligned reads
samtools index "${baseName}.sorted.bam"
```

We can then use "loops" to iteratively work through each of the files of interest. 

```bash
#now loop through multiple files, and call consensus
for baseName in "fastqs/test1" "fastqs/test2"
do
	r1="${baseName}_R1_001.fastq.gz"
	r2="${baseName}_R2_001.fastq.gz"
	# perform alignment
	minimap2 -ax sr NC_045512_Hu-1.fasta $r1 $r2 | samtools view -bS - > "${baseName}.bam"

	# sort the aligned reads

	samtools sort -o "${baseName}.sorted.bam" "${baseName}.bam"

	# index the aligned reads

	samtools index "${baseName}.sorted.bam"

	# skip the usual trim step for purposes of tutorial, then call consensus 

	samtools mpileup -aa -A -d 0 -Q 0 "${baseName}.sorted.bam" | ivar consensus -p "${baseName}"
done
##
```
Note, we've added an additional step here - where we're calling a "consensus". This will return a "fasta" file, containing a consensus sequence (including only dominant SNVs, i.e. >50% frequency) for that sample.
