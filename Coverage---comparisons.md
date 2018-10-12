# SEQUILA-COV
### results

```bash
Big cluster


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

```




# MOSDEPTH
### results
Environment: cdh00. WGS file: proper.NA12878.wgs.bam - 272G, WES file NA12878.ga2.exome.maq.recal.bam - 17G

| data | threads | time [s] | time [m] |
|----- | ------ | -------- | ---------- |
| WGS | 1 | 6495 | 108m15 | 
| WGS | 5 | 1959  | 32m39 | 
| WGS | 10 | 1810 | 30m10 | 
| WES | 1 | | | 
| WES | 5 |  | | 
| WES | 10 |  | | 

### commands

```bash
export LD_LIBRARY_PATH=/usr/local/lib

# 1 thread
 ./mosdepth prefix proper.NA12878.wgs.bam
 
 # 4 decompression threads
 ./mosdepth -t 4 prefix proper.NA12878.wgs.bam
 
 # write duration to file
 { time ./mosdepth -t 4 prefix proper.NA12878.wgs.bam ; } 2> time4.txt

###exome

# 1 thread
{ time ./mosdepth  prefix ../NA12878.ga2.exome.maq.recal.bam ; } 2>wes_time_1.txt

```

# SAMTOOLS
### results

| data | threads | time [s] | time [m] |
|----- | ------ | -------- | ---------- |
| WGS | 1 | | | 
| WES | 1 | 720 | 12.5 | 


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
