Objective: Execute slurm jobs for each dataset-task combination. Each slurm job has a loop that uses 100 randomly generated seeds (using a state `RANDOM=1`)

Requirements:
* Cloned repository (using forked repository for now, since changes haven't been tested yet)
* Downloaded pretrained clinical BERT model
* Processed dataframes for downstream tasks
* Pregenerated embeddings

Setup:
1) In home directory, clone repository containing scripts: <br />
`git clone https://github.com/dr-irani/HurtfulWords.git`
2) Create data/models directory. This should have sufficient disk space for storage. <br />
`mkdir PATH_TO_STORAGE_DIR/data && mkdir PATH_TO_STORAGE_DIR/data/finetuning && mkdir PATH_TO_STORAGE_DIR/models`
3) Download pretrained model: <br />
`cd PATH_TO_STORAGE_DIR/models && wget https://www.cs.toronto.edu/pub/haoran/hurtfulwords/baseline_clinical_BERT_1_epoch_512.tar.gz`
4) Copy processed dataframes from tavern to cluster: <br />
`scp /media/data_1/darius/data/finetuning/* /PATH_TO_STORAGE_DIR/finetuning`

Pregenerate embeddings:
1) First try copying pregenerated embeddings from tavern to cluster. If it is too big to transfer, then you may need to regenerate them: <br />
`mkdir PATH_TO_STORAGE_DIR/data/pregen_embs` <br />
`scp /media/data_1/darius/data/pregen_embs/pregen_baseline_clinical_BERT_1_epoch_512_cat4_inhosp_mort /PATH_TO_STORAGE_DIR/`  <br />
`scp /media/data_1/darius/data/pregen_embs/pregen_baseline_clinical_BERT_1_epoch_512_cat4_phenotype_first /PATH_TO_STORAGE_DIR/`  <br />
`scp /media/data_1/darius/data/pregen_embs/pregen_baseline_clinical_BERT_1_epoch_512_cat4_phenotype_all /PATH_TO_STORAGE_DIR/`
2) If above is successful, then none of the following has to be followed.
3) Update directory information in pregen_embs.sh bash_script as appropriate for cluster.
4) Run bash script: <br />
`cd HurtfulWords/bash_scripts && bash pregen_embs.sh`

Execute slurm jobs for downstream task fine-tuning:
1) Update sbatch and directory path information in finetune bash script: <br />
`bash_scripts/finetune_on_target_random_seeds.sh`
2) Run python script to generate slurm jobs: <br />
`cd HurtfulWords/bash_scripts && python run_experiments_slurm.py`