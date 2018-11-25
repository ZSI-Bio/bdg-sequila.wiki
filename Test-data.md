```bash
docker run -d -p 83:80 -v /data/samples/NA12878/:/usr/share/nginx/html:ro --name bdg-sequila-files nginx
```