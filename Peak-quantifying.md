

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