This page contains instructions for performing Acceptance Testing for the DISP-NI Gamma delivery from the OPERA-ADT team. These instructions pertain to the latest version of the Gamma release, currently delivery **v3**. These instructions assume the user has access to the JPL Artifactory-FN, and has Docker installed on their local machine.

**NOTE: For the current delivery, all checks are expected pass when the AT has been run on an AMD-family instance type.**

# Acquiring the DISP-NI Gamma Docker Image

The image is currently hosted on JPL Artifactory-FN, which requires JPL VPN access and JPL credentials. You may also need to be added to the gov.nasa.jpl.opera.adt organization.

Once you have access, the container tarball delivery is available under `general/gov/nasa/jpl/opera/adt/disp_ni/r3/gamma/dockerimg_disp_nisar_gamma.tar`. Sample inputs and outputs are also available under `general/gov/nasa/jpl/opera/adt/disp_ni/r3/gamma/delivery_data_small.tar`. 

Documentation for the current delivery is at `general/gov/nasa/jpl/opera/adt/disp_ni/r3/gamma/documents/`.

Download both images to a location on your local machine. This location will be referred to throughout this instructions as `<DISP_NI_DIR>`

# Loading the image into Docker

The first step in running the DISP-NI image is to load it into Docker via the following command:

    docker load -i <DISP_NI_DIR>/dockerimg_disp_nisar_gamma.tar

This should add a Docker image to your local repository with the tag opera-adt/disp-nisar:v0.3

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

 * Update the `dynamic_ancillary_file_group.algorithm_parameters_file` and `dynamic_ancillary_file_group.algorithm_parameters_file` settings in `<DISP_NI_DIR>/runconfig/runconfig_historical_*.yaml` to point at the version we just copied:

```
     # REQUIRED: Path to file containing SAS algorithm parameters.
     #   Type: string.
     algorithm_parameters_file: runconfig/algorithm_parameters_historical.yaml
     # REQUIRED: Path to file containing SAS algorithm parameters for ionosphere from FreqA/B.
     #   Type: string.
     ionosphere_algorithm_parameters_file: runconfig/algorithm_parameters_ionosphere_historical.yaml
```

 * Update the `dynamic_ancillary_file_group.algorithm_parameters_file` and `dynamic_ancillary_file_group.algorithm_parameters_file` settings in `<DISP_NI_DIR>/runconfig/runconfig_forward_*.yaml` to point at the version we just copied:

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
       opera-adt/disp-nisar:v0.3 disp-nisar run runconfig/runconfig_forward_optionA.yaml

The docker container will output progress messages as it runs, e.g.:

```
mkdir -p failed for path /home/mamba/.cache/matplotlib: [Errno 13] Permission denied: '/home/mamba/.cache/matplotlib'
Matplotlib created a temporary cache directory at /tmp/matplotlib-mw6p052b because there was an issue with the default path (/home/mamba/.cache/matplotlib); it is highly recommended to set the MPLCONFIGDIR environment variable to a writable directory, in particular to speed up the import of Matplotlib and to better support multiprocessing.
Enter your Earthdata Login username: opera_pcm_dev
Enter your Earthdata password:
[INFO|main|L106] 2026-06-17T19:24:54+0000: Creating GSLC mask from /work/scratch/forward_optionA/gslc/NISAR_L2_PR_GSLC_004_151_A_011_4005_DHDH_A_20251108T155041_20251108T155058_X05009_N_P_J_001.h5
[INFO|main|L125] 2026-06-17T19:24:58+0000: GSLC mask created at /work/scratch/forward_optionA/gslc_mask.tif in native CRS
[INFO|main|L144] 2026-06-17T19:25:00+0000: Warping water mask to match GSLC native CRS
[INFO|main|L158] 2026-06-17T19:25:01+0000: Combining water mask and GSLC mask for unwrapping
[INFO|_geometry|L166] 2026-06-17T19:25:01+0000: Reading radar grid from /work/scratch/forward_optionA/gslc/NISAR_L2_PR_GSLC_004_151_A_011_4005_DHDH_A_20251108T155041_20251108T155058_X05009_N_P_J_001.h5
[INFO|_geometry|L178] 2026-06-17T19:25:01+0000: Radar grid CRS: EPSG:32605
[INFO|_geometry|L179] 2026-06-17T19:25:01+0000: Radar grid x: 52750 – 398250
[INFO|_geometry|L180] 2026-06-17T19:25:01+0000: Radar grid y: 1911250 – 2250250
[INFO|_geometry|L191] 2026-06-17T19:25:01+0000: Radar grid WGS84: lon -157.20–-153.97, lat 17.24–20.35
```

Execution time for the small test case on opera-dev-pge (**r6a.4xlarge** at time of writing) was about 1 hour 0 minutes.

**NOTE**: Due to the increased memory consumption used by DISP-NI when running in forward mode, R-family instances (such as r6[a|i].4xlarge) are recommended when running this portion of the Acceptance Test. If the test instance needs to be converted to an R-family instance, contact an OPERA PGE developer. **Also note that for the purpose of the Quality Assurance test, an AMD-based instance type should be utilized.**

When the docker run is finished, `scratch/forward_optionA/` and `output/forward_optionA/` directories will be created.

The output/forward directory will contain the following product files:

```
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
       opera-adt/disp-nisar:v0.3 disp-nisar run runconfig/runconfig_forward_optionB.yaml

The docker container will output progress messages as it runs, e.g.:

```
mkdir -p failed for path /home/mamba/.cache/matplotlib: [Errno 13] Permission denied: '/home/mamba/.cache/matplotlib'
Matplotlib created a temporary cache directory at /tmp/matplotlib-ijlvpt7h because there was an issue with the default path (/home/mamba/.cache/matplotlib); it is highly recommended to set the MPLCONFIGDIR environment variable to a writable directory, in particular to speed up the import of Matplotlib and to better support multiprocessing.
[INFO|main|L106] 2026-06-17T20:29:59+0000: Creating GSLC mask from /work/scratch/forward_optionB/gslc/NISAR_L2_PR_GSLC_004_151_A_011_4005_DHDH_A_20251108T155041_20251108T155058_X05009_N_P_J_001.h5
[INFO|main|L125] 2026-06-17T20:30:03+0000: GSLC mask created at /work/scratch/forward_optionB/gslc_mask.tif in native CRS
[INFO|main|L144] 2026-06-17T20:30:06+0000: Warping water mask to match GSLC native CRS
[INFO|main|L158] 2026-06-17T20:30:07+0000: Combining water mask and GSLC mask for unwrapping
[INFO|_geometry|L166] 2026-06-17T20:30:07+0000: Reading radar grid from /work/scratch/forward_optionB/gslc/NISAR_L2_PR_GSLC_004_151_A_011_4005_DHDH_A_20251108T155041_20251108T155058_X05009_N_P_J_001.h5
[INFO|_geometry|L178] 2026-06-17T20:30:07+0000: Radar grid CRS: EPSG:32605
[INFO|_geometry|L179] 2026-06-17T20:30:07+0000: Radar grid x: 52750 – 398250
[INFO|_geometry|L180] 2026-06-17T20:30:07+0000: Radar grid y: 1911250 – 2250250
[INFO|_geometry|L191] 2026-06-17T20:30:07+0000: Radar grid WGS84: lon -157.20–-153.97, lat 17.24–20.35
```

Execution time for the small test case on opera-dev-pge (**r6a.4xlarge** at time of writing) was about 2 hours 45 minutes.

**NOTE**: Due to the increased memory consumption used by DISP-NI when running in forward mode, R-family instances (such as r6[a|i].4xlarge) are recommended when running this portion of the Acceptance Test. If the test instance needs to be converted to an R-family instance, contact an OPERA PGE developer. **Also note that for the purpose of the Quality Assurance test, an AMD-based instance type should be utilized.**

When the docker run is finished, `scratch/forward_optionB/`, `scratch/forward_optionB_freqB/` and `output/forward_optionB/` directories will be created.

The output/forward directory will contain the following product files:

```
output/forward_optionB/
├── [  24M]  20260107_20260119.nc
├── [  32K]  20260107_20260119.short_wavelength_displacement.png
└── [   54]  compressed_slcs
    └── [ 1.8G]  compressed_20260119_20251108_20260119.h5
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
       opera-adt/disp-nisar:v0.3 disp-nisar run runconfig/runconfig_historical_optionA.yaml

The docker container will output progress messages as it runs, e.g.:

```
mkdir -p failed for path /home/mamba/.cache/matplotlib: [Errno 13] Permission denied: '/home/mamba/.cache/matplotlib'
Matplotlib created a temporary cache directory at /tmp/matplotlib-6h1xpxgn because there was an issue with the default path (/home/mamba/.cache/matplotlib); it is highly recommended to set the MPLCONFIGDIR environment variable to a writable directory, in particular to speed up the import of Matplotlib and to better support multiprocessing.
[INFO|main|L106] 2026-06-18T18:15:32+0000: Creating GSLC mask from /work/scratch/historical_optionA/gslc/NISAR_L2_PR_GSLC_004_151_A_011_4005_DHDH_A_20251108T155041_20251108T155058_X05009_N_P_J_001.h5
[INFO|main|L125] 2026-06-18T18:15:38+0000: GSLC mask created at /work/scratch/historical_optionA/gslc_mask.tif in native CRS
[INFO|main|L144] 2026-06-18T18:15:40+0000: Warping water mask to match GSLC native CRS
[INFO|main|L158] 2026-06-18T18:15:41+0000: Combining water mask and GSLC mask for unwrapping
[INFO|_geometry|L166] 2026-06-18T18:15:41+0000: Reading radar grid from /work/scratch/historical_optionA/gslc/NISAR_L2_PR_GSLC_004_151_A_011_4005_DHDH_A_20251108T155041_20251108T155058_X05009_N_P_J_001.h5
[INFO|_geometry|L178] 2026-06-18T18:15:41+0000: Radar grid CRS: EPSG:32605
[INFO|_geometry|L179] 2026-06-18T18:15:41+0000: Radar grid x: 52750 – 398250
[INFO|_geometry|L180] 2026-06-18T18:15:41+0000: Radar grid y: 1911250 – 2250250
[INFO|_geometry|L191] 2026-06-18T18:15:41+0000: Radar grid WGS84: lon -157.20–-153.97, lat 17.24–20.35
```

Execution time for the small test case on opera-dev-pge (**r6a.4xlarge** at time of writing) was about 1 hour 10 minutes.

**NOTE**: Due to the increased memory consumption used by DISP-NI when running in historical mode, R-family instances (such as r6[a|i].4xlarge) are recommended when running this portion of the Acceptance Test. If the test instance needs to be converted to an R-family instance, contact an OPERA PGE developer. **Also note that for the purpose of the Quality Assurance test, an AMD-based instance type should be utilized.**

When the docker run is finished, `scratch/historical_optionA/` and `output/historical_optionA/` directories will be created.

The output/historical directory will contain the following product files:

