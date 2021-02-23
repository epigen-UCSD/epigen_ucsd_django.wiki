##

* 1. set up passwordless login from zhc268@epigenomics.sdsc.edu to **@tscc-login.sdsc.edu: append the public key on zhc268@epigenomics.sdsc.edu to **@tscc-login.sdsc.edu:.ssh/authorized_keys

* 2. set up passwordless login from **@tscc-login.sdsc.edu to zhc268@epigenomics.sdsc.edu: 
```
    ssh **@tscc-login.sdsc.edu
    ssh-keygen -t rsa
    cat .ssh/id_rsa.pub | ssh zhc268@epigenomics.sdsc.edu 'cat >> .ssh/authorized_keys'
```
* 3. create folder 
```
    ssh **@tscc-login.sdsc.edu
    mkdir "/oasis/tscc/scratch/$(whoami)/outputs_TA/"
    mkdir "/oasis/tscc/scratch/$(whoami)/outputs/"

```

* 4. change TSCC_ACOUNT to **@tscc-login.sdsc.edu in file /home/zhc268/epigen_ucsd_django/deploy.ini

* 5. create conda environment
```
    conda env create -f bds_atac.yml
    conda env create -f bds_atac_py3.yml
    conda env create -f aquas_chipseq.yml
```

```
    source activate bds_atac
    source activate bds_atac_py3
    source activate aquas_chipseq

```