# Installation

Unfortunately, there is no complete environment for this pipeline. Installation must include manual steps.

[cel-cnv-eacon](https://github.com/tdayris/cel-cnv-eacon/) is a [Snakemake workflow](https://github.com/snakemake-workflows), it requires the following things to run:

1.  Copy the [cel-cnv-eacon](https://github.com/tdayris/cel-cnv-eacon/) workflow: `git clone https://github.com/tdayris/cel-cnv-eacon.git`
1.  Clone shipped environment: `conda env create -f envs/eacon_minimal.yaml && conda activate r-eacon`
1.  Install [EaCoN](https://github.com/gustaveroussy/EaCoN) itself, as it performs CNV calling. Please follow all installation steps (required as well as optional ones).
1.  Install [Snakemake](https://snakemake.readthedocs.io/), to schedule the pipeline.

If you intend to use Conda for the installation, please be aware that the environment provided with the pipeline covers requirements for every tools besides EaCoN itself, and additional micro-array genome information.
