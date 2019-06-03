# Local usage

At this point, if you have [EaCoN](https://github.com/gustaveroussy/EaCoN) installed, then you can run the pipeline. Be sure to have the corresponding versions (see [pipeline description]() for more information) of the tools and software.

Here is your command line:

```sh
snakemake --configfile /path/to/config.yaml
```

I won't detail more of the Snakemake possibilities, please see [their documentation](https://snakemake.readthedocs.io/en/stable/executable.html). However, many users like the following:

```sh
snakemake --configfile /path/to/config.yaml --report --reason --printshellcmds
```

Finally, an optional report can be built through the pipeline. This report will be detailed in the [report section]() of this wiki.

```sh
snakemake --configfile config.yaml --report
```

# PBS Torque

In addition to the previous arguments, one might want to use this pipeline on a PBS Torque cluster. 

This command remains untested.

```sh
snakemake --configfile /path/to/config.yaml --report --reason --printshellcmds --cluster " qsub -m e -M your.mail@gustaveroussy.fr -l pcput=00:{resources.time_min}:00,nodes=1:ppn={threads},mem={resources.mem_mb}mb -q shortq -j oe -V -S /bin/bash " --jobname "{rulename}.snakejob.{jobid}"
```

# Slurm

In addition to the previous arguments, one might want to use this pipeline on a Slurm cluster. 

This command remains untested.

```sh
snakemake --configfile /path/to/config.yaml --report --reason --printshellcmds --cluster " sbatch --mail-type=END,FAIL --mail-user=your.mail@provider.com --ntasks=1 --mem={resources.mem_mb}m --time=00:{resources.time_min}:00 --cpus-per-task={threads}" --jobname "{rulename}.snakejob.{jobid}"
```