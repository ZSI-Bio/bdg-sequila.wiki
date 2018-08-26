# mosdepth
```bash
###genome
#1th
time docker run --rm -v /data/samples/NA12878:/tmp  ernfrid/mosdepth:0.2.3 sh -c "cd /tmp && mosdepth mosdepth_ /tmp/NA12878.hiseq.wgs.bwa.recal.bam"


```

# samtools
```bash


###exome
#1th
mwiewiorka@cdh00:/data/samples/NA12878$ time samtools depth NA12878.ga2.exome.maq.recal.bam > NA12878.ga2.exome.maq.recal.depth

real    13m4.456s
user    12m42.408s
sys     0m19.660s
```