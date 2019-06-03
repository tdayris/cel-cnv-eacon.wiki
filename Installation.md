[cel-cnv-eacon](https://github.com/tdayris/cel-cnv-eacon/) is a [Snakemake workflow](https://github.com/snakemake-workflows), it requires the following things to run:

1. Copy the [cel-cnv-eacon](https://github.com/tdayris/cel-cnv-eacon/) workflow.
1. Install [EaCoN](https://github.com/gustaveroussy/EaCoN) itself, as it performs CNV calling. Please follow all installation steps (required as well as optional ones).
1. Install [Snakemake](https://snakemake.readthedocs.io/), to schedule the pipeline.

If you intend to use Conda for the installation, please be aware that the environment provided with the pipeline covers requirements for every tools besides EaCoN itself, and additional micro-array genome information.

# Clone this workflow

The initial step to use this workflow is to clone it to your computer. This can be easily done with git.

Here we go:

```sh
git clone https://github.com/tdayris/rna-splicing-star-leafcutter.git
```

# Install conda

In order to install conda, please follow the guide lines described on the [official Conda web-page](https://docs.continuum.io/anaconda/install/).

This will likely be:

```sh
# Conda pre-requisites
apt-get install libgl1-mesa-glx libegl1-mesa libxrandr2 libxrandr2 libxss1 libxcursor1 libxcomposite1 libasound2 libxi6 libxtst6

# Download latest conda installer
wget https://repo.anaconda.com/archive/Anaconda3-2019.03-Linux-x86_64.sh

# Run the installer
bash ~/Downloads/Anaconda3-2019.03-Linux-x86_64.sh
```

# Install Snakemake and EaCoN regular pre-requisites within Conda

We are going to use Python 3.7. No other options. Forget about python 2.7, it will be dropped out of support before 2020'. In [cel-cnv-eacon](https://github.com/tdayris/cel-cnv-eacon/), we use [formatted strings](https://docs.python.org/3/library/stdtypes.html#printf-style-string-formatting) available at python 3.6. It is not excluded that further development will include python 3.7 exclusive behaviours. Go for latest python !

However, old packages are still not available within [python package installer](https://pypi.org/). Especially, `datrie` fails to install within Python 3.7 pip module. So we need to install it first, then install Snakemake. That's also why there is not Conda environment for Snakemake with Python 3.7.

Here we go:

```sh
# Build virtual environment for Snakemake workflows
conda env create /path/to/cel-cnv-eacon/envs/workflow.yaml
```

Every single time you will use this pipeline, you have to activate that conda environment. The activation command will not be repeated everywhere in this wiki, so please, don't forget it!

[hr]

Everything is installed. Please, see the next page about [configurations]() before running.
