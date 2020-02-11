# BAM fields:
## CIGAR string:
M - dopasowanie
I - insercja w stosunku do referencji
D - delecja w stosunku do referencji
N - pominięty kawałek
S - soft clip (poczatek lub koniec odczytu), sekwencja jest w SEQ
H - hard clip (poczatek lub koniec odczytu) sewkencja jest w SEQ

przykłady:
```
63M 
63 bazy dopasowane (UWAGA, w tym mogą być SNPy)
dlugosc sekwencji: 63

3M1I3M1D5M
3 bazy dopasowane, insercja o dlugosci 1, 3 dopasowania, delecja o dlugosci 1, 5 dopasowan
dlugosc sekwencji: 3 + 1 + 3 + 5 = 12

2S3M1I3M1D5M2S
jw, tylko ze z przodu i na koncu jeszcze po 2 bazy sclipowany
dlugosc sekwencji: 2 + 3 + 1 + 3 + 5 + 2 = 16
```

# Useful resources

[MD tags 1](http://zenfractal.com/2013/06/19/playing-with-matches/)
[MD tags 2](https://github.com/vsbuffalo/devnotes/wiki/The-MD-Tag-in-BAM-Files)
[MD tags 3](https://www.biostars.org/p/313278/)

# Implementations

[samtools 1](https://davetang.org/muse/2015/08/26/samtools-mpileup/)
[samtools 2](https://github.com/samtools/samtools/issues/945)
 
[GATK](https://software.broadinstitute.org/gatk/documentation/tooldocs/4.0.0.0/org_broadinstitute_hellbender_tools_walkers_qc_Pileup.php)

# Some benchmarks/baselines

```bash
time samtools mpileup -B NA12878.chrom20.ILLUMINA.bwa.CEU.low_coverage.20121211.bam -o pileup.txt
real    1m2.585s
user    0m59.652s
sys     0m1.312s

wc -l pileup.txt 
58362811 pileup.txt

```