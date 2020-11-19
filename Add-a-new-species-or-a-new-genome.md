
## resources 

* Survey to fill: https://docs.google.com/forms/d/e/1FAIpQLScJMXQ_h6o0Z8GkU58z9K3xwoK1RjpIeyDCB66rRVCL2B8BTw/viewform 
* Survey results: https://docs.google.com/spreadsheets/d/1I_sfNGBdl3n1ag2LfYbP8FINcd3BTOMEL-yMSdX7qKo/edit?usp=sharing

## Example/steps:
 
0. if it is a new species, add into `choice_for_species` in the `masterseq/model.py`
1. insert `genome` in db psql: `insert into masterseq_app_genomeinfo (id,genome_name,species) values (7,'AgamP4','mosquito');`
2. In `setqc_app/view.py` add the new options 
3. On TSCC, install the new genome and make TSS file using [the script](https://github.com/epigen-UCSD/atac_seq_pipeline/blob/master/species/install_new_genome.sh)
4. In the pipeline's [config file](https://github.com/epigen-UCSD/atac_seq_pipeline/blob/master/species/epigen.conf), adding the info of the new genome 