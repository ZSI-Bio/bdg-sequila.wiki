# virtualenv Python 2.x for sphinx doc
```bash
cd docs
virtualenv -p python2 sphinx
source ./sphinx/bin/activate
./sphinx_packages.sh
```

## sphinx_packages.h
```bash
#!/usr/bin/env bash

#core
pip install -U sphinx==1.7.9
#packages
pip install -U sphinx_rtd_theme
pip install -U rst2pdf
pip install -U sphinxcontrib-github_ribbon

```