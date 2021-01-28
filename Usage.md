# Flamingo automatic launcher

On GR's computing cluster, you can use the `run.sh` script:

*   Step 1: Go to the folder containing your CEL files
*   Step 2: `bash -i /mnt/beegfs/pipelines/cel-cnv-eacon/pipeline/cel-cnv-eacon/run.sh`

# Manual steps

*   Activate environment: `conda activate r-eacon`
*   Prepare cold storage mounting points: `python3 prepare_cold_storage.py ...`
*   Prepare design file: `python3 prepare_design.py -r ${PWD}`
*   Prepare config file: `python3 prepare_config.py -r ${PWD} --ldb /path/to/ldb ...`
*   Run Snakemake: `snakemake -s Snakefile --configfile config.yaml --profile .igr/profile/slurm ...`

Every single python script has its own documentation, use `--help/-h` to read it.
