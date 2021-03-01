##

* 1. change TSCC_ACOUNT to **@tscc-login.sdsc.edu in file /home/zhc268/epigen_ucsd_django/deploy.ini

* 2. create folder 
```
    ssh **@tscc-login.sdsc.edu
    mkdir "/oasis/tscc/scratch/$(whoami)/outputs_TA/"
    mkdir "/oasis/tscc/scratch/$(whoami)/outputs/"

```
* 3. set up passwordless login from zhc268@epigenomics.sdsc.edu to **@tscc-login.sdsc.edu: append the public key on zhc268@epigenomics.sdsc.edu to **@tscc-login.sdsc.edu:.ssh/authorized_keys

* 4. set up passwordless login from **@tscc-login.sdsc.edu to zhc268@epigenomics.sdsc.edu: 
```
    ssh **@tscc-login.sdsc.edu
    ssh-keygen -t rsa
    cat .ssh/id_rsa.pub | ssh zhc268@epigenomics.sdsc.edu 'cat >> .ssh/authorized_keys'
```
* 5. Add the Miniconda installer Path and scripts Path to the .bashrc file on tscc (could add it in the script file so that users do not need this step)
```
    export PATH="$PATH:/projects/ps-epigen/software/miniconda3/bin/"
    export PATH="$PATH:/projects/ps-epigen/software/bin/"
    export PATH="$PATH:/projects/ps-epigen/software/setQC/"
    export PATH="$PATH:/projects/ps-epigen/software/.bds/"

```
>  Some conda environments need to be activated, like 'bds_atac', 'bds_atac_py3', 'aquas_chipseq', when running the pipeline.  All of them are installed under folder /projects/ps-epigen/software/.

