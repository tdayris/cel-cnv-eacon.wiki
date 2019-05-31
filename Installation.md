[cel-cnv-eacon](https://github.com/tdayris/cel-cnv-eacon/) is a [Snakemake workflow](https://github.com/snakemake-workflows), it requires the following things to run:

1. [EaCoN](https://github.com/gustaveroussy/EaCoN) itself, as it performs CNV calling. Please follow all installation steps (required as well as optional ones).
2. [Snakemake](https://snakemake.readthedocs.io/), to schedule the pipeline.
3. [Pytest](https://docs.pytest.org/en/latest/), for continuous testing
4. Copy the [cel-cnv-eacon](https://github.com/tdayris/cel-cnv-eacon/) workflow.

If you intend to use Conda for the installation, please be aware that the environment provided with the pipeline covers requirements for every tools besides EaCoN itself, and additional micro-array genome information.