```
output/historical_optionA/
├── [  36M]  20251108_20251120.nc
├── [ 938K]  20251108_20251120.short_wavelength_displacement.png
├── [  36M]  20251108_20251202.nc
├── [ 869K]  20251108_20251202.short_wavelength_displacement.png
├── [  36M]  20251108_20251226.nc
├── [ 908K]  20251108_20251226.short_wavelength_displacement.png
├── [  36M]  20251108_20260107.nc
├── [ 960K]  20251108_20260107.short_wavelength_displacement.png
├── [  36M]  20251108_20260119.nc
├── [ 911K]  20251108_20260119.short_wavelength_displacement.png
└── [   54]  compressed_slcs
    └── [ 1.8G]  compressed_20260119_20251108_20260119.h5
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
       opera-adt/disp-nisar:v0.3 disp-nisar run runconfig/runconfig_historical_optionB.yaml

The docker container will output progress messages as it runs, e.g.:

```
mkdir -p failed for path /home/mamba/.cache/matplotlib: [Errno 13] Permission denied: '/home/mamba/.cache/matplotlib'
Matplotlib created a temporary cache directory at /tmp/matplotlib-2mw17wwg because there was an issue with the default path (/home/mamba/.cache/matplotlib); it is highly recommended to set the MPLCONFIGDIR environment variable to a writable directory, in particular to speed up the import of Matplotlib and to better support multiprocessing.
[INFO|main|L106] 2026-06-18T14:59:43+0000: Creating GSLC mask from /work/scratch/historical_optionB/gslc/NISAR_L2_PR_GSLC_004_151_A_011_4005_DHDH_A_20251108T155041_20251108T155058_X05009_N_P_J_001.h5
[INFO|main|L125] 2026-06-18T14:59:49+0000: GSLC mask created at /work/scratch/historical_optionB/gslc_mask.tif in native CRS
[INFO|main|L144] 2026-06-18T14:59:51+0000: Warping water mask to match GSLC native CRS
[INFO|main|L158] 2026-06-18T14:59:52+0000: Combining water mask and GSLC mask for unwrapping
[INFO|_geometry|L166] 2026-06-18T14:59:52+0000: Reading radar grid from /work/scratch/historical_optionB/gslc/NISAR_L2_PR_GSLC_004_151_A_011_4005_DHDH_A_20251108T155041_20251108T155058_X05009_N_P_J_001.h5
[INFO|_geometry|L178] 2026-06-18T14:59:52+0000: Radar grid CRS: EPSG:32605
[INFO|_geometry|L179] 2026-06-18T14:59:52+0000: Radar grid x: 52750 – 398250
[INFO|_geometry|L180] 2026-06-18T14:59:52+0000: Radar grid y: 1911250 – 2250250
[INFO|_geometry|L191] 2026-06-18T14:59:52+0000: Radar grid WGS84: lon -157.20–-153.97, lat 17.24–20.35
```

Execution time for the small test case on opera-dev-pge (**r6a.4xlarge** at time of writing) was about 3 hours 10 minutes.

**NOTE**: Due to the increased memory consumption used by DISP-NI when running in historical mode, R-family instances (such as r6[a|i].4xlarge) are recommended when running this portion of the Acceptance Test. If the test instance needs to be converted to an R-family instance, contact an OPERA PGE developer. **Also note that for the purpose of the Quality Assurance test, an AMD-based instance type should be utilized.**

When the docker run is finished, `scratch/historical_optionB/`, `scratch/historical_optionB_freqB` and `output/historical_optionB/` directories will be created.

The output/historical directory will contain the following product files:

```
output/historical_optionB/
├── [  24M]  20251108_20251120.nc
├── [  34K]  20251108_20251120.short_wavelength_displacement.png
├── [  24M]  20251108_20251202.nc
├── [  31K]  20251108_20251202.short_wavelength_displacement.png
├── [  24M]  20251108_20251226.nc
├── [  34K]  20251108_20251226.short_wavelength_displacement.png
├── [  24M]  20251108_20260107.nc
├── [  43K]  20251108_20260107.short_wavelength_displacement.png
├── [  24M]  20251108_20260119.nc
├── [  41K]  20251108_20260119.short_wavelength_displacement.png
└── [   54]  compressed_slcs
    └── [ 1.8G]  compressed_20260119_20251108_20260119.h5
