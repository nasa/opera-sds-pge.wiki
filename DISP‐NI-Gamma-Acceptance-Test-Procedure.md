This page contains instructions for performing Acceptance Testing for the DISP-NI Gamma delivery from the OPERA-ADT team. These instructions pertain to the latest version of the Gamma release, currently delivery **v3.1**. These instructions assume the user has access to the JPL Artifactory-FN, and has Docker installed on their local machine.

**NOTE: For the current delivery, all checks are expected pass when the AT has been run on an AMD-family instance type.**

# Acquiring the DISP-NI Gamma Docker Image

The image is currently hosted on JPL Artifactory-FN, which requires JPL VPN access and JPL credentials. You may also need to be added to the gov.nasa.jpl.opera.adt organization.

Once you have access, the container tarball delivery is available under `general/gov/nasa/jpl/opera/adt/disp_ni/r3.1/gamma/dockerimg_disp_nisar_gamma.tar`. Sample inputs and outputs are also available under `general/gov/nasa/jpl/opera/adt/disp_ni/r3.1/gamma/delivery_data_small.tar`. 

Documentation for the current delivery is at `general/gov/nasa/jpl/opera/adt/disp_ni/r3.1/gamma/documents/`.

Download both images to a location on your local machine. This location will be referred to throughout this instructions as `<DISP_NI_DIR>`

# Loading the image into Docker

The first step in running the DISP-NI image is to load it into Docker via the following command:

    docker load -i <DISP_NI_DIR>/dockerimg_disp_nisar_gamma.tar

This should add a Docker image to your local repository with the tag opera-adt/disp-nisar:v0.3.1

# Preparing the test data

Once the `delivery_data_small.tar` file is downloaded to your local machine, unpack it to `<DISP_NI_DIR>`:

    tar -xvf delivery_data_small.tar
    # Note: delivery_data_small.tar is can be quite large, 
    # you may not want to delete it here until the test is complete
    rm delivery_data_small.tar

This will create the following directories within `<DISP_NI_DIR>`:
* config_files/
  * algorithm_parameters_forward.yaml
  * algorithm_parameters_historical.yaml
  * algorithm_parameters_ionosphere_forward.yaml
  * algorithm_parameters_ionosphere_historical.yaml
  * runconfig_forward_optionA.yaml
  * runconfig_forward_optionB.yaml
  * runconfig_historical_optionA.yaml
  * runconfig_historical_optionB.yaml
* dynamic_ancillary_files/
   * dem_0.tif
   * dem.vrt
   * water_binary_mask.tif
   * water_mask.tif
   * water_mask.vrt
* golden_output/
   * forward_optionA/
      * 20260107_20260119.nc
      * 20260107_20260119.short_wavelength_displacement.png
      * compressed_slcs/
        * compressed_20260119_20251108_20260119.h5
   * forward_optionB/
      * 20260107_20260119.nc
      * 20260107_20260119.short_wavelength_displacement.png
      * compressed_slcs/
        * compressed_20260119_20251108_20260119.h5
   * historical_optionA/
      * <expected .nc and .png products>
      * compressed_slcs/
        * compressed_20260119_20251108_20260119.h5
   * historical_optionB/
      * <expected .nc and .png products>
      * compressed_slcs/
        * compressed_20260119_20251108_20260119.h5
* static_ancillary_files/
   * opera-disp-nisar-algorithm-parameters-overrides.json
   * opera-disp-nisar-reference-dates-dummy.json
   * opera-nisar-disp-0.1.0-frame-to-bounds.json

In order to execute the SAS, the input file directory, runconfig and an output location will be mounted into the container instance as Docker Volumes. To help streamline this process, we recommend making the following changes within the `<DISP_NI_DIR>` directory:

 * Create a directory named `runconfig` just under `<DISP_NI_DIR>`, and copy only the runconfig YAML files into it:

    `mkdir -p <DISP_NI_DIR>/runconfig`

    `cp <DISP_NI_DIR>/config_files/* <DISP_NI_DIR>/runconfig/`

 * Update the `dynamic_ancillary_file_group.algorithm_parameters_file` and `dynamic_ancillary_file_group.ionosphere_algorithm_parameters_file` settings in `<DISP_NI_DIR>/runconfig/runconfig_historical_*.yaml` to point at the version we just copied:

