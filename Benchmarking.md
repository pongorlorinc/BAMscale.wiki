For benchmarking and validation purposes, we processed published ATAC-seq data, quantified peak coverages, and generated scaled coverage tracks. To provide comparisons, we used [BEDtools](https://bedtools.readthedocs.io/en/latest/) for validation of performance and raw read counts, and developed coverage-track generation benchmarks with [IGVTools](https://software.broadinstitute.org/software/igv/igvtools) and [Deeptools](https://deeptools.readthedocs.io/en/develop/index.html) ([bamCoverage](https://deeptools.readthedocs.io/en/develop/content/tools/bamCoverage.html)).

### Input dataset
Data from ATAC-seq was used:

"SLFN11 Blocks Stressed Replication Forks Independently of ATR. Mol Cell, 2018"

[Pubmed](https://www.ncbi.nlm.nih.gov/pubmed/29395061) and 
[GEO page](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE101512).

Sample processing was done as explained [here](https://github.com/pongorlorinc/BAMscale/wiki/Benchmarking#pre-processing-atac-seq-data).

## Performance and validation of peak quantification
In the six processed ATAC-seq samples, a total of 32,819 peaks were identified (transposase-accessible chromatin regions).

### Performance
Since BAMscale has multi-thread capabilities, we quantified peaks using 1, 4, and 8 threads. BEDtools' [multicov](https://bedtools.readthedocs.io/en/latest/content/tools/multicov.html) is a single threaded program, and was run once. BAMscale is >2-fold quicker than BEDtools using 4 threads, with similar performance using one thread. It is important to note, that BEDtools generates raw read counts only, while BAMscale outputs three different normalized tables as well (FPKM, TPM and library size). We suggest using 4 threads, since higher thread counts have minimal impact on performance. 

<p align="center">
<img src="https://github.com/pongorlorinc/BAMscale/blob/master/doc/images/ATAC-seq_peak_quant_benchmark.png"  width="300" height="400" />
</p>

### Validation
Correlation of raw read counts between BEDTools and BAMscale was above 0.999 in all cases.

<p align="center">
<img src="https://github.com/pongorlorinc/BAMscale/blob/master/doc/images/ATAC-seq_peak_validation_CEM0h.png"  width="200" height="200" />
<img src="https://github.com/pongorlorinc/BAMscale/blob/master/doc/images/ATAC-seq_peak_validation_CEM2h.png"  width="200" height="200" />
<img src="https://github.com/pongorlorinc/BAMscale/blob/master/doc/images/ATAC-seq_peak_validation_CEM4h.png"  width="200" height="200" />
<img src="https://github.com/pongorlorinc/BAMscale/blob/master/doc/images/ATAC-seq_peak_validation_CB450h.png"  width="200" height="200" />
<img src="https://github.com/pongorlorinc/BAMscale/blob/master/doc/images/ATAC-seq_peak_validation_CB452h.png"  width="200" height="200" />
<img src="https://github.com/pongorlorinc/BAMscale/blob/master/doc/images/ATAC-seq_peak_validation_CB454h.png"  width="200" height="200" />
</p>

## Performance and validation of scaled coverage track generation
Next we compared performance of coverage track generation to IGVTools and Deeptools [bamCoverage](https://deeptools.readthedocs.io/en/develop/content/tools/bamCoverage.html) programs. IGVTools can only generate unscaled tracks, with no read filter functionality. Deeptools "bamCoverage" on the other hand is capable of filtering reads and output scaled coverage tracks.

### Performance
BAMscale using a single thread outperforms [IGVtools](https://software.broadinstitute.org/software/igv/igvtools), and outperforms deeptools (using 4 threads) by ~7-fold using a single thread. We see some performance increase by adding additional threads to BAMscale, but >4 threads is not suggested.

<p align="center">
<img src="https://github.com/pongorlorinc/BAMscale/blob/master/doc/images/ATAC-seq_coverage_benchmark.png"  width="300" height="400" />
</p>

### Comparison
Generated results from the three methods output similar results, with some minor differences in track height, due to differences in binning technique, and scaling.

<p align="center">
<img src="https://github.com/pongorlorinc/BAMscale/blob/master/doc/images/ATAC-seq_coverage_comparison.png"  width="400" height="125" />
</p>

## Pre-processing ATAC-seq data
### 1) Aligning fastq files
Raw sequencing reads were downloaded with the fasterq-dump program [sratoolkit](https://github.com/ncbi/sra-tools), and aligned with the [BWA](https://github.com/lh3/bwa) mem aligner using default alignment settings (but multithreaded) to the hg19 human genome. Reads aligned with BWA were directly converted from SAM format to BAM format using [samtools](https://github.com/samtools/). 

    bwa mem -t 8 <hg19.idx> <PAIR1.fq> <PAIR2.fq> \
          | samtools view -Sbh \
          > out.unsorted.bam

### 2) Sorting reads and marking duplicate reads (alignments)
The aligned and unsorted reads were then sorted by samtools. Sorted reads were then indexed, duplicate reads were marked using [picard-tools](https://broadinstitute.github.io/picard/), and indexed one final time.

    samtools sort -o out.sorted.bam out.unsorted.bam

    samtools index out.sorted.bam

    java -Xmx8g -jar picardtools.jar MarkDuplicates \
          I=out.sorted.bam \
          O=out.sorted.dedup.bam \
          M=out.sorted.dedup.metrics

    samtools out.sorted.dedup.bam

### 3) Peak calling
Peaks were called using the [MACS2](https://github.com/taoliu/MACS) peak caller. Since the downloaded data was paired-end, the "BAMPE" flag was set. 

    macs2 callpeak -t out.sorted.dedup.bam --outdir outdir \
          -f BAMPE -g hs --cutoff-analysis -q 0.01 \
          

### 4) Generating Uniform peak sets
Called peaks files were merged to create one [BED](https://genome.ucsc.edu/FAQ/FAQformat#format1) file for all samples (using the unix cat command). Since many peak positions are common across samples, peaks were first sorted based on their position, then merged into a unique set of peaks using bedtools.

    cat *.narrowPeak \
          | bedtools sort \
          | bedtools merge \
          > merged_peaks.bed   

### 5) Quantifying peaks
Peaks were quantified using the BAMscale "cov" function. The output of this step are tables with: raw read conts, FPKM, TPM and library size scaled peak scores. For comparison, we calculated raw read counts using the BEDTools "multicov" program.

    ./BAMscale cov --bed merged_peaks.bed \
          --bam SAMPLE1.sorted.dedup.bam \
          --bam SAMPLE1.sorted.dedup.bam \
          --bam SAMPLEn.sorted.dedup.bam

    bedtools multicov -bed merged_peaks.bed \
          -p \
          -bams SAMPLE1.sorted.dedup.bam SAMPLE2.sorted.dedup.bam SAMPLE3.sorted.dedup.bam \
          > Raw_coverages.bedtools.txt

### 6) Generating scaled coverage tracks with BAMscale
Scaled coverage tracks for each BAM file were generated with the BAMscale "scale" function. The default settings were used, meaning the bin coverages were scaled to the number of aligned bases divided by the gene length. As comparison, we generated coverage tracks with [IGVtools](https://software.broadinstitute.org/software/igv/igvtools) (using the [hg19](http://hgdownload.cse.ucsc.edu/goldenPath/hg19/bigZips/hg19.chrom.sizes) chromSize file) and deeptools [bamcoverage](https://deeptools.readthedocs.io/en/develop/content/tools/bamCoverage.html)

    ./BAMscale scale --bam SAMPLE1.sorted.dedup.bam

    igvtools count -z 5 SAMPLE1.sorted.dedup.bam SAMPLE1.sorted.dedup.bam.tdf hg19.chrom.sizes

    bamCoverage --ignoreDuplicates --binSize 5 --effectiveGenomeSize 2864785220 \
        -o SAMPLE1.sorted.dedup.bam.bw \
        --normalizeUsing RPGC \
        -b SAMPLE1.sorted.dedup.bam 