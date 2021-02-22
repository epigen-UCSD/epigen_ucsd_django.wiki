##

* 1. set up passwordless login from zhc268@epigenomics.sdsc.edu to **@tscc-login.sdsc.edu: append the public key on zhc268@epigenomics.sdsc.edu to **@tscc-login.sdsc.edu:.ssh/authorized_keys

* 2. set up passwordless login from **@tscc-login.sdsc.edu to zhc268@epigenomics.sdsc.edu: 
```
    ssh **@tscc-login.sdsc.edu
    ssh-keygen -t rsa
    cat .ssh/id_rsa.pub | ssh zhc268@epigenomics.sdsc.edu 'cat >> .ssh/authorized_keys'
```