```
     # REQUIRED: Path to file containing SAS algorithm parameters.
     #   Type: string.
     algorithm_parameters_file: runconfig/algorithm_parameters_historical.yaml
     # REQUIRED: Path to file containing SAS algorithm parameters for ionosphere from FreqA/B.
     #   Type: string.
     ionosphere_algorithm_parameters_file: runconfig/algorithm_parameters_ionosphere_historical.yaml
```

 * Update the `dynamic_ancillary_file_group.algorithm_parameters_file` and `dynamic_ancillary_file_group.ionosphere_algorithm_parameters_file` settings in `<DISP_NI_DIR>/runconfig/runconfig_forward_*.yaml` to point at the version we just copied:

```
     # REQUIRED: Path to file containing SAS algorithm parameters.
     #   Type: string.
     algorithm_parameters_file: runconfig/algorithm_parameters_forward.yaml
     # REQUIRED: Path to file containing SAS algorithm parameters for ionosphere from FreqA/B.
     #   Type: string.
     ionosphere_algorithm_parameters_file: runconfig/algorithm_parameters_ionosphere_forward.yaml
```

# Executing the DISP-NI container on the sample datasets

** NOTE:: **
With the dataset provided in the Gamma delivery, the GSLCs and GUNW inputs are absent from the archive for space concerns, using remote access instead. You must ensure a .netrc file is present with a valid Earthdata login.

## Running the Forward cases

Change directory into the `DISP_NI_DIR` directory.  

    cd <DISP_NI_DIR>/

### Ionosphere option A

Note: the relative path to the runconfig file must be specified in the docker run command 

    docker run --rm --user $(id -u):$(id -g) \
       --network host \
       --volume $(pwd):/work \
       --volume $HOME/.netrc:/home/mamba/.netrc:ro \
       opera-adt/disp-nisar:v0.3.1 disp-nisar run runconfig/runconfig_forward_optionA.yaml

The docker container will output progress messages as it runs, e.g.:

```
mkdir -p failed for path /home/mamba/.cache/matplotlib: [Errno 13] Permission denied: '/home/mamba/.cache/matplotlib'
Matplotlib created a temporary cache directory at /tmp/matplotlib-4covwoco because there was an issue with the default path (/home/mamba/.cache/matplotlib); it is highly recommended to set the MPLCONFIGDIR environment variable to a writable directory, in particular to speed up the import of Matplotlib and to better support multiprocessing.
[INFO|main|L106] 2026-06-23T18:43:02+0000: Creating GSLC mask from /work/scratch/forward_optionA/gslc/NISAR_L2_PR_GSLC_004_151_A_011_4005_DHDH_A_20251108T155041_20251108T155058_X05009_N_P_J_001.h5
[INFO|main|L125] 2026-06-23T18:43:06+0000: GSLC mask created at /work/scratch/forward_optionA/gslc_mask.tif in native CRS
[INFO|main|L144] 2026-06-23T18:43:09+0000: Warping water mask to match GSLC native CRS
[INFO|main|L158] 2026-06-23T18:43:09+0000: Combining water mask and GSLC mask for unwrapping
[INFO|_geometry|L166] 2026-06-23T18:43:09+0000: Reading radar grid from /work/scratch/forward_optionA/gslc/NISAR_L2_PR_GSLC_004_151_A_011_4005_DHDH_A_20251108T155041_20251108T155058_X05009_N_P_J_001.h5
[INFO|_geometry|L178] 2026-06-23T18:43:10+0000: Radar grid CRS: EPSG:32605
[INFO|_geometry|L179] 2026-06-23T18:43:10+0000: Radar grid x: 52750 – 398250
[INFO|_geometry|L180] 2026-06-23T18:43:10+0000: Radar grid y: 1911250 – 2250250
[INFO|_geometry|L191] 2026-06-23T18:43:10+0000: Radar grid WGS84: lon -157.20–-153.97, lat 17.24–20.35
```

Execution time for the small test case on opera-dev-pge (**r6a.4xlarge** at time of writing) was about 0 hours 59 minutes.

**NOTE**: Due to the increased memory consumption used by DISP-NI when running in forward mode, R-family instances (such as r6[a|i].4xlarge) are recommended when running this portion of the Acceptance Test. If the test instance needs to be converted to an R-family instance, contact an OPERA PGE developer. **Also note that for the purpose of the Quality Assurance test, an AMD-based instance type should be utilized.**

When the docker run is finished, `scratch/forward_optionA/` and `output/forward_optionA/` directories will be created.

The output/forward directory will contain the following product files:

```
output/forward_optionA/
output/forward_optionA/
├── [  36M]  20260107_20260119.nc
├── [ 945K]  20260107_20260119.short_wavelength_displacement.png
└── [   54]  compressed_slcs
    └── [ 1.8G]  compressed_20260119_20251108_20260119.h5
```

