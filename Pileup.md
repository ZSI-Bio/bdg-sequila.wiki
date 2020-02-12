## Analysis
* [BAM fields description](https://github.com/ZSI-Bio/bdg-sequila/wiki/bam-fields)
* [Pileup formats comparison](https://github.com/ZSI-Bio/bdg-sequila/wiki/pileup-format)
* [Pileup potential applications](https://github.com/ZSI-Bio/bdg-sequila/wiki/pileup-applications)
* [Pileup in literature](https://github.com/ZSI-Bio/bdg-sequila/wiki/pileup-in-literature)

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
