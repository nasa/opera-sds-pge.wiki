This page contains instructions for performing Acceptance Testing for the TROPO Final delivery from the OPERA-ADT team. These instructions pertain to the latest version of the Final release, currently SAS **v1.0**. These instructions assume the user has access to the JPL FN-Artifactory and has Docker installed on their local machine.

# Acquiring the TROPO Final Docker Image

The image is currently hosted on JPL FN-Artifactory, which requires JPL VPN access and JPL credentials. You may also need to be added to the gov.nasa.jpl.opera.adt organization. 

Once you have access, the container tarball delivery is available under `general/gov/nasa/jpl/opera/adt/tropo/r3/final/dockerimg_tropo_final_1.0.tar`.

The "golden dataset" is available under `general/gov/nasa/jpl/opera/adt/tropo/r3/final/delivery_data_tropo_final.tar`.

Optional documentation is available under `general/gov/nasa/jpl/opera/adt/tropo/r3/final/documents/`.

Download the container tarball and sample data files to a location on your local machine. This location will be referred to throughout this instructions as `${TROPO_DIR}`.

# Loading the image into Docker

The first step in running the TROPO image is to load it into Docker via the following command:

    docker load -i ${TROPO_DIR}/dockerimg_tropo_final_1.0.tar

This should add the Docker image to your local repository with the name `opera/tropo` and the tag `final_1.0`. 

# Preparing the test data

Once the `delivery_data_tropo_final.tar` file is downloaded to your local machine, unpack it to `${TROPO_DIR}/delivery_data_tropo`:

```
cd ${TROPO_DIR}
tar xvf delivery_data_tropo_final.tar
```

This will create following directories within `${TROPO_DIR}/delivery_data_tropo`:
* input_data/
* golden_ouput/
* output/
* configs/

where `input_data` contains sample input data, `golden_ouput` (**note the typo in "output"**) contains the reference output product used for validation, `output` acts as a scratch directory and will ultimately contain the SAS produced product, and `configs` contains the `runconfig.yaml`. The delivery data contains a typo in `golden_output`, so we address that here:
```
mv delivery_data_tropo/golden_ouput/ delivery_data_tropo/golden_output
```

The `runconfig.yaml` contains two types of configurable parameters that change the workflow behavior without changing the product result: `worker_settings` and `output_options`. 

Configurable `worker_settings` pertain to dask settings:
- `n_workers`: this parameter controls the number of processes spawned by Python for the dask parallel processing of the input data. When the SAS is run on a larger machine with more CPUs, a larger value of  n_workers will result in a faster runtime.
- `threads_per_worker`: The number of threads that each dask-worker during the SAS run.
- `max_memory`: Maximum size (in GiB) that would be allocated to each dask-worker. A larger value of block_shape  or n_worker can result in more memory usage by the SAS.
- `block_shape`: Chunk size of block that will be run in parallel processing with dask. Specified as tuple, chunks size per rows and columns might affect the SAS performance 

Configurable `output_options` pertain to the output product itself:
- `date_fmt`: the date format used in the output filename
- `output_heights`: an array of height levels determining the number of heights in the output product. Reducing the number of heights in the array could lower the peak in RAM memory consumption
- `compression_kwargs`: compression parameters as dict (compression_flag: to turn on or off compression, zlib: compression algorithm, complevel: compression level for zlib, ranging from 0- no compression to 9 -maximum compression, shuffle: HDF5 shuffle filter, which de-interlaces a block of data before zlib compression by reordering the bytes)

**NOTE:** no config changes were required in order to successfully run on `opera-dev-pge`.

The SAS requires read/write permissions for the `${TROPO_DIR}` directory along with all subdirectories contained within:

```
cd ${TROPO_DIR}
chmod -R 777 * .
```

In order to execute the SAS, the `${TROPO_DIR}/delivery_data_tropo` directory will be mounted into the container instance as Docker Volumes. 

# Executing the TROPO container on the sample test data

Change directory into the `<TROPO_DIR>/delivery_data_tropo` directory.  

    cd <TROPO_DIR>/delivery_data_tropo

We're now ready to execute the TROPO Final delivery. Run the following command to kick off execution with the test assets and copy the output products to the mounted volume:

**NOTE**: Docker requires absolute paths for volume arguments, so assuming you are running from within `<TROPO_DIR>/delivery_data_tropo`, the `$(pwd)` command can be utilized as a shortcut.

    docker run --rm -u $(id -u):$(id -g) \
      -v $(pwd):/home/ops \
      opera/tropo:final_1.0 \
      opera_tropo run configs/runconfig.yaml

You should see the following almost instantaneously:

```
 ╭─▌▌Herbie─────────────────────────────────────────────╮
 │ INFO: Created a default config file.                 │
 │ You may view/edit Herbie's configuration here:       │
 │        /tmp/herbie_config.toml/config.toml           │
 ╰──────────────────────────────────────────────────────╯

[INFO|main|L50] 2025-08-04T20:36:38+0000: Input: input_data/ECMWF_TROP_202402151200_202402151200_1.nc
[INFO|run|L86] 2025-08-04T20:36:39+0000: Calculating TROPO delay
```