```

# Running the Quality Assurance test
Now that we've successfully executed the SAS container and generated outputs, the last step is to perform a QA check against the expected outputs.

A Python program to compare DISP-NI products generated by DISP-NI-SAS with expected outputs “golden datasets” is included in the Docker image. The disp-nisar application can run a "validate" workflow that accepts two input files: the golden dataset and the test dataset.

The docker command to run this is:

    docker run --rm --user $(id -u):$(id -g) --volume $(pwd):/work \
        opera-adt/disp-nisar:v0.3 \
        disp-nisar validate <path to golden dataset> <path to output dataset>

For example, if the SAS was run using the example command above and the result is in the output/ directory, the validation program can be run as as follows:

    docker run --rm --user $(id -u):$(id -g) --volume $(pwd):/work \
        opera-adt/disp-nisar:v0.3 \
        disp-nisar validate golden_output/forward/20260107_20260119.nc output/forward/20260107_20260119.nc

    for f in `find golden_output/historical/ -type f -iname '*.nc' | sed 's|^.*/||'`; do docker run --rm --user $(id -u):$(id -g) --volume $(pwd):/work opera-adt/disp-nisar:v0.3 disp-nisar validate golden_output/historical/$f output/historical/$f; done

Sample outputs from comparisons: 

<details>
<summary>Forward mode product comparison - Option A</summary>

```
$ docker run --rm --user $(id -u):$(id -g) --volume $(pwd):/work \
>         opera-adt/disp-nisar:v0.3 \
>         disp-nisar validate golden_output/forward_optionA/20260107_20260119.nc output/forward_optionA/20260107_20260119.nc
mkdir -p failed for path /home/mamba/.cache/matplotlib: [Errno 13] Permission denied: '/home/mamba/.cache/matplotlib'
Matplotlib created a temporary cache directory at /tmp/matplotlib-ez6gefaz because there was an issue with the default path (/home/mamba/.cache/matplotlib); it is highly recommended to set the MPLCONFIGDIR environment variable to a writable directory, in particular to speed up the import of Matplotlib and to better support multiprocessing.
[INFO|validate|L502] 2026-06-17T20:22:52+0000: Comparing HDF5 contents...
[INFO|validate|L285] 2026-06-17T20:22:52+0000: Checking displacement...
[INFO|validate|L336] 2026-06-17T20:22:54+0000: Test nan count: 0/2247979 (0.000%)
[INFO|validate|L337] 2026-06-17T20:22:54+0000: Reference nan count: 0/2247979 (0.000%)
[INFO|validate|L365] 2026-06-17T20:22:56+0000: Mean absolute re-wrapped phase error: 0.00000 rad
[INFO|validate|L366] 2026-06-17T20:22:56+0000: Max absolute re-wrapped phase error: 0.00000 rad
[INFO|validate|L370] 2026-06-17T20:22:56+0000: Non-congruent pixel count: 0/2247979 (0.000%)
[INFO|validate|L194] 2026-06-17T20:22:57+0000: Checking connected component labels...
[INFO|validate|L225] 2026-06-17T20:22:58+0000: Test unwrapped area: 2247979/31469184 (7.143%)
[INFO|validate|L226] 2026-06-17T20:22:58+0000: Reference unwrapped area: 2247979/31469184 (7.143%)
[INFO|validate|L227] 2026-06-17T20:22:58+0000: Intersection/Reference: 2247979/2247979 (100.000%)
[INFO|validate|L228] 2026-06-17T20:22:58+0000: Intersection/Union: 2247979/2247979 (100.000%)
[INFO|validate|L414] 2026-06-17T20:23:06+0000: /identification/product_version: b'0.4' vs. b'0.4'
[INFO|validate|L414] 2026-06-17T20:23:06+0000: /identification/processing_start_datetime: b'2026-06-15 20:35:16' vs. b'2026-06-17 19:24:54'
[INFO|validate|L414] 2026-06-17T20:23:06+0000: /metadata/disp_nisar_software_version: b'0.3.0.post1.dev0+g4e9fdc61b.d20260615' vs. b'0.3.0.post1.dev0+g4e9fdc61b.d20260615'
[INFO|validate|L414] 2026-06-17T20:23:06+0000: /metadata/dolphin_software_version: b'0.42.7' vs. b'0.42.7'
[INFO|validate|L414] 2026-06-17T20:23:06+0000: /metadata/pge_runconfig: b"input_file_group:\n  # REQUIRED: list of paths to GSLC files.\n  #   Type: array.\n  gslc_file_list:\n    - /work/scratch/forward_optionA/gslc/NISAR_L2_PR_GSLC_004_151_A_011_4005_DHDH_A_20251108T155041_20251108T155058_X05009_N_P_J_001.h5\n    - /work/scratch/forward_optionA/gslc/NISAR_L2_PR_GSLC_005_151_A_011_4005_DHDH_A_20251120T155041_20251120T155058_X05009_N_P_J_001.h5\n    - /work/scratch/forward_optionA/gslc/NISAR_L2_PR_GSLC_006_151_A_011_4005_DHDH_A_20251202T155042_20251202T155059_X05009_N_P_J_001.h5\n    - /work/scratch/forward_optionA/gslc/NISAR_L2_PR_GSLC_008_151_A_011_4005_DHDH_A_20251226T155043_20251226T155100_X05009_N_P_J_001.h5\n    - /work/scratch/forward_optionA/gslc/NISAR_L2_PR_GSLC_009_151_A_011_4005_DHDH_A_20260107T155044_20260107T155100_X05010_N_P_J_001.h5\n    - /work/scratch/forward_optionA/gslc/NISAR_L2_PR_GSLC_010_151_A_011_4005_DHDH_A_20260119T155044_20260119T155101_X05010_N_P_J_001.h5\n  # REQUIRED: Frame ID of the gslcs contained in `gslc_file_list`.\n  #   Type: integer | null.\n  frame_id: 26410\n  # REQUIRED: Frequency in which gslcs are acquired.\n  #   Type: string.\n  frequency: frequencyA\n  # REQUIRED: Polarization of the gslcs contained in `gslc_file_list`.\n  #   Type: string.\n  polarization: HH\n  # (For FORWARD/'Catch up' HISTORICAL processing mode) last processed date for the frame. If\n  #   provided, the SAS will only output products whose secondary datetime is *after*\n  #   `last_processed`. Otherwise, the SAS will output all products.\n  #   Type: string | null.\n  last_processed: '2026-01-08T00:00:00'\n  # When the input does not match OPERA-burst naming (e.g. NISAR), split each input frame into\n  #   this many azimuth blocks and process each block as a synthetic burst. Default 1 = no\n  #   splitting.\n  #   Type: integer.\n  azimuth_blocks: 6\n  # Halo (input rows) on each side of an azimuth block. Default: max(half_window_y,\n  #   similarity_search_radius * stride_y, (corr_window_y // 2) * stride_y) + 5.\n  #   Type: integer | null.\n  halo_rows:\ndynamic_ancillary_file_group:\n  # REQUIRED: Path to file containing SAS algorithm parameters.\n  #   Type: string.\n  algorithm_parameters_file: config_files/algorithm_parameters_forward.yaml\n  # Path to file containing SAS algorithm parameters for ionosphere from FreqA/B.\n  #   Type: string | null.\n  ionosphere_algorithm_parameters_file: \n    config_files/algorithm_parameters_ionosphere_forward.yaml\n  # Optional Byte mask file used to ignore low correlation/bad data (e.g water mask).\n  #   Convention is 0 for no data/invalid, and 1 for good data. Dtype must be uint8.\n  #   Type: string | null.\n  mask_file: dynamic_ancillary_files/water_mask.vrt\n  # Path to the DEM file covering full frame. If none provided, corrections using DEM are\n  #   skipped.\n  #   Type: string | null.\n  dem_file: dynamic_ancillary_files/dem.vrt\n  # REQUIRED: List of paths to GUNW files for ionosphere, SET and static geometry layers.\n  #   Type: array.\n  gunw_files:\n    - /work/scratch/forward_optionA/gunw/NISAR_L2_PR_GUNW_004_151_A_011_005_4000_SH_20251108T155041_20251108T155058_20251120T155041_20251120T155058_X05010_N_P_J_001.h5\n    - /work/scratch/forward_optionA/gunw/NISAR_L2_PR_GUNW_005_151_A_011_006_4000_SH_20251120T155041_20251120T155058_20251202T155042_20251202T155059_X05010_N_P_J_001.h5\n    - /work/scratch/forward_optionA/gunw/NISAR_L2_PR_GUNW_006_151_A_011_008_4000_SH_20251202T155042_20251202T155059_20251226T155043_20251226T155100_X05010_N_P_J_001.h5\n    - /work/scratch/forward_optionA/gunw/NISAR_L2_PR_GUNW_008_151_A_011_009_4000_SH_20251226T155043_20251226T155100_20260107T155044_20260107T155100_X05010_N_P_J_001.h5\n    - /work/scratch/forward_optionA/gunw/NISAR_L2_PR_GUNW_009_151_A_011_010_4000_SH_20260107T155044_20260107T155100_20260119T155044_20260119T155101_X05010_N_P_J_001.h5\n  # List of paths to troposphere weather model files (1 per date). If none provided,\n  #   troposphere corrections are skipped.\n  #   Type: array | null.\n  troposphere_files:\nstatic_ancillary_file_group:\n  # JSON file containing frame-specific algorithm parameters to override the defaults passed\n  #   in the `algorithm_parameters.yaml`.\n  #   Type: string | null.\n  algorithm_parameters_overrides_json: \n    static_ancillary_files/opera-disp-nisar-algorithm-parameters-overrides.json\n  # JSON file containing the mapping from frame_id to bounds information.\n  #   Type: string | null.\n  frame_to_bounds_json: \n    static_ancillary_files/opera-nisar-disp-0.1.0-frame-to-bounds.json\n  # JSON file containing list of reference date changes for each frame.\n  #   Type: string | null.\n  reference_date_database_json: \n    static_ancillary_files/opera-disp-nisar-reference-dates-dummy.json\nprimary_executable:\n  # Product type of the PGE.\n  #   Type: string.\n  #   Options: ['DISP_NISAR_FORWARD', 'DISP_NISAR_HISTORICAL'].\n  product_type: DISP_NISAR_FORWARD\nproduct_path_group:\n  # REQUIRED: Directory where PGE will place results.\n  #   Type: string.\n  product_path: output/forward_optionA\n  # Path to the scratch directory.\n  #   Type: string.\n  scratch_path: scratch/forward_optionA\n  # Path to the SAS output directory.\n  #   Type: string.\n  sas_output_path: output/forward_optionA\n  # Version of the product, in <major>.<minor> format.\n  #   Type: string.\n  product_version: '0.4'\n  # Whether the SAS should output and save the Compressed SLCs in addition to the standard\n  #   product output.\n  #   Type: boolean.\n  save_compressed_slc: true\nworker_settings:\n  # Whether to use GPU for processing (if available).\n  #   Type: boolean.\n  gpu_enabled: false\n  # Number of threads to use per worker. This sets the OMP_NUM_THREADS environment variable in\n  #   each python process.\n  #   Type: integer.\n  threads_per_worker: 2\n  # If processing separate spatial bursts, number of bursts to run in parallel for wrapped-\n  #   phase-estimation. For large, single-swath SLC stacks (e.g. UAVSAR, NISAR), this sets the\n  #   number of chunks processed in parallel during phase linking.\n  #   Type: integer.\n  n_parallel_bursts: 6\n  # Size (rows, columns) of blocks of data to load at a time.\n  #   Type: array.\n  block_shape:\n    - 1024\n    - 1024\n# Path to the output log file in addition to logging to stderr.\n#   Type: string | null.\nlog_file: scratch/forward/log_sas.log\n" vs. b"input_file_group:\n  # REQUIRED: list of paths to GSLC files.\n  #   Type: array.\n  gslc_file_list:\n    - /work/scratch/forward_optionA/gslc/NISAR_L2_PR_GSLC_004_151_A_011_4005_DHDH_A_20251108T155041_20251108T155058_X05009_N_P_J_001.h5\n    - /work/scratch/forward_optionA/gslc/NISAR_L2_PR_GSLC_005_151_A_011_4005_DHDH_A_20251120T155041_20251120T155058_X05009_N_P_J_001.h5\n    - /work/scratch/forward_optionA/gslc/NISAR_L2_PR_GSLC_006_151_A_011_4005_DHDH_A_20251202T155042_20251202T155059_X05009_N_P_J_001.h5\n    - /work/scratch/forward_optionA/gslc/NISAR_L2_PR_GSLC_008_151_A_011_4005_DHDH_A_20251226T155043_20251226T155100_X05009_N_P_J_001.h5\n    - /work/scratch/forward_optionA/gslc/NISAR_L2_PR_GSLC_009_151_A_011_4005_DHDH_A_20260107T155044_20260107T155100_X05010_N_P_J_001.h5\n    - /work/scratch/forward_optionA/gslc/NISAR_L2_PR_GSLC_010_151_A_011_4005_DHDH_A_20260119T155044_20260119T155101_X05010_N_P_J_001.h5\n  # REQUIRED: Frame ID of the gslcs contained in `gslc_file_list`.\n  #   Type: integer | null.\n  frame_id: 26410\n  # REQUIRED: Frequency in which gslcs are acquired.\n  #   Type: string.\n  frequency: frequencyA\n  # REQUIRED: Polarization of the gslcs contained in `gslc_file_list`.\n  #   Type: string.\n  polarization: HH\n  # (For FORWARD/'Catch up' HISTORICAL processing mode) last processed date for the frame. If\n  #   provided, the SAS will only output products whose secondary datetime is *after*\n  #   `last_processed`. Otherwise, the SAS will output all products.\n  #   Type: string | null.\n  last_processed: '2026-01-08T00:00:00'\n  # When the input does not match OPERA-burst naming (e.g. NISAR), split each input frame into\n  #   this many azimuth blocks and process each block as a synthetic burst. Default 1 = no\n  #   splitting.\n  #   Type: integer.\n  azimuth_blocks: 6\n  # Halo (input rows) on each side of an azimuth block. Default: max(half_window_y,\n  #   similarity_search_radius * stride_y, (corr_window_y // 2) * stride_y) + 5.\n  #   Type: integer | null.\n  halo_rows:\ndynamic_ancillary_file_group:\n  # REQUIRED: Path to file containing SAS algorithm parameters.\n  #   Type: string.\n  algorithm_parameters_file: runconfig/algorithm_parameters_forward.yaml\n  # Path to file containing SAS algorithm parameters for ionosphere from FreqA/B.\n  #   Type: string | null.\n  ionosphere_algorithm_parameters_file: \n    runconfig/algorithm_parameters_ionosphere_forward.yaml\n  # Optional Byte mask file used to ignore low correlation/bad data (e.g water mask).\n  #   Convention is 0 for no data/invalid, and 1 for good data. Dtype must be uint8.\n  #   Type: string | null.\n  mask_file: dynamic_ancillary_files/water_mask.vrt\n  # Path to the DEM file covering full frame. If none provided, corrections using DEM are\n  #   skipped.\n  #   Type: string | null.\n  dem_file: dynamic_ancillary_files/dem.vrt\n  # REQUIRED: List of paths to GUNW files for ionosphere, SET and static geometry layers.\n  #   Type: array.\n  gunw_files:\n    - /work/scratch/forward_optionA/gunw/NISAR_L2_PR_GUNW_004_151_A_011_005_4000_SH_20251108T155041_20251108T155058_20251120T155041_20251120T155058_X05010_N_P_J_001.h5\n    - /work/scratch/forward_optionA/gunw/NISAR_L2_PR_GUNW_005_151_A_011_006_4000_SH_20251120T155041_20251120T155058_20251202T155042_20251202T155059_X05010_N_P_J_001.h5\n    - /work/scratch/forward_optionA/gunw/NISAR_L2_PR_GUNW_006_151_A_011_008_4000_SH_20251202T155042_20251202T155059_20251226T155043_20251226T155100_X05010_N_P_J_001.h5\n    - /work/scratch/forward_optionA/gunw/NISAR_L2_PR_GUNW_008_151_A_011_009_4000_SH_20251226T155043_20251226T155100_20260107T155044_20260107T155100_X05010_N_P_J_001.h5\n    - /work/scratch/forward_optionA/gunw/NISAR_L2_PR_GUNW_009_151_A_011_010_4000_SH_20260107T155044_20260107T155100_20260119T155044_20260119T155101_X05010_N_P_J_001.h5\n  # List of paths to troposphere weather model files (1 per date). If none provided,\n  #   troposphere corrections are skipped.\n  #   Type: array | null.\n  troposphere_files:\nstatic_ancillary_file_group:\n  # JSON file containing frame-specific algorithm parameters to override the defaults passed\n  #   in the `algorithm_parameters.yaml`.\n  #   Type: string | null.\n  algorithm_parameters_overrides_json: \n    static_ancillary_files/opera-disp-nisar-algorithm-parameters-overrides.json\n  # JSON file containing the mapping from frame_id to bounds information.\n  #   Type: string | null.\n  frame_to_bounds_json: \n    static_ancillary_files/opera-nisar-disp-0.1.0-frame-to-bounds.json\n  # JSON file containing list of reference date changes for each frame.\n  #   Type: string | null.\n  reference_date_database_json: \n    static_ancillary_files/opera-disp-nisar-reference-dates-dummy.json\nprimary_executable:\n  # Product type of the PGE.\n  #   Type: string.\n  #   Options: ['DISP_NISAR_FORWARD', 'DISP_NISAR_HISTORICAL'].\n  product_type: DISP_NISAR_FORWARD\nproduct_path_group:\n  # REQUIRED: Directory where PGE will place results.\n  #   Type: string.\n  product_path: output/forward_optionA\n  # Path to the scratch directory.\n  #   Type: string.\n  scratch_path: scratch/forward_optionA\n  # Path to the SAS output directory.\n  #   Type: string.\n  sas_output_path: output/forward_optionA\n  # Version of the product, in <major>.<minor> format.\n  #   Type: string.\n  product_version: '0.4'\n  # Whether the SAS should output and save the Compressed SLCs in addition to the standard\n  #   product output.\n  #   Type: boolean.\n  save_compressed_slc: true\nworker_settings:\n  # Whether to use GPU for processing (if available).\n  #   Type: boolean.\n  gpu_enabled: false\n  # Number of threads to use per worker. This sets the OMP_NUM_THREADS environment variable in\n  #   each python process.\n  #   Type: integer.\n  threads_per_worker: 2\n  # If processing separate spatial bursts, number of bursts to run in parallel for wrapped-\n  #   phase-estimation. For large, single-swath SLC stacks (e.g. UAVSAR, NISAR), this sets the\n  #   number of chunks processed in parallel during phase linking.\n  #   Type: integer.\n  n_parallel_bursts: 6\n  # Size (rows, columns) of blocks of data to load at a time.\n  #   Type: array.\n  block_shape:\n    - 1024\n    - 1024\n# Path to the output log file in addition to logging to stderr.\n#   Type: string | null.\nlog_file: scratch/forward_optionA/log_sas.log\n"
[INFO|validate|L414] 2026-06-17T20:23:06+0000: /metadata/dolphin_workflow_config: b"input_options:\n  # If passing HDF5/NetCDF files, subdataset to use from CSLC files. .\n  #   Type: string | null.\n  subdataset: /science/LSAR/GSLC/grids/frequencyA/HH\n  # Format of dates contained in CSLC filenames.\n  #   Type: string.\n  cslc_date_fmt: '%Y%m%d'\n  # Radar wavelength (in meters) of the transmitted data. used to convert the units in the\n  #   rasters in `timeseries/` to from radians to meters. If None and sensor is not\n  #   recognized, outputs remain in radians.\n  #   Type: number | null.\n  wavelength: 0.2419632429378531\n  # When the input does not match OPERA-burst naming (e.g. NISAR), split each input frame into\n  #   this many azimuth blocks and process each block as a synthetic burst. Default 1 = no\n  #   splitting.\n  #   Type: integer.\n  azimuth_blocks: 6\n  # Halo (input rows) on each side of an azimuth block. Default: max(half_window_y,\n  #   similarity_search_radius * stride_y, (corr_window_y // 2) * stride_y) + 5.\n  #   Type: integer | null.\n  halo_rows:\n# Mask file used to ignore low correlation/bad data (e.g water mask). Convention is 0 for no\n#   data/invalid, and 1 for good data. Dtype must be uint8.\n#   Type: string | null.\nmask_file: /work/scratch/forward_optionA/water_gslc_combined_mask.tif\n# Name of sub-directory to use for writing output files.\n#   Type: string.\nwork_directory: /work/scratch/forward_optionA\n# Don't resolve filepaths that are given as relative to be absolute.\n#   Type: boolean.\nkeep_paths_relative: false\nworker_settings:\n  # Whether to use GPU for processing (if available).\n  #   Type: boolean.\n  gpu_enabled: false\n  # Number of threads to use per worker. This sets the OMP_NUM_THREADS environment variable in\n  #   each python process.\n  #   Type: integer.\n  threads_per_worker: 2\n  # If processing separate spatial bursts, number of bursts to run in parallel for wrapped-\n  #   phase-estimation. For large, single-swath SLC stacks (e.g. UAVSAR, NISAR), this sets the\n  #   number of chunks processed in parallel during phase linking.\n  #   Type: integer.\n  n_parallel_bursts: 6\n  # Size (rows, columns) of blocks of data to load at a time.\n  #   Type: array.\n  block_shape:\n    - 1024\n    - 1024\n# Path to output log file (in addition to logging to `stderr`). Default logs to\n#   `dolphin.log` within `work_directory`.\n#   Type: string | null.\nlog_file: scratch/forward/log_sas.log\n# REQUIRED: list of CSLC files, or newline-delimited file containing list of CSLC files.\n#   Type: array.\ncslc_file_list:\n  - /work/scratch/forward_optionA/gslc/NISAR_L2_PR_GSLC_004_151_A_011_4005_DHDH_A_20251108T155041_20251108T155058_X05009_N_P_J_001.h5\n  - /work/scratch/forward_optionA/gslc/NISAR_L2_PR_GSLC_005_151_A_011_4005_DHDH_A_20251120T155041_20251120T155058_X05009_N_P_J_001.h5\n  - /work/scratch/forward_optionA/gslc/NISAR_L2_PR_GSLC_006_151_A_011_4005_DHDH_A_20251202T155042_20251202T155059_X05009_N_P_J_001.h5\n  - /work/scratch/forward_optionA/gslc/NISAR_L2_PR_GSLC_008_151_A_011_4005_DHDH_A_20251226T155043_20251226T155100_X05009_N_P_J_001.h5\n  - /work/scratch/forward_optionA/gslc/NISAR_L2_PR_GSLC_009_151_A_011_4005_DHDH_A_20260107T155044_20260107T155100_X05010_N_P_J_001.h5\n  - /work/scratch/forward_optionA/gslc/NISAR_L2_PR_GSLC_010_151_A_011_4005_DHDH_A_20260119T155044_20260119T155101_X05010_N_P_J_001.h5\noutput_options:\n  strides:\n    # Decimation factor (stride) in the y/row direction.\n    #   Type: integer.\n    y: 12\n    # Decimation factor (stride) in the x/column direction.\n    #   Type: integer.\n    x: 12\n  # EPSG code of desired output products (for geocoded SLCs only). If None, uses the most\n  #   common projection of the input data.\n  #   Type: integer | null.\n  epsg: 32605\n  # Area of interest: [left, bottom, right, top] coordinates. e.g.\n  #   `bbox=[-150.2,65.0,-150.1,65.5]`.\n  #   Type: array | null.\n  bounds:\n    - 55440.0\n    - 1914480.0\n    - 395280.0\n    - 2247840.0\n  # EPSG code for the `bounds` or `bounds_wkt` coordinates, if specified.\n  #   Type: integer | null.\n  bounds_epsg: 32605\n  # Area of interest as a simple Polygon in well-known-text (WKT) format. Can pass a string,\n  #   or a `.wkt` filename containing the Polygon text.\n  #   Type: string | null.\n  bounds_wkt:\n  # Options for `create_dataset` with h5py.\n  #   Type: object.\n  hdf5_creation_options:\n    chunks:\n      - 128\n      - 128\n    compression: gzip\n    compression_opts: 4\n    shuffle: true\n  # GDAL creation options for GeoTIFF files.\n  #   Type: array.\n  gtiff_creation_options:\n    - COMPRESS=lzw\n    - ZLEVEL=4\n    - BIGTIFF=yes\n    - TILED=yes\n    - INTERLEAVE=band\n    - BLOCKXSIZE=128\n    - BLOCKYSIZE=128\n  # Whether to add overviews to the output GeoTIFF files. This will increase file size, but\n  #   can be useful for visualizing the data with web mapping tools. See\n  #   https://gdal.org/programs/gdaladdo.html for more.\n  #   Type: boolean.\n  add_overviews: false\n  # List of overview levels to create (if `add_overviews=True`).\n  #   Type: array.\n  overview_levels:\n    - 4\n    - 8\n    - 16\n    - 32\n    - 64\n  # Specify an extra reference datetime in UTC. Adding this lets you to create and unwrap two\n  #   single reference networks; the later resets at the given date (e.g. for a large\n  #   earthquake event). If passing strings, formats accepted are YYYY-MM-\n  #   DD[T]HH:MM[:SS[.ffffff]][Z or []HH[:]MM], or YYYY-MM-DD.\n  #   Type: string | null.\n  extra_reference_date:\nps_options:\n  # Amplitude dispersion threshold to consider a pixel a PS.\n  #   Type: number.\n  amp_dispersion_threshold: 0.15\n# Paths to existing Amplitude Dispersion file (1 per SLC region) for PS update calculation.\n#   If none provided, computed using the input SLC stack.\n#   Type: array.\namplitude_dispersion_files: []\n# Paths to an existing Amplitude Mean files (1 per SLC region) for PS update calculation. If\n#   none provided, computed using the input SLC stack.\n#   Type: array.\namplitude_mean_files: []\n# Paths to layover/shadow binary masks, where 0 indicates a pixel in layover/shadow, 1 is a\n#   good pixel. If none provided, no masking is performed for layover/shadow.\n#   Type: array.\nlayover_shadow_mask_files:\n  - /work/scratch/forward_optionA/geometry/layover_shadow_mask.tif\nphase_linking:\n  # Size of the ministack for sequential estimator.\n  #   Type: integer.\n  ministack_size: 100\n  # Maximum number of compressed images to use in sequential estimator. If there are more\n  #   ministacks than this, the earliest CCSLCs will be left out of the later stacks. .\n  #   Type: integer.\n  max_num_compressed: 100\n  # Index of the SLC to use as interferogram reference after phase linking. If not set, uses\n  #   the CompressedSlcPlan default.\n  #   Type: integer | null.\n  output_reference_idx: 0\n  half_window:\n    # Half window size (in pixels) for y direction.\n    #   Type: integer.\n    y: 12\n    # Half window size (in pixels) for x direction.\n    #   Type: integer.\n    x: 12\n  # Use EVD on the coherence instead of using the EMI algorithm.\n  #   Type: boolean.\n  use_evd: false\n  # Beta regularization parameter for correlation matrix inversion. 0 is no regularization.\n  #   Type: number.\n  beta: 0.0\n  # Snap correlation values in the coherence matrix below this value to 0.\n  #   Type: number.\n  zero_correlation_threshold: 0.0\n  # Method for finding SHPs during phase linking.\n  #   Type: string.\n  #   Options: ['glrt', 'ks', 'rect', 'rect'].\n  shp_method: glrt\n  # Significance level (probability of false alarm) for SHP tests. Lower numbers include more\n  #   pixels within the multilook window during covariance estimation.\n  #   Type: number.\n  shp_alpha: 0.001\n  # If True, pixels labeled as PS will get set to NaN during phase linking to avoid summing\n  #   their phase. Default of False means that the SHP algorithm will decide if a pixel should\n  #   be included, regardless of its PS label.\n  #   Type: boolean.\n  mask_input_ps: false\n  # StBAS parameter to include only nearest-N interferograms forphase linking. A\n  #   `baseline_lag` of `n` will only include the closest`n` interferograms. `baseline_line`\n  #   must be positive.\n  #   Type: integer | null.\n  baseline_lag:\n  # Plan for creating Compressed SLCs during phase linking.\n  #   Type: string.\n  #   Options: ['always_first', 'first_per_ministack', 'last_per_ministack'].\n  compressed_slc_plan: last_per_ministack\n  # Write out (and stitch, if processing multiple geocoded bursts) rasters containing the\n  #   Cramer-Rao Lower Bound (CRLB) estimates.\n  #   Type: boolean.\n  write_crlb: false\n  # Write out (and stitch, if processing multiple geocoded bursts) rasters containing the\n  #   sequential closure phase from the nearest-3 triplets in the coherence matrix.\n  #   Type: boolean.\n  write_closure_phase: false\ninterferogram_network:\n  # For single-reference network: Index of the reference image in the network.\n  #   Type: integer | null.\n  reference_idx:\n  # Max `n` to form the nearest-`n` interferograms by index.\n  #   Type: integer | null.\n  max_bandwidth:\n  # Maximum temporal baseline of interferograms.\n  #   Type: integer | null.\n  max_temporal_baseline:\n  # For manual-index network: list of (ref_idx, sec_idx) defining the interferograms to form.\n  #   Type: array | null.\n  indexes:\n    -   - -2\n        - -1\n    -   - -3\n        - -1\n    -   - -4\n        - -1\n    -   - -3\n        - -2\n    -   - -4\n        - -2\n    -   - -4\n        - -3\n    -   - -5\n        - -1\n    -   - -5\n        - -2\n    -   - -5\n        - -3\n    -   - -5\n        - -2\nunwrap_options:\n  # Whether to run the unwrapping step after wrapped phase estimation.\n  #   Type: boolean.\n  run_unwrap: true\n  # Whether to run Goldstein filtering step on wrapped interferogram.\n  #   Type: boolean.\n  run_goldstein: false\n  # Whether to run interpolation step on wrapped interferogram.\n  #   Type: boolean.\n  run_interpolation: true\n  # Phase unwrapping method.\n  #   Type: string.\n  #   Options: ['snaphu', 'icu', 'phass', 'spurt', 'whirlwind'].\n  unwrap_method: snaphu\n  # Number of interferograms to unwrap in parallel. ``-1`` (default) auto-selects based on the\n  #   unwrap method: ``1`` for snaphu/spurt (which already parallelise internally  snaphu\n  #   over tiles, spurt over solver workers), and ``max(1, cpu_count // 4)`` for whirlwind\n  #   (its MCF Amdahl-saturates around 4 threads per IG, so concurrency gives a ~2x wall-clock\n  #   speedup at no per-IG cost).\n  #   Type: integer.\n  n_parallel_jobs: 4\n  # Set wrapped phase/correlation to 0 where mask is 0 before unwrapping. .\n  #   Type: boolean.\n  zero_where_masked: false\n  preprocess_options:\n    # Adaptive phase (Goldstein) filter exponent parameter.\n    #   Type: number.\n    alpha: 0.5\n    # (for interpolation) Maximum radius to find scatterers.\n    #   Type: integer.\n    max_radius: 150\n    # Threshold on the sliding-window correlation to use for masking+interpolation.Pixels with\n    #   less than this value are replaced by a weighted combination of neighboring pixels.\n    #   Type: number.\n    interpolation_cor_threshold: 0.01\n    # Threshold on the phase similarity to use for masking+interpolation. Pixels with less than\n    #   this value are replaced by a weighted combination of neighboring pixels.\n    #   Type: number.\n    interpolation_similarity_threshold: 0.1\n    # (for interpolation) Set the pixels where we have masked + interpolated data to have 0\n    #   correlation for the unwrapper. If False, the interpolated pixels keep their old\n    #   correlation. If True, the behavior can be unwrapper dependent (the unwrapper may choose\n    #   to skip over these pixels when solving).\n    #   Type: boolean.\n    zero_correlation_where_interpolating: false\n  snaphu_options:\n    # Number of tiles to split the inputs into using SNAPHU's internal tiling.\n    #   Type: array.\n    ntiles:\n      - 5\n      - 5\n    # Amount of tile overlap (in pixels) along the (row, col) directions.\n    #   Type: array.\n    tile_overlap:\n      - 300\n      - 300\n    # Number of tiles to unwrap in parallel for each interferogram.\n    #   Type: integer.\n    n_parallel_tiles: 5\n    # Initialization method for SNAPHU.\n    #   Type: string.\n    #   Options: ['mcf', 'mst'].\n    init_method: mcf\n    # Statistical cost mode method for SNAPHU.\n    #   Type: string.\n    #   Options: ['defo', 'smooth'].\n    cost: smooth\n    # If True, after unwrapping with multiple tiles, an additional post-processing unwrapping\n    #   step is performed to re-optimize the unwrapped phase using a single tile.\n    #   Type: boolean.\n    single_tile_reoptimize: true\n  tophu_options:\n    # Number of tiles to split the inputs into.\n    #   Type: array.\n    ntiles:\n      - 1\n      - 1\n    # Extra multilook factor to use for the coarse unwrap.\n    #   Type: array.\n    downsample_factor:\n      - 1\n      - 1\n    # Initialization method for SNAPHU.\n    #   Type: string.\n    #   Options: ['mcf', 'mst'].\n    init_method: mcf\n    # Statistical cost mode method for SNAPHU.\n    #   Type: string.\n    #   Options: ['defo', 'smooth'].\n    cost: smooth\n  spurt_options:\n    # Temporal coherence to pick pixels used on an irregular grid.\n    #   Type: number.\n    temporal_coherence_threshold: 0.7\n    # Similarity to pick pixels used on an irregular grid. Any pixel with similarity above\n    #   `similarity_threshold` *or* above the temporal coherence threshold is chosen.\n    #   Type: number.\n    similarity_threshold: 0.5\n    # After running spurt, interpolate the values that were masked during unwrapping (which are\n    #   otherwise left as nan).\n    #   Type: boolean.\n    run_ambiguity_interpolation: true\n    general_settings:\n      # Tile up data spatially.\n      #   Type: boolean.\n      use_tiles: true\n    tiler_settings:\n      # Maximum number of tiles allowed.\n      #   Type: integer.\n      max_tiles: 25\n      # Number of points used for determining tiles based on density.\n      #   Type: integer.\n      target_points_for_generation: 120000\n      # Target points per tile when generating tiles.\n      #   Type: integer.\n      target_points_per_tile: 1400000\n      # Dilation factor of non-overlapping tiles. 0.05 would lead to 5 percent dilation of the\n      #   tile.\n      #   Type: number.\n      dilation_factor: 0.04\n    solver_settings:\n      # Number of workers for temporal unwrapping in parallel. Set value to <=0 to let workflow\n      #   use default workers (ncpus - 1).\n      #   Type: integer.\n      t_worker_count: 16\n      # Number of workers for spatial unwrapping in parallel. Set value to <=0 to let workflow use\n      #   (ncpus - 1).\n      #   Type: integer.\n      s_worker_count: 3\n      # Temporal unwrapping operations over spatial links are performed in batches and each batch\n      #   is solved in parallel.\n      #   Type: integer.\n      links_per_batch: 150000\n      # Temporal unwrapping costs.\n      #   Type: string.\n      #   Options: ['constant', 'distance', 'centroid'].\n      t_cost_type: distance\n      # Scale factor used to compute edge costs for temporal unwrapping.\n      #   Type: number.\n      t_cost_scale: 100.0\n      # Spatial unwrapping costs.\n      #   Type: string.\n      #   Options: ['constant', 'distance', 'centroid'].\n      s_cost_type: constant\n      # Scale factor used to compute edge costs for spatial unwrapping.\n      #   Type: number.\n      s_cost_scale: 100.0\n      # Number of tiles to process in parallel. Set to 0 for all tiles.\n      #   Type: integer.\n      num_parallel_tiles: 1\n    merger_settings:\n      # Minimum number of overlap pixels to be considered valid.\n      #   Type: integer.\n      min_overlap_points: 25\n      # Currently, only 'dirichlet' is supported.\n      #   Type: dirichlet.\n      method: dirichlet\n      # Method used to estimate bulk offset between tiles.\n      #   Type: string.\n      #   Options: ['integer', 'L2'].\n      bulk_method: L2\n      # Number of interferograms to merge in one batch. Use zero to merge all interferograms in a\n      #   single batch.\n      #   Type: integer.\n      num_parallel_ifgs: 21\n  whirlwind_options:\n    # Threads for ww's internal rayon pool. ``None`` = let ww use whatever\n    #   ``WHIRLWIND_NUM_THREADS`` / ``RAYON_NUM_THREADS`` is set externally (e.g. via\n    #   SLURM/``taskset``), falling back to all CPUs. The pool is *shared* across the\n    #   ``n_parallel_jobs`` concurrent unwraps, so the effective per-IG share is ``num_threads /\n    #   n_parallel_jobs``.\n    #   Type: integer | null.\n    num_threads:\n    # Enable the spiral PS interpolation pre-pass: every valid pixel with coherence below\n    #   ``interp_cutoff`` is filled from nearby high-coherence pixels before unwrapping.\n    #   Type: boolean.\n    interpolate: false\n    # Coherence below which a valid pixel is interpolated.\n    #   Type: number.\n    interp_cutoff: 0.5\n    # Nearest high-coherence pixels averaged per interpolated pixel.\n    #   Type: integer.\n    interp_num_neighbors: 20\n    # Maximum search radius (pixels) for the spiral neighbor search.\n    #   Type: integer.\n    interp_max_radius: 51\n    # Minimum search radius (pixels); closer neighbors are skipped.\n    #   Type: integer.\n    interp_min_radius: 0\n    # Gaussian distance-weighting falloff for the neighbor average.\n    #   Type: number.\n    interp_alpha: 0.75\n    # Connected-component boundary threshold in raw cost units. Larger makes more boundaries and\n    #   smaller, safer components.\n    #   Type: integer.\n    cost_threshold: 50\n    # Set ``cost_threshold`` from a Gaussian-equivalent noise level (~3.5 reproduces the default\n    #   50). Higher is stricter (more boundaries). Takes precedence over ``cost_threshold`` and\n    #   ``conncomp_cycle_prob``.\n    #   Type: number | null.\n    conncomp_sigma:\n    # Set ``cost_threshold`` from a target per-edge one-cycle-correction probability (~2.4e-4\n    #   matches the default). Lower is stricter. Overridden by ``conncomp_sigma`` if both are\n    #   set.\n    #   Type: number | null.\n    conncomp_cycle_prob:\n    # Discard connected components smaller than this many pixels.\n    #   Type: integer.\n    min_size_px: 100\n    # Maximum number of connected components to keep (largest first).\n    #   Type: integer.\n    max_ncomps: 1024\ntimeseries_options:\n  # Whether to run the inversion step after unwrapping, if more than  a single-reference\n  #   network is used.\n  #   Type: boolean.\n  run_inversion: true\n  # Norm to use during timeseries inversion.\n  #   Type: string.\n  #   Options: ['L1', 'L2'].\n  method: L1\n  # Reference point (row, col) used if performing a time series inversion. If not provided, a\n  #   point will be selected from a consistent connected component with low amplitude\n  #   dispersion.\n  #   Type: array | null.\n  reference_point:\n  # Run the velocity estimation from the phase time series.\n  #   Type: boolean.\n  run_velocity: false\n  # If providing a mask file, whether to apply the mask to the timeseries. If True, the time\n  #   series rasters will zero out pixels labeled as 0 in the mask file.\n  #   Type: boolean.\n  apply_mask_to_timeseries: false\n  # Pixels with correlation below this value will be masked out.\n  #   Type: number.\n  correlation_threshold: 0.0\n  # Size (rows, columns) of blocks of data to load at a time. 3D dimension is number of\n  #   interferograms (during inversion) and number of SLC dates (during velocity fitting).\n  #   Type: array.\n  block_shape:\n    - 256\n    - 256\n  # Number of parallel blocks to process at once.\n  #   Type: integer.\n  num_parallel_blocks: 4\ncorrection_options:\n  ionosphere_files: []\n  geometry_files:\n    - /work/scratch/forward_optionA/geometry/incidence_angle.tif\n    - /work/scratch/forward_optionA/geometry/los_east.tif\n    - /work/scratch/forward_optionA/geometry/los_north.tif\n  dem_file: dynamic_ancillary_files/dem.vrt\nsubdataset: /science/LSAR/GSLC/grids/frequencyA/HH\nrecommended_temporal_coherence_threshold: 0.6\nrecommended_similarity_threshold: 0.3\nrecommended_use_conncomp: false\nspatial_wavelength_cutoff: 30000.0\nbrowse_image_vmin_vmax:\n  - -0.05\n  - 0.05\nnum_parallel_products: 4\nforward_mode_network_size: 4\n" vs. b"input_options:\n  # If passing HDF5/NetCDF files, subdataset to use from CSLC files. .\n  #   Type: string | null.\n  subdataset: /science/LSAR/GSLC/grids/frequencyA/HH\n  # Format of dates contained in CSLC filenames.\n  #   Type: string.\n  cslc_date_fmt: '%Y%m%d'\n  # Radar wavelength (in meters) of the transmitted data. used to convert the units in the\n  #   rasters in `timeseries/` to from radians to meters. If None and sensor is not\n  #   recognized, outputs remain in radians.\n  #   Type: number | null.\n  wavelength: 0.2419632429378531\n  # When the input does not match OPERA-burst naming (e.g. NISAR), split each input frame into\n  #   this many azimuth blocks and process each block as a synthetic burst. Default 1 = no\n  #   splitting.\n  #   Type: integer.\n  azimuth_blocks: 6\n  # Halo (input rows) on each side of an azimuth block. Default: max(half_window_y,\n  #   similarity_search_radius * stride_y, (corr_window_y // 2) * stride_y) + 5.\n  #   Type: integer | null.\n  halo_rows:\n# Mask file used to ignore low correlation/bad data (e.g water mask). Convention is 0 for no\n#   data/invalid, and 1 for good data. Dtype must be uint8.\n#   Type: string | null.\nmask_file: /work/scratch/forward_optionA/water_gslc_combined_mask.tif\n# Name of sub-directory to use for writing output files.\n#   Type: string.\nwork_directory: /work/scratch/forward_optionA\n# Don't resolve filepaths that are given as relative to be absolute.\n#   Type: boolean.\nkeep_paths_relative: false\nworker_settings:\n  # Whether to use GPU for processing (if available).\n  #   Type: boolean.\n  gpu_enabled: false\n  # Number of threads to use per worker. This sets the OMP_NUM_THREADS environment variable in\n  #   each python process.\n  #   Type: integer.\n  threads_per_worker: 2\n  # If processing separate spatial bursts, number of bursts to run in parallel for wrapped-\n  #   phase-estimation. For large, single-swath SLC stacks (e.g. UAVSAR, NISAR), this sets the\n  #   number of chunks processed in parallel during phase linking.\n  #   Type: integer.\n  n_parallel_bursts: 6\n  # Size (rows, columns) of blocks of data to load at a time.\n  #   Type: array.\n  block_shape:\n    - 1024\n    - 1024\n# Path to output log file (in addition to logging to `stderr`). Default logs to\n#   `dolphin.log` within `work_directory`.\n#   Type: string | null.\nlog_file: scratch/forward_optionA/log_sas.log\n# REQUIRED: list of CSLC files, or newline-delimited file containing list of CSLC files.\n#   Type: array.\ncslc_file_list:\n  - /work/scratch/forward_optionA/gslc/NISAR_L2_PR_GSLC_004_151_A_011_4005_DHDH_A_20251108T155041_20251108T155058_X05009_N_P_J_001.h5\n  - /work/scratch/forward_optionA/gslc/NISAR_L2_PR_GSLC_005_151_A_011_4005_DHDH_A_20251120T155041_20251120T155058_X05009_N_P_J_001.h5\n  - /work/scratch/forward_optionA/gslc/NISAR_L2_PR_GSLC_006_151_A_011_4005_DHDH_A_20251202T155042_20251202T155059_X05009_N_P_J_001.h5\n  - /work/scratch/forward_optionA/gslc/NISAR_L2_PR_GSLC_008_151_A_011_4005_DHDH_A_20251226T155043_20251226T155100_X05009_N_P_J_001.h5\n  - /work/scratch/forward_optionA/gslc/NISAR_L2_PR_GSLC_009_151_A_011_4005_DHDH_A_20260107T155044_20260107T155100_X05010_N_P_J_001.h5\n  - /work/scratch/forward_optionA/gslc/NISAR_L2_PR_GSLC_010_151_A_011_4005_DHDH_A_20260119T155044_20260119T155101_X05010_N_P_J_001.h5\noutput_options:\n  strides:\n    # Decimation factor (stride) in the y/row direction.\n    #   Type: integer.\n    y: 12\n    # Decimation factor (stride) in the x/column direction.\n    #   Type: integer.\n    x: 12\n  # EPSG code of desired output products (for geocoded SLCs only). If None, uses the most\n  #   common projection of the input data.\n  #   Type: integer | null.\n  epsg: 32605\n  # Area of interest: [left, bottom, right, top] coordinates. e.g.\n  #   `bbox=[-150.2,65.0,-150.1,65.5]`.\n  #   Type: array | null.\n  bounds:\n    - 55440.0\n    - 1914480.0\n    - 395280.0\n    - 2247840.0\n  # EPSG code for the `bounds` or `bounds_wkt` coordinates, if specified.\n  #   Type: integer | null.\n  bounds_epsg: 32605\n  # Area of interest as a simple Polygon in well-known-text (WKT) format. Can pass a string,\n  #   or a `.wkt` filename containing the Polygon text.\n  #   Type: string | null.\n  bounds_wkt:\n  # Options for `create_dataset` with h5py.\n  #   Type: object.\n  hdf5_creation_options:\n    chunks:\n      - 128\n      - 128\n    compression: gzip\n    compression_opts: 4\n    shuffle: true\n  # GDAL creation options for GeoTIFF files.\n  #   Type: array.\n  gtiff_creation_options:\n    - COMPRESS=lzw\n    - ZLEVEL=4\n    - BIGTIFF=yes\n    - TILED=yes\n    - INTERLEAVE=band\n    - BLOCKXSIZE=128\n    - BLOCKYSIZE=128\n  # Whether to add overviews to the output GeoTIFF files. This will increase file size, but\n  #   can be useful for visualizing the data with web mapping tools. See\n  #   https://gdal.org/programs/gdaladdo.html for more.\n  #   Type: boolean.\n  add_overviews: false\n  # List of overview levels to create (if `add_overviews=True`).\n  #   Type: array.\n  overview_levels:\n    - 4\n    - 8\n    - 16\n    - 32\n    - 64\n  # Specify an extra reference datetime in UTC. Adding this lets you to create and unwrap two\n  #   single reference networks; the later resets at the given date (e.g. for a large\n  #   earthquake event). If passing strings, formats accepted are YYYY-MM-\n  #   DD[T]HH:MM[:SS[.ffffff]][Z or []HH[:]MM], or YYYY-MM-DD.\n  #   Type: string | null.\n  extra_reference_date:\nps_options:\n  # Amplitude dispersion threshold to consider a pixel a PS.\n  #   Type: number.\n  amp_dispersion_threshold: 0.15\n# Paths to existing Amplitude Dispersion file (1 per SLC region) for PS update calculation.\n#   If none provided, computed using the input SLC stack.\n#   Type: array.\namplitude_dispersion_files: []\n# Paths to an existing Amplitude Mean files (1 per SLC region) for PS update calculation. If\n#   none provided, computed using the input SLC stack.\n#   Type: array.\namplitude_mean_files: []\n# Paths to layover/shadow binary masks, where 0 indicates a pixel in layover/shadow, 1 is a\n#   good pixel. If none provided, no masking is performed for layover/shadow.\n#   Type: array.\nlayover_shadow_mask_files:\n  - /work/scratch/forward_optionA/geometry/layover_shadow_mask.tif\nphase_linking:\n  # Size of the ministack for sequential estimator.\n  #   Type: integer.\n  ministack_size: 100\n  # Maximum number of compressed images to use in sequential estimator. If there are more\n  #   ministacks than this, the earliest CCSLCs will be left out of the later stacks. .\n  #   Type: integer.\n  max_num_compressed: 100\n  # Index of the SLC to use as interferogram reference after phase linking. If not set, uses\n  #   the CompressedSlcPlan default.\n  #   Type: integer | null.\n  output_reference_idx: 0\n  half_window:\n    # Half window size (in pixels) for y direction.\n    #   Type: integer.\n    y: 12\n    # Half window size (in pixels) for x direction.\n    #   Type: integer.\n    x: 12\n  # Use EVD on the coherence instead of using the EMI algorithm.\n  #   Type: boolean.\n  use_evd: false\n  # Beta regularization parameter for correlation matrix inversion. 0 is no regularization.\n  #   Type: number.\n  beta: 0.0\n  # Snap correlation values in the coherence matrix below this value to 0.\n  #   Type: number.\n  zero_correlation_threshold: 0.0\n  # Method for finding SHPs during phase linking.\n  #   Type: string.\n  #   Options: ['glrt', 'ks', 'rect', 'rect'].\n  shp_method: glrt\n  # Significance level (probability of false alarm) for SHP tests. Lower numbers include more\n  #   pixels within the multilook window during covariance estimation.\n  #   Type: number.\n  shp_alpha: 0.001\n  # If True, pixels labeled as PS will get set to NaN during phase linking to avoid summing\n  #   their phase. Default of False means that the SHP algorithm will decide if a pixel should\n  #   be included, regardless of its PS label.\n  #   Type: boolean.\n  mask_input_ps: false\n  # StBAS parameter to include only nearest-N interferograms forphase linking. A\n  #   `baseline_lag` of `n` will only include the closest`n` interferograms. `baseline_line`\n  #   must be positive.\n  #   Type: integer | null.\n  baseline_lag:\n  # Plan for creating Compressed SLCs during phase linking.\n  #   Type: string.\n  #   Options: ['always_first', 'first_per_ministack', 'last_per_ministack'].\n  compressed_slc_plan: last_per_ministack\n  # Write out (and stitch, if processing multiple geocoded bursts) rasters containing the\n  #   Cramer-Rao Lower Bound (CRLB) estimates.\n  #   Type: boolean.\n  write_crlb: false\n  # Write out (and stitch, if processing multiple geocoded bursts) rasters containing the\n  #   sequential closure phase from the nearest-3 triplets in the coherence matrix.\n  #   Type: boolean.\n  write_closure_phase: false\ninterferogram_network:\n  # For single-reference network: Index of the reference image in the network.\n  #   Type: integer | null.\n  reference_idx:\n  # Max `n` to form the nearest-`n` interferograms by index.\n  #   Type: integer | null.\n  max_bandwidth:\n  # Maximum temporal baseline of interferograms.\n  #   Type: integer | null.\n  max_temporal_baseline:\n  # For manual-index network: list of (ref_idx, sec_idx) defining the interferograms to form.\n  #   Type: array | null.\n  indexes:\n    -   - -2\n        - -1\n    -   - -3\n        - -1\n    -   - -4\n        - -1\n    -   - -3\n        - -2\n    -   - -4\n        - -2\n    -   - -4\n        - -3\n    -   - -5\n        - -1\n    -   - -5\n        - -2\n    -   - -5\n        - -3\n    -   - -5\n        - -2\nunwrap_options:\n  # Whether to run the unwrapping step after wrapped phase estimation.\n  #   Type: boolean.\n  run_unwrap: true\n  # Whether to run Goldstein filtering step on wrapped interferogram.\n  #   Type: boolean.\n  run_goldstein: false\n  # Whether to run interpolation step on wrapped interferogram.\n  #   Type: boolean.\n  run_interpolation: true\n  # Phase unwrapping method.\n  #   Type: string.\n  #   Options: ['snaphu', 'icu', 'phass', 'spurt', 'whirlwind'].\n  unwrap_method: snaphu\n  # Number of interferograms to unwrap in parallel. ``-1`` (default) auto-selects based on the\n  #   unwrap method: ``1`` for snaphu/spurt (which already parallelise internally  snaphu\n  #   over tiles, spurt over solver workers), and ``max(1, cpu_count // 4)`` for whirlwind\n  #   (its MCF Amdahl-saturates around 4 threads per IG, so concurrency gives a ~2x wall-clock\n  #   speedup at no per-IG cost).\n  #   Type: integer.\n  n_parallel_jobs: 4\n  # Set wrapped phase/correlation to 0 where mask is 0 before unwrapping. .\n  #   Type: boolean.\n  zero_where_masked: false\n  preprocess_options:\n    # Adaptive phase (Goldstein) filter exponent parameter.\n    #   Type: number.\n    alpha: 0.5\n    # (for interpolation) Maximum radius to find scatterers.\n    #   Type: integer.\n    max_radius: 150\n    # Threshold on the sliding-window correlation to use for masking+interpolation.Pixels with\n    #   less than this value are replaced by a weighted combination of neighboring pixels.\n    #   Type: number.\n    interpolation_cor_threshold: 0.01\n    # Threshold on the phase similarity to use for masking+interpolation. Pixels with less than\n    #   this value are replaced by a weighted combination of neighboring pixels.\n    #   Type: number.\n    interpolation_similarity_threshold: 0.1\n    # (for interpolation) Set the pixels where we have masked + interpolated data to have 0\n    #   correlation for the unwrapper. If False, the interpolated pixels keep their old\n    #   correlation. If True, the behavior can be unwrapper dependent (the unwrapper may choose\n    #   to skip over these pixels when solving).\n    #   Type: boolean.\n    zero_correlation_where_interpolating: false\n  snaphu_options:\n    # Number of tiles to split the inputs into using SNAPHU's internal tiling.\n    #   Type: array.\n    ntiles:\n      - 5\n      - 5\n    # Amount of tile overlap (in pixels) along the (row, col) directions.\n    #   Type: array.\n    tile_overlap:\n      - 300\n      - 300\n    # Number of tiles to unwrap in parallel for each interferogram.\n    #   Type: integer.\n    n_parallel_tiles: 5\n    # Initialization method for SNAPHU.\n    #   Type: string.\n    #   Options: ['mcf', 'mst'].\n    init_method: mcf\n    # Statistical cost mode method for SNAPHU.\n    #   Type: string.\n    #   Options: ['defo', 'smooth'].\n    cost: smooth\n    # If True, after unwrapping with multiple tiles, an additional post-processing unwrapping\n    #   step is performed to re-optimize the unwrapped phase using a single tile.\n    #   Type: boolean.\n    single_tile_reoptimize: true\n  tophu_options:\n    # Number of tiles to split the inputs into.\n    #   Type: array.\n    ntiles:\n      - 1\n      - 1\n    # Extra multilook factor to use for the coarse unwrap.\n    #   Type: array.\n    downsample_factor:\n      - 1\n      - 1\n    # Initialization method for SNAPHU.\n    #   Type: string.\n    #   Options: ['mcf', 'mst'].\n    init_method: mcf\n    # Statistical cost mode method for SNAPHU.\n    #   Type: string.\n    #   Options: ['defo', 'smooth'].\n    cost: smooth\n  spurt_options:\n    # Temporal coherence to pick pixels used on an irregular grid.\n    #   Type: number.\n    temporal_coherence_threshold: 0.7\n    # Similarity to pick pixels used on an irregular grid. Any pixel with similarity above\n    #   `similarity_threshold` *or* above the temporal coherence threshold is chosen.\n    #   Type: number.\n    similarity_threshold: 0.5\n    # After running spurt, interpolate the values that were masked during unwrapping (which are\n    #   otherwise left as nan).\n    #   Type: boolean.\n    run_ambiguity_interpolation: true\n    general_settings:\n      # Tile up data spatially.\n      #   Type: boolean.\n      use_tiles: true\n    tiler_settings:\n      # Maximum number of tiles allowed.\n      #   Type: integer.\n      max_tiles: 25\n      # Number of points used for determining tiles based on density.\n      #   Type: integer.\n      target_points_for_generation: 120000\n      # Target points per tile when generating tiles.\n      #   Type: integer.\n      target_points_per_tile: 1400000\n      # Dilation factor of non-overlapping tiles. 0.05 would lead to 5 percent dilation of the\n      #   tile.\n      #   Type: number.\n      dilation_factor: 0.04\n    solver_settings:\n      # Number of workers for temporal unwrapping in parallel. Set value to <=0 to let workflow\n      #   use default workers (ncpus - 1).\n      #   Type: integer.\n      t_worker_count: 16\n      # Number of workers for spatial unwrapping in parallel. Set value to <=0 to let workflow use\n      #   (ncpus - 1).\n      #   Type: integer.\n      s_worker_count: 3\n      # Temporal unwrapping operations over spatial links are performed in batches and each batch\n      #   is solved in parallel.\n      #   Type: integer.\n      links_per_batch: 150000\n      # Temporal unwrapping costs.\n      #   Type: string.\n      #   Options: ['constant', 'distance', 'centroid'].\n      t_cost_type: distance\n      # Scale factor used to compute edge costs for temporal unwrapping.\n      #   Type: number.\n      t_cost_scale: 100.0\n      # Spatial unwrapping costs.\n      #   Type: string.\n      #   Options: ['constant', 'distance', 'centroid'].\n      s_cost_type: constant\n      # Scale factor used to compute edge costs for spatial unwrapping.\n      #   Type: number.\n      s_cost_scale: 100.0\n      # Number of tiles to process in parallel. Set to 0 for all tiles.\n      #   Type: integer.\n      num_parallel_tiles: 1\n    merger_settings:\n      # Minimum number of overlap pixels to be considered valid.\n      #   Type: integer.\n      min_overlap_points: 25\n      # Currently, only 'dirichlet' is supported.\n      #   Type: dirichlet.\n      method: dirichlet\n      # Method used to estimate bulk offset between tiles.\n      #   Type: string.\n      #   Options: ['integer', 'L2'].\n      bulk_method: L2\n      # Number of interferograms to merge in one batch. Use zero to merge all interferograms in a\n      #   single batch.\n      #   Type: integer.\n      num_parallel_ifgs: 21\n  whirlwind_options:\n    # Threads for ww's internal rayon pool. ``None`` = let ww use whatever\n    #   ``WHIRLWIND_NUM_THREADS`` / ``RAYON_NUM_THREADS`` is set externally (e.g. via\n    #   SLURM/``taskset``), falling back to all CPUs. The pool is *shared* across the\n    #   ``n_parallel_jobs`` concurrent unwraps, so the effective per-IG share is ``num_threads /\n    #   n_parallel_jobs``.\n    #   Type: integer | null.\n    num_threads:\n    # Enable the spiral PS interpolation pre-pass: every valid pixel with coherence below\n    #   ``interp_cutoff`` is filled from nearby high-coherence pixels before unwrapping.\n    #   Type: boolean.\n    interpolate: false\n    # Coherence below which a valid pixel is interpolated.\n    #   Type: number.\n    interp_cutoff: 0.5\n    # Nearest high-coherence pixels averaged per interpolated pixel.\n    #   Type: integer.\n    interp_num_neighbors: 20\n    # Maximum search radius (pixels) for the spiral neighbor search.\n    #   Type: integer.\n    interp_max_radius: 51\n    # Minimum search radius (pixels); closer neighbors are skipped.\n    #   Type: integer.\n    interp_min_radius: 0\n    # Gaussian distance-weighting falloff for the neighbor average.\n    #   Type: number.\n    interp_alpha: 0.75\n    # Connected-component boundary threshold in raw cost units. Larger makes more boundaries and\n    #   smaller, safer components.\n    #   Type: integer.\n    cost_threshold: 50\n    # Set ``cost_threshold`` from a Gaussian-equivalent noise level (~3.5 reproduces the default\n    #   50). Higher is stricter (more boundaries). Takes precedence over ``cost_threshold`` and\n    #   ``conncomp_cycle_prob``.\n    #   Type: number | null.\n    conncomp_sigma:\n    # Set ``cost_threshold`` from a target per-edge one-cycle-correction probability (~2.4e-4\n    #   matches the default). Lower is stricter. Overridden by ``conncomp_sigma`` if both are\n    #   set.\n    #   Type: number | null.\n    conncomp_cycle_prob:\n    # Discard connected components smaller than this many pixels.\n    #   Type: integer.\n    min_size_px: 100\n    # Maximum number of connected components to keep (largest first).\n    #   Type: integer.\n    max_ncomps: 1024\ntimeseries_options:\n  # Whether to run the inversion step after unwrapping, if more than  a single-reference\n  #   network is used.\n  #   Type: boolean.\n  run_inversion: true\n  # Norm to use during timeseries inversion.\n  #   Type: string.\n  #   Options: ['L1', 'L2'].\n  method: L1\n  # Reference point (row, col) used if performing a time series inversion. If not provided, a\n  #   point will be selected from a consistent connected component with low amplitude\n  #   dispersion.\n  #   Type: array | null.\n  reference_point:\n  # Run the velocity estimation from the phase time series.\n  #   Type: boolean.\n  run_velocity: false\n  # If providing a mask file, whether to apply the mask to the timeseries. If True, the time\n  #   series rasters will zero out pixels labeled as 0 in the mask file.\n  #   Type: boolean.\n  apply_mask_to_timeseries: false\n  # Pixels with correlation below this value will be masked out.\n  #   Type: number.\n  correlation_threshold: 0.0\n  # Size (rows, columns) of blocks of data to load at a time. 3D dimension is number of\n  #   interferograms (during inversion) and number of SLC dates (during velocity fitting).\n  #   Type: array.\n  block_shape:\n    - 256\n    - 256\n  # Number of parallel blocks to process at once.\n  #   Type: integer.\n  num_parallel_blocks: 4\ncorrection_options:\n  ionosphere_files: []\n  geometry_files:\n    - /work/scratch/forward_optionA/geometry/incidence_angle.tif\n    - /work/scratch/forward_optionA/geometry/los_east.tif\n    - /work/scratch/forward_optionA/geometry/los_north.tif\n  dem_file: dynamic_ancillary_files/dem.vrt\nsubdataset: /science/LSAR/GSLC/grids/frequencyA/HH\nrecommended_temporal_coherence_threshold: 0.6\nrecommended_similarity_threshold: 0.3\nrecommended_use_conncomp: false\nspatial_wavelength_cutoff: 30000.0\nbrowse_image_vmin_vmax:\n  - -0.05\n  - 0.05\nnum_parallel_products: 4\nforward_mode_network_size: 4\n"
[INFO|validate|L506] 2026-06-17T20:23:06+0000: Checking geospatial metadata...
[INFO|validate|L512] 2026-06-17T20:23:06+0000: Files golden_output/forward_optionA/20260107_20260119.nc and output/forward_optionA/20260107_20260119.nc match.
```

</details>

<details>
<summary>Forward mode product comparison - Option B</summary>

```
$ docker run --rm --user $(id -u):$(id -g) --volume $(pwd):/work \
>         opera-adt/disp-nisar:v0.3 \
>         disp-nisar validate golden_output/forward_optionB/20260107_20260119.nc output/forward_optionB/20260107_20260119.nc
mkdir -p failed for path /home/mamba/.cache/matplotlib: [Errno 13] Permission denied: '/home/mamba/.cache/matplotlib'
Matplotlib created a temporary cache directory at /tmp/matplotlib-qrcygm0n because there was an issue with the default path (/home/mamba/.cache/matplotlib); it is highly recommended to set the MPLCONFIGDIR environment variable to a writable directory, in particular to speed up the import of Matplotlib and to better support multiprocessing.
[INFO|validate|L502] 2026-06-18T18:06:52+0000: Comparing HDF5 contents...
[INFO|validate|L285] 2026-06-18T18:06:52+0000: Checking displacement...
[INFO|validate|L336] 2026-06-18T18:06:55+0000: Test nan count: 2247979/2247979 (100.000%)
[INFO|validate|L337] 2026-06-18T18:06:55+0000: Reference nan count: 2247979/2247979 (100.000%)
Traceback (most recent call last):
  File "/opt/conda/bin/disp-nisar", line 6, in <module>
    sys.exit(cli_app())
             ^^^^^^^^^
  File "/opt/conda/lib/python3.12/site-packages/click/core.py", line 1524, in __call__
    return self.main(*args, **kwargs)
           ^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/opt/conda/lib/python3.12/site-packages/click/core.py", line 1445, in main
    rv = self.invoke(ctx)
         ^^^^^^^^^^^^^^^^
  File "/opt/conda/lib/python3.12/site-packages/click/core.py", line 1912, in invoke
    return _process_result(sub_ctx.command.invoke(sub_ctx))
                           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/opt/conda/lib/python3.12/site-packages/click/core.py", line 1308, in invoke
    return ctx.invoke(self.callback, **ctx.params)
           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/opt/conda/lib/python3.12/site-packages/click/core.py", line 877, in invoke
    return callback(*args, **kwargs)
           ^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/opt/conda/lib/python3.12/site-packages/disp_nisar/cli/validate.py", line 15, in validate
    compare(golden, test, data_dset)
  File "/opt/conda/lib/python3.12/site-packages/disp_nisar/validate.py", line 504, in compare
    compare_groups(hf_g, hf_t)
  File "/opt/conda/lib/python3.12/site-packages/disp_nisar/validate.py", line 82, in compare_groups
    _validate_displacement(
  File "/opt/conda/lib/python3.12/site-packages/disp_nisar/validate.py", line 347, in _validate_displacement
    raise ValidationError(errmsg)
disp_nisar.validate.ValidationError: displacement dataset '/displacement' failed validation: too many nan values (1.0 > 0.01)
```

</details>

# WIP BEYOND THIS POINT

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
++ find golden_output/historical_optionB/ -type f -iname '*.nc'
++ sed 's|^.*/||'
+ for f in `find golden_output/historical_optionB/ -type f -iname '*.nc' | sed 's|^.*/||'`
++ id -u
++ id -g
++ pwd
+ docker run --rm --user 77744:1000 --volume /data/tmp/tmp.5wiSmUToFS:/work opera-adt/disp-nisar:v0.3 disp-nisar validate golden_output/historical_optionB/20251108_20260107.nc output/historical_optionB/20251108_20260107.nc
mkdir -p failed for path /home/mamba/.cache/matplotlib: [Errno 13] Permission denied: '/home/mamba/.cache/matplotlib'
Matplotlib created a temporary cache directory at /tmp/matplotlib-xqg0ge56 because there was an issue with the default path (/home/mamba/.cache/matplotlib); it is highly recommended to set the MPLCONFIGDIR environment variable to a writable directory, in particular to speed up the import of Matplotlib and to better support multiprocessing.
[INFO|validate|L502] 2026-06-18T18:07:45+0000: Comparing HDF5 contents...
[INFO|validate|L285] 2026-06-18T18:07:45+0000: Checking displacement...
[INFO|validate|L336] 2026-06-18T18:07:47+0000: Test nan count: 2187536/2187536 (100.000%)
[INFO|validate|L337] 2026-06-18T18:07:47+0000: Reference nan count: 2187536/2187536 (100.000%)
Traceback (most recent call last):
  File "/opt/conda/bin/disp-nisar", line 6, in <module>
    sys.exit(cli_app())
             ^^^^^^^^^
  File "/opt/conda/lib/python3.12/site-packages/click/core.py", line 1524, in __call__
    return self.main(*args, **kwargs)
           ^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/opt/conda/lib/python3.12/site-packages/click/core.py", line 1445, in main
    rv = self.invoke(ctx)
         ^^^^^^^^^^^^^^^^
  File "/opt/conda/lib/python3.12/site-packages/click/core.py", line 1912, in invoke
    return _process_result(sub_ctx.command.invoke(sub_ctx))
                           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/opt/conda/lib/python3.12/site-packages/click/core.py", line 1308, in invoke
    return ctx.invoke(self.callback, **ctx.params)
           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/opt/conda/lib/python3.12/site-packages/click/core.py", line 877, in invoke
    return callback(*args, **kwargs)
           ^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/opt/conda/lib/python3.12/site-packages/disp_nisar/cli/validate.py", line 15, in validate
    compare(golden, test, data_dset)
  File "/opt/conda/lib/python3.12/site-packages/disp_nisar/validate.py", line 504, in compare
    compare_groups(hf_g, hf_t)
  File "/opt/conda/lib/python3.12/site-packages/disp_nisar/validate.py", line 82, in compare_groups
    _validate_displacement(
  File "/opt/conda/lib/python3.12/site-packages/disp_nisar/validate.py", line 347, in _validate_displacement
    raise ValidationError(errmsg)
disp_nisar.validate.ValidationError: displacement dataset '/displacement' failed validation: too many nan values (1.0 > 0.01)
+ for f in `find golden_output/historical_optionB/ -type f -iname '*.nc' | sed 's|^.*/||'`
++ id -u
++ id -g
++ pwd
+ docker run --rm --user 77744:1000 --volume /data/tmp/tmp.5wiSmUToFS:/work opera-adt/disp-nisar:v0.3 disp-nisar validate golden_output/historical_optionB/20251108_20251226.nc output/historical_optionB/20251108_20251226.nc
mkdir -p failed for path /home/mamba/.cache/matplotlib: [Errno 13] Permission denied: '/home/mamba/.cache/matplotlib'
Matplotlib created a temporary cache directory at /tmp/matplotlib-u5i8213p because there was an issue with the default path (/home/mamba/.cache/matplotlib); it is highly recommended to set the MPLCONFIGDIR environment variable to a writable directory, in particular to speed up the import of Matplotlib and to better support multiprocessing.
[INFO|validate|L502] 2026-06-18T18:07:51+0000: Comparing HDF5 contents...
[INFO|validate|L285] 2026-06-18T18:07:51+0000: Checking displacement...
[INFO|validate|L336] 2026-06-18T18:07:53+0000: Test nan count: 2236664/2236664 (100.000%)
[INFO|validate|L337] 2026-06-18T18:07:53+0000: Reference nan count: 2236664/2236664 (100.000%)
Traceback (most recent call last):
  File "/opt/conda/bin/disp-nisar", line 6, in <module>
    sys.exit(cli_app())
             ^^^^^^^^^
  File "/opt/conda/lib/python3.12/site-packages/click/core.py", line 1524, in __call__
    return self.main(*args, **kwargs)
           ^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/opt/conda/lib/python3.12/site-packages/click/core.py", line 1445, in main
    rv = self.invoke(ctx)
         ^^^^^^^^^^^^^^^^
  File "/opt/conda/lib/python3.12/site-packages/click/core.py", line 1912, in invoke
    return _process_result(sub_ctx.command.invoke(sub_ctx))
                           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/opt/conda/lib/python3.12/site-packages/click/core.py", line 1308, in invoke
    return ctx.invoke(self.callback, **ctx.params)
           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/opt/conda/lib/python3.12/site-packages/click/core.py", line 877, in invoke
    return callback(*args, **kwargs)
           ^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/opt/conda/lib/python3.12/site-packages/disp_nisar/cli/validate.py", line 15, in validate
    compare(golden, test, data_dset)
  File "/opt/conda/lib/python3.12/site-packages/disp_nisar/validate.py", line 504, in compare
    compare_groups(hf_g, hf_t)
  File "/opt/conda/lib/python3.12/site-packages/disp_nisar/validate.py", line 82, in compare_groups
    _validate_displacement(
  File "/opt/conda/lib/python3.12/site-packages/disp_nisar/validate.py", line 347, in _validate_displacement
    raise ValidationError(errmsg)
disp_nisar.validate.ValidationError: displacement dataset '/displacement' failed validation: too many nan values (1.0 > 0.01)
+ for f in `find golden_output/historical_optionB/ -type f -iname '*.nc' | sed 's|^.*/||'`
++ id -u
++ id -g
++ pwd
+ docker run --rm --user 77744:1000 --volume /data/tmp/tmp.5wiSmUToFS:/work opera-adt/disp-nisar:v0.3 disp-nisar validate golden_output/historical_optionB/20251108_20251202.nc output/historical_optionB/20251108_20251202.nc
mkdir -p failed for path /home/mamba/.cache/matplotlib: [Errno 13] Permission denied: '/home/mamba/.cache/matplotlib'
Matplotlib created a temporary cache directory at /tmp/matplotlib-6qb9t88p because there was an issue with the default path (/home/mamba/.cache/matplotlib); it is highly recommended to set the MPLCONFIGDIR environment variable to a writable directory, in particular to speed up the import of Matplotlib and to better support multiprocessing.
[INFO|validate|L502] 2026-06-18T18:07:57+0000: Comparing HDF5 contents...
[INFO|validate|L285] 2026-06-18T18:07:57+0000: Checking displacement...
[INFO|validate|L336] 2026-06-18T18:07:59+0000: Test nan count: 2248066/2248066 (100.000%)
[INFO|validate|L337] 2026-06-18T18:07:59+0000: Reference nan count: 2248066/2248066 (100.000%)
Traceback (most recent call last):
  File "/opt/conda/bin/disp-nisar", line 6, in <module>
    sys.exit(cli_app())
             ^^^^^^^^^
  File "/opt/conda/lib/python3.12/site-packages/click/core.py", line 1524, in __call__
    return self.main(*args, **kwargs)
           ^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/opt/conda/lib/python3.12/site-packages/click/core.py", line 1445, in main
    rv = self.invoke(ctx)
         ^^^^^^^^^^^^^^^^
  File "/opt/conda/lib/python3.12/site-packages/click/core.py", line 1912, in invoke
    return _process_result(sub_ctx.command.invoke(sub_ctx))
                           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/opt/conda/lib/python3.12/site-packages/click/core.py", line 1308, in invoke
    return ctx.invoke(self.callback, **ctx.params)
           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/opt/conda/lib/python3.12/site-packages/click/core.py", line 877, in invoke
    return callback(*args, **kwargs)
           ^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/opt/conda/lib/python3.12/site-packages/disp_nisar/cli/validate.py", line 15, in validate
    compare(golden, test, data_dset)
  File "/opt/conda/lib/python3.12/site-packages/disp_nisar/validate.py", line 504, in compare
    compare_groups(hf_g, hf_t)
  File "/opt/conda/lib/python3.12/site-packages/disp_nisar/validate.py", line 82, in compare_groups
    _validate_displacement(
  File "/opt/conda/lib/python3.12/site-packages/disp_nisar/validate.py", line 347, in _validate_displacement
    raise ValidationError(errmsg)
disp_nisar.validate.ValidationError: displacement dataset '/displacement' failed validation: too many nan values (1.0 > 0.01)
+ for f in `find golden_output/historical_optionB/ -type f -iname '*.nc' | sed 's|^.*/||'`
++ id -u
++ id -g
++ pwd
+ docker run --rm --user 77744:1000 --volume /data/tmp/tmp.5wiSmUToFS:/work opera-adt/disp-nisar:v0.3 disp-nisar validate golden_output/historical_optionB/20251108_20251120.nc output/historical_optionB/20251108_20251120.nc
mkdir -p failed for path /home/mamba/.cache/matplotlib: [Errno 13] Permission denied: '/home/mamba/.cache/matplotlib'
Matplotlib created a temporary cache directory at /tmp/matplotlib-c9gdobsg because there was an issue with the default path (/home/mamba/.cache/matplotlib); it is highly recommended to set the MPLCONFIGDIR environment variable to a writable directory, in particular to speed up the import of Matplotlib and to better support multiprocessing.
[INFO|validate|L502] 2026-06-18T18:08:03+0000: Comparing HDF5 contents...
[INFO|validate|L285] 2026-06-18T18:08:03+0000: Checking displacement...
[INFO|validate|L336] 2026-06-18T18:08:05+0000: Test nan count: 2239585/2239585 (100.000%)
[INFO|validate|L337] 2026-06-18T18:08:05+0000: Reference nan count: 2239585/2239585 (100.000%)
Traceback (most recent call last):
  File "/opt/conda/bin/disp-nisar", line 6, in <module>
    sys.exit(cli_app())
             ^^^^^^^^^
  File "/opt/conda/lib/python3.12/site-packages/click/core.py", line 1524, in __call__
    return self.main(*args, **kwargs)
           ^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/opt/conda/lib/python3.12/site-packages/click/core.py", line 1445, in main
    rv = self.invoke(ctx)
         ^^^^^^^^^^^^^^^^
  File "/opt/conda/lib/python3.12/site-packages/click/core.py", line 1912, in invoke
    return _process_result(sub_ctx.command.invoke(sub_ctx))
                           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/opt/conda/lib/python3.12/site-packages/click/core.py", line 1308, in invoke
    return ctx.invoke(self.callback, **ctx.params)
           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/opt/conda/lib/python3.12/site-packages/click/core.py", line 877, in invoke
    return callback(*args, **kwargs)
           ^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/opt/conda/lib/python3.12/site-packages/disp_nisar/cli/validate.py", line 15, in validate
    compare(golden, test, data_dset)
  File "/opt/conda/lib/python3.12/site-packages/disp_nisar/validate.py", line 504, in compare
    compare_groups(hf_g, hf_t)
  File "/opt/conda/lib/python3.12/site-packages/disp_nisar/validate.py", line 82, in compare_groups
    _validate_displacement(
  File "/opt/conda/lib/python3.12/site-packages/disp_nisar/validate.py", line 347, in _validate_displacement
    raise ValidationError(errmsg)
disp_nisar.validate.ValidationError: displacement dataset '/displacement' failed validation: too many nan values (1.0 > 0.01)
+ for f in `find golden_output/historical_optionB/ -type f -iname '*.nc' | sed 's|^.*/||'`
++ id -u
++ id -g
++ pwd
+ docker run --rm --user 77744:1000 --volume /data/tmp/tmp.5wiSmUToFS:/work opera-adt/disp-nisar:v0.3 disp-nisar validate golden_output/historical_optionB/20251108_20260119.nc output/historical_optionB/20251108_20260119.nc
mkdir -p failed for path /home/mamba/.cache/matplotlib: [Errno 13] Permission denied: '/home/mamba/.cache/matplotlib'
Matplotlib created a temporary cache directory at /tmp/matplotlib-xyjq8x78 because there was an issue with the default path (/home/mamba/.cache/matplotlib); it is highly recommended to set the MPLCONFIGDIR environment variable to a writable directory, in particular to speed up the import of Matplotlib and to better support multiprocessing.
[INFO|validate|L502] 2026-06-18T18:08:08+0000: Comparing HDF5 contents...
[INFO|validate|L285] 2026-06-18T18:08:09+0000: Checking displacement...
[INFO|validate|L336] 2026-06-18T18:08:11+0000: Test nan count: 2195905/2195905 (100.000%)
[INFO|validate|L337] 2026-06-18T18:08:11+0000: Reference nan count: 2195905/2195905 (100.000%)
Traceback (most recent call last):
  File "/opt/conda/bin/disp-nisar", line 6, in <module>
    sys.exit(cli_app())
             ^^^^^^^^^
  File "/opt/conda/lib/python3.12/site-packages/click/core.py", line 1524, in __call__
    return self.main(*args, **kwargs)
           ^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/opt/conda/lib/python3.12/site-packages/click/core.py", line 1445, in main
    rv = self.invoke(ctx)
         ^^^^^^^^^^^^^^^^
  File "/opt/conda/lib/python3.12/site-packages/click/core.py", line 1912, in invoke
    return _process_result(sub_ctx.command.invoke(sub_ctx))
                           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/opt/conda/lib/python3.12/site-packages/click/core.py", line 1308, in invoke
    return ctx.invoke(self.callback, **ctx.params)
           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/opt/conda/lib/python3.12/site-packages/click/core.py", line 877, in invoke
    return callback(*args, **kwargs)
           ^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/opt/conda/lib/python3.12/site-packages/disp_nisar/cli/validate.py", line 15, in validate
    compare(golden, test, data_dset)
  File "/opt/conda/lib/python3.12/site-packages/disp_nisar/validate.py", line 504, in compare
    compare_groups(hf_g, hf_t)
  File "/opt/conda/lib/python3.12/site-packages/disp_nisar/validate.py", line 82, in compare_groups
    _validate_displacement(
  File "/opt/conda/lib/python3.12/site-packages/disp_nisar/validate.py", line 347, in _validate_displacement
    raise ValidationError(errmsg)
disp_nisar.validate.ValidationError: displacement dataset '/displacement' failed validation: too many nan values (1.0 > 0.01)
```

</details>


For the current delivery, all checks are passing when run on AMD.