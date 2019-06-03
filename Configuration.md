There are three configuration files required for this pipeline: one for your analysis, one for your cluster, one to identify cold storage points.Before each run, both of them are validated : their content is verified thanks to the [json-shcemas](https://json-schema.org/).

# The general config file (yaml)

This is a [yaml](https://en.wikipedia.org/wiki/YAML) file. It could also be [json](https://en.wikipedia.org/wiki/JSON) formatted. Yaml format has been preferred since users requested a more human readable configuration file to write.

This configuration file contains the following sections (in any orders):

* cold_storage: Path to cold storage file, see next section for more information.
* design: Path to design file, see next section for more information.
* params:
  *  arraytype: Either OncoScan_CNV, Cytoscan_CNV, or 
  * baf_filter: See EaCoN help for more information
  * genome: See EaCoN help for more information
  * ldb: See EaCoN help for more information
  * nar: See EaCoN help for more information
  * nrf: See EaCoN help for more information
  * scripts: Path to additional scripts in case of automatic preparation
  * segmenter: See EaCoN help for more information
  * ser_pen: See EaCoN help for more information
  * smooth_k: See EaCoN help for more information
* singularity_docker_image: Singularity image used
* threads: Maximum number of threads used
* workdir: Path to working directory, where output are being written

An example of this file is provided with the pipeline. Modify it, or use `scripts/prepare_config.py` to let the custom script build this file for you from bash command line.

# The design file

This is a [TSV](https://en.wikipedia.org/wiki/Tab-separated_values) file, which contains information dedicated for your analysis.

If you're running an Oncoscan analysis, then this file *must* have the three following columns:

* Sample_id: Name of the Sample
* ATChannelCel: Path to AT CEL file
* GCChannelCel: Path to GC CEL file

However, if you're running a Cytoscan analysis, then this file *must* have the two following columns:

* Sample_id: Name of the sample
* CEL: Path to the CEL file

An example of this file is provided with the pipeline. Modify it, or use `scripts/prepare_design.py` to let the custom script build this file for you from bash command line.

# cold storage

This last config file is also in [yaml](https://en.wikipedia.org/wiki/YAML) format. It lists the cold storage points. Use the `prepare-cold-storage.py` script if you want our custom script to prepare it for you.