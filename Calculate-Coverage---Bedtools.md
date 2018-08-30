How to calculate coverage (strand specific) using bedtools

1. Pull Bedtools Docker image

```bash 

docker pull biocontainers/bedtools
```

2. In your data folder create calc_cov.sh

<script src="https://gist.github.com/agaszmurlo/3d9585ae1247ae54d41e7377f8ff49a6.js"></script>


```bash
aszmurlo@cdh00:/data/samples/sequila-rna/data/dane> ls
*calc_cov.sh*  fastq  hisat  star  star1  star_bardzo_ograniczone  star_mniej_ograniczone  star_najbardziej_ograniczone
```

3. Run calc_cov.sh

4. Results are in coverage directory