## Analysis
* [BAM fields description](https://github.com/ZSI-Bio/bdg-sequila/wiki/bam-fields)
* [Pileup formats comparison](https://github.com/ZSI-Bio/bdg-sequila/wiki/pileup-format)
* [Pileup potential applications](https://github.com/ZSI-Bio/bdg-sequila/wiki/pileup-applications)

## State-of-the-art implementations
#### Samtools
* [samtools mpileup documentation](http://www.htslib.org/doc/samtools-mpileup.html)
* [mpileup issue](https://github.com/samtools/samtools/issues/945)
* [mpileup in variant calling pipeline](https://davetang.org/muse/2015/08/26/samtools-mpileup/)
* [samtools, pileup paper](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC2723002/)
* [samtools, bcftools primer](http://biobits.org/samtools_primer.html)

```
samtools mpileup --region 1:215906528-215906567 \
--fasta-ref human_g1k_v37.fasta NA12891_CEU_sample.bam
```
 
#### GATK
* [GATK pileup documentation](https://gatk.broadinstitute.org/hc/en-us/articles/360036711111-Pileup)
```
docker run --rm -it --entrypoint="java" -v $PWD:/data broadinstitute/picard -jar /usr/picard/picard.jar \
CreateSequenceDictionary \
R=/data/human_g1k_v37.fasta \
O=/data/human_g1k_v37.dict

docker run --rm -it -v /Users/aga/workplace/bds-files/chapter-11-alignment:/data broadinstitute/gatk \
gatk Pileup \
-R /data/human_g1k_v37.fasta \
-I /data/NA12891_CEU_sample.bam \
-O /data/pileup_gatk.pileup
```

#### Sambamba
Sambamba korzysta z implementacji samtools - dzieli BAM na kawałki i przekazuje je do samtools mpileup.
* [Sambamba documentation](https://github.com/biod/sambamba/wiki/%5Bsambamba-mpileup%5D-documentation)

## Some benchmarks/baselines

```bash
time samtools mpileup -B NA12878.chrom20.ILLUMINA.bwa.CEU.low_coverage.20121211.bam -o pileup.txt
real    1m2.585s
user    0m59.652s
sys     0m1.312s

wc -l pileup.txt 
58362811 pileup.txt

```

### Pileup in literature:
[Detection of complex indels](https://bmcgenomics.biomedcentral.com/articles/10.1186/s12864-016-3449-9)

> INDELseek was designed to identify complex indel(s) at single read level by examining each alignment as a whole. In contrast, mainstream NGS variant callers examined each reference position across multiple alignments (also known as “pileup”), losing the haplotype information in case of multiple differences compared to reference. Mainstream NGS read aligners (e.g. BWA-MEM) usually align complex indels as multiple mismatches, insertions and/or deletions (Concise Idiosyncratic Gapped Alignment Report (CIGAR) operations M, I and D, respectively) clustered within a short window of reference/read positions, which INDELseek was designed to detect. Since CIGAR operation M could represent either match or mismatch, it was first refined as operations = for match and X for mismatch. INDELseek considers each window fulfilling all of these criteria as a complex indel call: (1) containing at least two X, I and/or D operations that are at most l nucleotides away from each other; (2) length at least two nucleotides. 

[Comparison of insertion/deletion calling algorithms on human ngs data](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC4265454/)

> GATK’s UnifiedGenotyper is a naive Bayesian genotyper that uses pileup of sequence reads to determine the posterior probability of each genotype.

[Identifying long indels in exome sequencing data of patients with intellectual disability ](https://www.biorxiv.org/content/biorxiv/early/2018/01/15/244756.full.pdf)
> Pile-up based variant callersoften fail to detect long indels correctly [9] as they depend heavily on the mapping of sequencing reads and the results of alignment algorithms such as Burrows-Wheeler Aligner (BWA) [10], which apply high penalties for gaps in sequence reads for example involved in large indels. Local reassembly based methods are less dependent on prior mapping of sequence reads for variant calling and as a result have higher sensitivity and specificity in indel calling [