### Ionosphere option B

Note: the relative path to the runconfig file must be specified in the docker run command 

    docker run --rm --user $(id -u):$(id -g) \
       --network host \
       --volume $(pwd):/work \
       --volume $HOME/.netrc:/home/mamba/.netrc:ro \
       opera-adt/disp-nisar:v0.3.1 disp-nisar run runconfig/runconfig_forward_optionB.yaml

The docker container will output progress messages as it runs, e.g.:

```
mkdir -p failed for path /home/mamba/.cache/matplotlib: [Errno 13] Permission denied: '/home/mamba/.cache/matplotlib'
Matplotlib created a temporary cache directory at /tmp/matplotlib-k4bctmpz because there was an issue with the default path (/home/mamba/.cache/matplotlib); it is highly recommended to set the MPLCONFIGDIR environment variable to a writable directory, in particular to speed up the import of Matplotlib and to better support multiprocessing.
[INFO|main|L106] 2026-06-23T19:43:15+0000: Creating GSLC mask from /work/scratch/forward_optionB/gslc/NISAR_L2_PR_GSLC_004_151_A_011_4005_DHDH_A_20251108T155041_20251108T155058_X05009_N_P_J_001.h5
[INFO|main|L125] 2026-06-23T19:43:19+0000: GSLC mask created at /work/scratch/forward_optionB/gslc_mask.tif in native CRS
[INFO|main|L144] 2026-06-23T19:43:22+0000: Warping water mask to match GSLC native CRS
[INFO|main|L158] 2026-06-23T19:43:22+0000: Combining water mask and GSLC mask for unwrapping
[INFO|_geometry|L166] 2026-06-23T19:43:23+0000: Reading radar grid from /work/scratch/forward_optionB/gslc/NISAR_L2_PR_GSLC_004_151_A_011_4005_DHDH_A_20251108T155041_20251108T155058_X05009_N_P_J_001.h5
[INFO|_geometry|L178] 2026-06-23T19:43:23+0000: Radar grid CRS: EPSG:32605
[INFO|_geometry|L179] 2026-06-23T19:43:23+0000: Radar grid x: 52750 – 398250
[INFO|_geometry|L180] 2026-06-23T19:43:23+0000: Radar grid y: 1911250 – 2250250
[INFO|_geometry|L191] 2026-06-23T19:43:23+0000: Radar grid WGS84: lon -157.20–-153.97, lat 17.24–20.35
```

# WIP BELOW THIS POINT

Execution time for the small test case on opera-dev-pge (**r6a.4xlarge** at time of writing) was about xx hours xx minutes.

**NOTE**: Due to the increased memory consumption used by DISP-NI when running in forward mode, R-family instances (such as r6[a|i].4xlarge) are recommended when running this portion of the Acceptance Test. If the test instance needs to be converted to an R-family instance, contact an OPERA PGE developer. **Also note that for the purpose of the Quality Assurance test, an AMD-based instance type should be utilized.**

When the docker run is finished, `scratch/forward_optionB/`, `scratch/forward_optionB_freqB/` and `output/forward_optionB/` directories will be created.

The output/forward directory will contain the following product files:

```
output/forward_optionB/

```

## Running the Historical case

### Ionosphere option A

Change directory into the `DISP_NI_DIR` directory.  

    cd <DISP_NI_DIR>/

We're now ready to execute the 'historical' DISP-NI Interface. 

Note: the relative path to the runconfig file must be specified in the docker run command 

    docker run --rm --user $(id -u):$(id -g) \
       --network host \
       --volume $(pwd):/work \
       --volume $HOME/.netrc:/home/mamba/.netrc:ro \
       opera-adt/disp-nisar:v0.3.1 disp-nisar run runconfig/runconfig_historical_optionA.yaml

The docker container will output progress messages as it runs, e.g.:

```

```

Execution time for the small test case on opera-dev-pge (**r6a.4xlarge** at time of writing) was about 1 hour 10 minutes.

**NOTE**: Due to the increased memory consumption used by DISP-NI when running in historical mode, R-family instances (such as r6[a|i].4xlarge) are recommended when running this portion of the Acceptance Test. If the test instance needs to be converted to an R-family instance, contact an OPERA PGE developer. **Also note that for the purpose of the Quality Assurance test, an AMD-based instance type should be utilized.**

When the docker run is finished, `scratch/historical_optionA/` and `output/historical_optionA/` directories will be created.

