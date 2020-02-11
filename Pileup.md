## Analysis
* [BAM fields description](https://github.com/ZSI-Bio/bdg-sequila/wiki/bam-fields)
* [Pileup formats comparison](https://github.com/ZSI-Bio/bdg-sequila/wiki/pileup-format)

## State-of-the-art implementations

* [samtools 1](https://davetang.org/muse/2015/08/26/samtools-mpileup/)
* [samtools 2](https://github.com/samtools/samtools/issues/945)

```
samtools mpileup --region 1:215906528-215906567 \
--fasta-ref human_g1k_v37.fasta NA12891_CEU_sample.bam
```
 

* [GATK pileup docs](https://gatk.broadinstitute.org/hc/en-us/articles/360036711111-Pileup)
* [GATK](https://software.broadinstitute.org/gatk/documentation/tooldocs/4.0.0.0/org_broadinstitute_hellbender_tools_walkers_qc_Pileup.php)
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

## Some benchmarks/baselines

```bash
time samtools mpileup -B NA12878.chrom20.ILLUMINA.bwa.CEU.low_coverage.20121211.bam -o pileup.txt
real    1m2.585s
user    0m59.652s
sys     0m1.312s

wc -l pileup.txt 
58362811 pileup.txt

```