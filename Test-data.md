### Running a container
```bash
docker run -d -p 83:80 -v /data/samples/NA12878/:/usr/share/nginx/html:ro --name bdg-sequila-files nginx
```
### Downloading test data
```bash
#WES
wget http://biodatageeks.org/sequila/data/NA12878.ga2.exome.maq.recal.bam

#WGS
wget http://biodatageeks.org/sequila/data/NA12878.hiseq.wgs.bwa.recal.bam
```