The output/historical directory will contain the following product files:

```
output/historical_optionA/

```

### Ionosphere option B

Change directory into the `DISP_NI_DIR` directory.  

    cd <DISP_NI_DIR>/

We're now ready to execute the 'historical' DISP-NI Interface. 

Note: the relative path to the runconfig file must be specified in the docker run command 

    docker run --rm --user $(id -u):$(id -g) \
       --network host \
       --volume $(pwd):/work \
       --volume $HOME/.netrc:/home/mamba/.netrc:ro \
       opera-adt/disp-nisar:v0.3.1 disp-nisar run runconfig/runconfig_historical_optionB.yaml

The docker container will output progress messages as it runs, e.g.:

```

```

Execution time for the small test case on opera-dev-pge (**r6a.4xlarge** at time of writing) was about xx hours xx minutes.

**NOTE**: Due to the increased memory consumption used by DISP-NI when running in historical mode, R-family instances (such as r6[a|i].4xlarge) are recommended when running this portion of the Acceptance Test. If the test instance needs to be converted to an R-family instance, contact an OPERA PGE developer. **Also note that for the purpose of the Quality Assurance test, an AMD-based instance type should be utilized.**

When the docker run is finished, `scratch/historical_optionB/`, `scratch/historical_optionB_freqB` and `output/historical_optionB/` directories will be created.

The output/historical directory will contain the following product files:

```
output/historical_optionB/

```

# Running the Quality Assurance test
Now that we've successfully executed the SAS container and generated outputs, the last step is to perform a QA check against the expected outputs.

A Python program to compare DISP-NI products generated by DISP-NI-SAS with expected outputs “golden datasets” is included in the Docker image. The disp-nisar application can run a "validate" workflow that accepts two input files: the golden dataset and the test dataset.

The docker command to run this is:

    docker run --rm --user $(id -u):$(id -g) --volume $(pwd):/work \
        opera-adt/disp-nisar:v0.3.1 \
        disp-nisar validate <path to golden dataset> <path to output dataset>

For example, if the SAS was run using the example command above and the result is in the output/ directory, the validation program can be run as as follows:

    docker run --rm --user $(id -u):$(id -g) --volume $(pwd):/work \
        opera-adt/disp-nisar:v0.3.1 \
        disp-nisar validate golden_output/forward/20260107_20260119.nc output/forward/20260107_20260119.nc

    for f in `find golden_output/historical/ -type f -iname '*.nc' | sed 's|^.*/||'`; do docker run --rm --user $(id -u):$(id -g) --volume $(pwd):/work opera-adt/disp-nisar:v0.3.1 disp-nisar validate golden_output/historical/$f output/historical/$f; done

Sample outputs from comparisons: 

<details>
<summary>Forward mode product comparison - Option A</summary>

```
$ docker run --rm --user $(id -u):$(id -g) --volume $(pwd):/work \
>         opera-adt/disp-nisar:v0.3 \
>         disp-nisar validate golden_output/forward_optionA/20260107_20260119.nc output/forward_optionA/20260107_20260119.nc

```

</details>

<details>
<summary>Forward mode product comparison - Option B</summary>

```
$ docker run --rm --user $(id -u):$(id -g) --volume $(pwd):/work \
>         opera-adt/disp-nisar:v0.3 \
>         disp-nisar validate golden_output/forward_optionB/20260107_20260119.nc output/forward_optionB/20260107_20260119.nc

```

</details>

<details>
<summary>Historical mode product comparison - Option A</summary>

```
$ for f in `find golden_output/historical_optionA/ -type f -iname '*.nc' | sed 's|^.*/||'`; do docker run --rm --user $(id -u):$(id -g) --volume $(pwd):/work opera-adt/disp-nisar:v0.3 disp-nisar validate golden_output/historical_optionA/$f output/historical_optionA/$f; done

```

</details>

<details>
<summary>Historical mode product comparison - Option B</summary>

```
$ for f in `find golden_output/historical_optionB/ -type f -iname '*.nc' | sed 's|^.*/||'`; do docker run --rm --user $(id -u):$(id -g) --volume $(pwd):/work opera-adt/disp-nisar:v0.3 disp-nisar validate golden_output/historical_optionB/$f output/historical_optionB/$f; done

```

</details>


For the current delivery, all Option A checks are passing when run on AMD. Option B appears to be outputting `/displacement` layers that are  all NaNs, which seems to match what's coming from the corresponding golden dataset products, but the validation script doesn't like that. ADT was asked for input.