## login and check deploy 
1. ssh login: `ssh zhc268@epigenomics.sdsc.edu`, password: 
2. Open screen previous session: `screen -D -RR`; if no old screen session existed, just proceed to open a new session. 
3. Use `ctr+j` to jump to next screen window and use `ctr+c` to create a new screen window 
4. Run postgres in one screen window: first switch to postgres account and then `postgres -D /usr/local/pgsql/data >pg_logfile 2>&1  &` and run `psql -d django_data` to log into the DB. 
5. Run Django in another screen window: `source activate django` and then 
6. To check DB:  `psql -d django_data` 