
```
conda create -p /usr/local/conda2/envs/esgf-pub -c pcmdi cmor==3.4.0
source activate /usr/local/conda2/envs/esgf-pub
conda install postgresql
conda install cftime
pip install requests==2.20.0
pip install esgcet==3.5.11
```