The container will output progress messages as it runs: 
```
[INFO|checks|L179] 2025-08-04T20:36:41+0000: Performing checkup of input file
[INFO|checks|L182] 2025-08-04T20:36:41+0000:   Checking coordinate ranges and data variables.
[INFO|checks|L186] 2025-08-04T20:36:41+0000:   Checking nans and data valid range.
[INFO|checks|L115] 2025-08-04T20:36:48+0000:    Variable "z" stats: min = -4563.28223, max = 62700.71875, NaNs = 0
[INFO|checks|L115] 2025-08-04T20:36:54+0000:    Variable "q" stats: min = 0.00000, max = 0.02470, NaNs = 0
[INFO|checks|L115] 2025-08-04T20:37:02+0000:    Variable "t" stats: min = 176.68382, max = 314.75159, NaNs = 0
[INFO|checks|L115] 2025-08-04T20:37:08+0000:    Variable "lnsp" stats: min = 10.73435, max = 11.57761, NaNs = 0
[INFO|run|L170] 2025-08-04T20:37:08+0000: Estimating ZTD delay for 20240215T12.
```
Culminating in something like the following:
```
[INFO|main|L70] 2025-08-04T20:54:05+0000:  Output file: output/OPERA_L4_TROPO-ZENITH_20240215T120000Z_20250801T070544Z_HRES_v1.0.nc
[INFO|browse_image|L82] 2025-08-04T20:54:24+0000: Creating browse image of ZTD at 800m altitude.
[INFO|main|L74] 2025-08-04T20:54:27+0000:  Output browse image: output/OPERA_L4_TROPO-ZENITH_20240215T120000Z_20250801T070544Z_HRES_v1.0.png
[INFO|main|L76] 2025-08-04T20:54:27+0000: Product type: OPERA_TROPO
[INFO|main|L77] 2025-08-04T20:54:27+0000: Product version: 1.0
[INFO|main|L79] 2025-08-04T20:54:27+0000: Maximum memory usage: 4.89 GB
[INFO|main|L80] 2025-08-04T20:54:27+0000: RAIDER version: 0.5.3
[INFO|main|L81] 2025-08-04T20:54:27+0000: Current running opera_tropo version: 1.0.0
```
**NOTE**: Execution time was roughly 18 minutes. 

The SAS will have created various log files within the mounted `${TROPO_DIR}/delivery_data_tropo` volume along with the output netCDF file and quick look png in `${TROPO_DIR}/delivery_data_tropo/output/` along with a log file:

```
-rw-r--r-- 1 marlis cloud-user 2.1G Aug  4 20:54 OPERA_L4_TROPO-ZENITH_20240215T120000Z_20250801T070544Z_HRES_v1.0.nc
-rw-r--r-- 1 marlis cloud-user 4.2M Aug  4 20:54 OPERA_L4_TROPO-ZENITH_20240215T120000Z_20250801T070544Z_HRES_v1.0.png
-rw-r--r-- 1 marlis cloud-user 4.7K Aug  4 20:54 tropo_run.log
```

**NOTE**: The `20250801T070544Z` portion of the sample output filename is the production time, and will be different for each execution of the container. All other portions of the file name should match.

For this Acceptance Test, ensure the same set of expected files has been created on the local machine.

# Executing the Quality Assurance test within the TROPO container

To ensure the `tropo` container is executing as expected, we can also run its built-in Python script to compare the TROPO products generated by the SAS with the expected "golden dataset" product by providing paths to the "golden dataset" product and the SAS produced product using the following command:

```
docker run --rm -u $(id -u):$(id -g) --volume $(pwd):/home/ops opera/tropo:final_1.0 opera_tropo validate golden_output/golden_output_20240215T12.nc output/OPERA_L4_TROPO-ZENITH_20240215T120000Z_20250801T070544Z_HRES_v1.0.nc
```
**NOTE**: Since the output product filename contains production time information (as described above), the path to the output product will differ from this example.

For this Acceptance Test, the validation script is expected to pass. A passing report should include information that the SAS produced product matches the "golden dataset" product:

```
[INFO|validate|L76] 2025-08-04T21:54:04+0000: Test Dataset dimensions
[INFO|validate|L80] 2025-08-04T21:54:04+0000: Test Dataset Variable names
[INFO|validate|L84] 2025-08-04T21:54:04+0000: Test Dataset Global attributes
[INFO|validate|L90] 2025-08-04T21:54:04+0000: Test Dataset Coordinate attributes
[INFO|validate|L96] 2025-08-04T21:54:04+0000: Test Dataset Variable Data values
[INFO|validate|L99] 2025-08-04T21:56:15+0000: ✅ Datasets golden_output_20240215T12.nc and OPERA_L4_TROPO-ZENITH_20240215T120000Z_20250801T070544Z_HRES_v1.0.nc match!
```