END-seq can be used to identify double-strand breaks at a base pair resolution. Using BAMscale, we can process multiple BAM files from a set of END-seq expresiments, to output scaled coverage tracks for comparison with a genome browser (such as IGV os UCSC genome browser).

In this tutorial, we will process END-seq data from:

"**Dual Roles of Poly(dA:dT) Tracts in Replication Initiation and Fork Collapse**"

The article can be found [here](https://www.ncbi.nlm.nih.gov/pubmed/30078706), this is the [GEO](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE116321) profile with the data.

The complete analysis steps can be found [below](https://github.com/pongorlorinc/BAMscale/wiki/Detailed-Use%3A-Scaling-and-smoothening-END-seq-data/#preparing-input-data-for-bamscale)



## Preparing input data for BAMscale

### 1) Download Files from SRA in fastq Format
The first step is to download the samples using the [sratoolkit](https://github.com/ncbi/sra-tools). 

     fasterq-dump SRR5831757 --split-3
     fasterq-dump SRR5831755 --split-3

### 2) Aligning Reads with BWA "mem"
Raw reads are aligned with the [BWA](https://github.com/lh3/bwa) mem aligner using default alignment settings (but multithreaded) to the hg19 human genome. Reads aligned with BWA were directly converted from SAM format to BAM format using [samtools](https://github.com/samtools/). 

**Sample CEM_CPT0h (SRR5831755)**

    bwa mem -t 8 <hg19.idx> SRR5831755_1.fastq SRR5831755_2.fastq \
        | samtools view -Sbh > CEM_CPT0h.unsorted.bam

**Sample CEM_CPT4h (SRR5831757)**

    bwa mem -t 8 <hg19.idx> SRR5831757_1.fastq SRR5831757_2.fastq \
        | samtools view -Sbh > CEM_CPT4h.unsorted.bam

### 3) Sorting Reads and Marking Duplicates
Next, we sort reads, mark duplicates, and index the BAM files.

**Sample CEM_CPT0h (SRR5831755)**

    samtools sort -o CEM_CPT0h.sorted.bam CEM_CPT0h.unsorted.bam

    samtools index CEM_CPT0h.sorted.bam

    java -Xmx8g -jar picardtools.jar MarkDuplicates \
          I=CEM_CPT0h.sorted.bam \
          O=CEM_CPT0h.sorted.dedup.bam \
          M=CEM_CPT0h.sorted.dedup.metrics

    samtools index CEM_CPT0h.sorted.dedup.bam

**Sample CEM_CPT4h (SRR5831757)**

    samtools sort -o CEM_CPT4h.sorted.bam CEM_CPT4h.unsorted.bam

    samtools index CEM_CPT4h.sorted.bam

    java -Xmx8g -jar picardtools.jar MarkDuplicates \
          I=CEM_CPT4h.sorted.bam \
          O=CEM_CPT4h.sorted.dedup.bam \
          M=CEM_CPT4h.sorted.dedup.metrics

    samtools CEM_CPT4h.sorted.dedup.bam

### 4) Generating Scaled Coverage Tracks
Finally, we generate the scaled coverage tracks

    ./BAMscale scale --bam CEM_CPT0h.sorted.dedup.bam -t 4
    ./BAMscale scale --bam CEM_CPT4h.sorted.dedup.bam -t 4

The output of the two commands will be two BigWig files. BAMscale "scale" function appends the ".bw" suffix to the end of the input file. For these two examples, the output names will be:

    1) CEM_CPT0H.sorted.dedup.bam.bw
    2) CEM_CPT4H.sorted.dedup.bam.bw