## Output folder directory structure 

In the output folder (specified by the `-o` option, or `dbghaplo_output` by default), the following files will be available. 

```sh
dbghaplo_output/
  |
  |--- snp_haplotypes.fasta <- multiple sequence alignment of SNPs
  |
  |--- majority_vote_haplotypes.fasta <- base-level haplotypes 
  |
  |--- ids.txt <- assignment of reads to haplotypes
  |
  |--- hap_info.txt <- more information about haplotypes
  |
  |--- intermediate/ <- files for debugging
  |
  |--- pipeline_files/ <- bam + vcf files (only present if using run_dbghaplo_pipeline)
```

### snp_haplotypes.fasta - sequences of SNPs as an multiple sequence alignment

```sh
>Contig:OR483991.1,Range:ALL-ALL,Haplotype:0,Abundance:5.52,Depth:8.43
11000110011010000110000100011011011000011000001110101101011121000100010010110100
1110100100011010011111111010000110010---------

>Contig:OR483991.1,Range:ALL-ALL,Haplotype:1,Abundance:9.27,Depth:14.17
10010110000010010110111010111000011111000001011110110001100001000001100000100110
1011100110011011111000010000111110011101010010
```
 
This is a valid multiple sequence alignment in fasta format. 

1. The `>` line contains haplotype information delimited by commas. 

* `Contig:` represents the contig identifier
* `Range:` indicates the coordinates that were haplotyped, e.g., `3000-6000`. `ALL-ALL` indicates no coordinates specified. 
* `Haplotype:` is a haplotype identifier starting from 0. 
* `Abundance:` indicates the normalized depth (grouped by `Contig` and `Range`) times 100.
* `Depth:` is the approximate depth of coverage; will be underestimated slightly if reads are erroneous

2. The `0`, `1`, ... represent reference or alternate alleles within this haplotype. `-` indicates this SNP is not covered by reads within the haplotype. The base position of each SNP is indicated in the `hap_info.txt` file. 

> [!TIP]
> Use `--allele-output` to output the actual base-level alleles instead of `0` or `1`. This output can be fed into MSA visualizers or tree building software. 

