


    Usage: BAMcompare cov [OPTIONS] --bed <BEDFILE> --bam <BAM_1> (--bam <BAM_2> ... --bam <BAM_N>)

    Output: Coverage tables (un-normalized, library-size normalized, FPKM and TPM)

    Required options:
    	--bed|-b <file>		Input BED file
    	--bam|-i <file>		Input BAM file. This can be specified multiple times in case of multiple BAM files

    Library options:
    	--libtype|-l <str>	Sequencing type to be used. Can be: single, paired, and auto (default: autodetect)
    	--frag|-f <flag>	Compute coverage using fragments instead of reads (default: no)
    	--fragsize|-a <int>	Fragment size to be used to extend single-end library reads
    	--strand|-s <flag>	Reads need to have same orientation of peaks (default: unstranded)
    	--rstrand|-r <flag>	Reads need to have reverse orientation of peaks (default: unstranded)

    Sequencing coverage computation options:
    	--seqcov|-e <int>	Compute sequencing coverage from BAM file quickly using the index (option '0'),
    				or count number of reads by parsing entire BAM file (much slower, IO intensive; set to '1')

    	--blacklist|-c <file>	Input file with list of chromosomes to blacklist when computing coverage for normalization

    	--bedsubtract|-u <int>	BED file with regions to subtract when computing coverage for normalization
    				These coordinates should not overlap so reads are not counted multiple times

    Mapping options:
    	--mapq|-q <int>		Minimum (at least) mapping quality (default: 0)
    	--keepdup|-d <flag>	Keep duplicated reads (default: no)
    	--noproper|-p <flag>	Do not filter un-proper alignments (default: filter)
    	--unmappair|-m <flag>	Do not remove reads with unmapped pairs
    	--minfrag|-g <int>	Minimum fragment size for read pairs (default: 0)
    	--maxfrag|-x <int>	Maximum fragment size for read pairs (default: 2000)
    	--fragfilt|-w <int>	Filter reads based on fragment size (default: no)

    Output options:
    	--outdir|-o <str>	Output directory name (default: '.')
    	--prefix|-n <str>	Output prefix for file names (default: none)

    Performance options:
    	--threads|-t <int>	No. of threads to use (default: 1)


## Output examples


**An example of a raw read count file (table)**

<img src="https://github.com/pongorlorinc/BAMscale/blob/master/doc/images/Read_count_matrix_example.png"  width="500" height="180" />


## Normalization of read counts
After peak quantification, three different matrices are outputted for three normalization methods.  

### 1) FPKM normalization
A standard normalization method. Read counts are divided by the length of peaks (in kilo) and the library size (million of reads). 

<br>
<br>

<img src="https://github.com/pongorlorinc/BAMscale/blob/master/doc/images/FPKM_formula.png"  width="300" height="80" />

<br>
<br>

This is the most widely used, as it scales for library size, and peak length as well.

### 2) Library size normalization
This is a simpler method that normalizes to the library of the smallest sample, without normalizing for peak lengths. 

<br>
<br>

<img src="https://github.com/pongorlorinc/BAMscale/blob/master/doc/images/Libsize_formula.png"  width="300" height="60" />

<br>
<br> 

### 3) TPM normalization
A very similar method to FPKM. First, the reads/kilo (RPK) is summed of for every peak in each sample. The total RPK of every sample is divided by 1 million, giving the "per million" scaling for each sample. After that, the RPK of every peak is divided by the samples scaling factor.  

<br>
<br> 

<img src="https://github.com/pongorlorinc/BAMscale/blob/master/doc/images/TPM_formula.png"  width="300" height="100" />

<br>
<br> 

This normalization (at least in my case) seems to generate more consistent results with DESeq2. A more detailed explanation can be found [here](https://www.rna-seqblog.com/rpkm-fpkm-and-tpm-clearly-explained/) and a nice [video](https://www.youtube.com/watch?v=TTUrtCY2k-w)