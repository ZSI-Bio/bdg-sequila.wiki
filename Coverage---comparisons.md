```bash
Big cluster

SEQUILA-COV

WGS   with GKL
cores     time(count)[s]    times(save)[s]
-------------------------------------------
1        5583.9                 6283.1
5        1592.7                 1853.1
10       634.6                  1050.4
25       245.5                   339.2
50       129.1                   206.8
100       78.6                   130.5
200       56.5                    86.5
300       47.8                    78.4
400       47.7                    70.7
500       43.3                    65.7


WES - local

----------|1 . | . 2| . 3| . 5| . 10| 
samtools

sequila
mosdepth

WGS 
file: proper.NA12878.wgs.bam


| First Header  | Second Header |
| ------------- | ------------- |
| Content Cell  | Content Cell  |
| Content Cell  | Content Cell  |

| threads | time [s] | time [m] |
| ------ | -------- | ---------- |
| 1 | 6495 | 108m15 | 
| 2 |  |  | 


```


# mosdepth
```bash
###genome
#1th
time docker run --rm -v /data/samples/NA12878:/tmp  ernfrid/mosdepth:0.2.3 sh -c "cd /tmp && mosdepth mosdepth_ /tmp/NA12878.hiseq.wgs.bwa.recal.bam"

###exome
1th
time docker run --rm -v /data/samples/NA12878:/tmp  ernfrid/mosdepth:0.2.3 sh -c "cd /tmp && mosdepth mosdepth_ /tmp/NA12878.ga2.exome.maq.recal.bam"
[E::bam_read1] CIGAR and query sequence lengths differ for 61DC0AAXX100127:8:86:1139:20666
[hts-nim] error in bam.queri

real    4m50.040s
user    0m0.036s
sys     0m0.016s

```

# samtools
```bash


###exome
#1th
mwiewiorka@cdh00:/data/samples/NA12878$ time samtools depth NA12878.ga2.exome.maq.recal.bam > NA12878.ga2.exome.maq.recal.depth

real    13m4.456s
user    12m42.408s
sys     0m19.660s

###genome
#1th
mwiewiorka@cdh00:/data/samples/NA12878$ time samtools depth NA12878.hiseq.wgs.bwa.recal.bam > NA12878.hiseq.wgs.bwa.recal.depth

real    138m58.070s
user    131m3.484s
sys     5m30.712s
```

# bedtools
### exome (blocks)

```bash 
docker run -it --rm -u root -v /data/samples/NA12878:/data biocontainers/bedtools bash

root@131d1e99ad03:/data# time bedtools genomecov -ibam /data/NA12878.ga2.exome.maq.recal.bam -bga -strand + >> /data/bedcov.bed


real    16m55.177s
user    15m23.940s
sys     1m29.920s
```
