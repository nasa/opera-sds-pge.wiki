This page contains instructions for performing Acceptance Testing for the DISP-S1 Final delivery from the OPERA-ADT team. These instructions pertain to the latest version of the Final release, currently delivery **v6.15**. These instructions assume the user has access to the JPL Artifactory-FN, and has Docker installed on their local machine.

**NOTE: For the current delivery, all checks are expected pass when the AT has been run on an AMD-family instance type.**

# Acquiring the DISP-S1 Final Docker Image

The image is currently hosted on JPL Artifactory-FN, which requires JPL VPN access and JPL credentials. You may also need to be added to the gov.nasa.jpl.opera.adt organization.

Once you have access, the container tarball delivery is available under `general/gov/nasa/jpl/opera/adt/disp_s1/r6.15/final_patch/dockerimage_disp-s1_v0.5.15.tar`. Sample inputs and outputs are also available under `general/gov/nasa/jpl/opera/adt/disp_s1/r6.15/final_patch/delivery_data_official_v0.5.15.tar`.

Documentation for the current delivery is at `general/gov/nasa/jpl/opera/adt/disp_s1/r6.6/final/documents/`.

Download both images to a location on your local machine. This location will be referred to throughout this instructions as `<DISP_S1_DIR>`

# Loading the image into Docker

The first step in running the DISP-S1 image is to load it into Docker via the following command:

    docker load -i <DISP_S1_DIR>/dockerimage_disp-s1_v0.5.15.tar

This should add the Docker image to your local repository with the name `opera/disp-s1` and the tag `0.5.15`. 

# Preparing the test data

Once the `delivery_data_small.tar` file is downloaded to your local machine, unpack it to `<DISP_S1_DIR>`:

    tar -xvf delivery_data_official_v0.5.15.tar

This will create the following directories within `<DISP_S1_DIR>`:
* config_files/
  * algorithm_parameters_forward_20260205.yaml
  * algorithm_parameters_historical_20251202.yaml
  * runconfig_historical.yaml
  * runconfig_forward.yaml
* dynamic_ancillary_files/
   * ionosphere_files/
   * static_layers/
   * water_mask_0.tif
   * water_mask_0.tif.aux.xml (unused by acceptance test)
   * water_mask.vrt
* golden_output/
   * historical/
      * <expected .nc and .png products>
      * compressed_slcs/
   * forward/
      * <expected .nc and .png product>
      * compressed_slcs/
* input_slcs/
    * <expected input .h5 products>
    * compressed_slcs/
* opera-disp-s1-algorithm-parameters-overrides-2025-09-17.json
* static_ancillary_files/
   * opera-disp-s1-reference-dates-2026-01-15.json
   * opera-s1-disp-0.15.0-frame-to-burst.json.zip

Note there no troposphere files or DEM to be used with this release.

In order to execute the SAS, the input file directory, runconfig and an output location will be mounted into the container instance as Docker Volumes. To help streamline this process, we recommend making the following changes within the `<DISP_S1_DIR>` directory:

 * Create a directory named `runconfig` just under `<DISP_S1_DIR>`, and copy the existing runconfig YAML files into it:

    `mkdir -p <DISP_S1_DIR>/runconfig`

    `cp <DISP_S1_DIR>/config_files/*.yaml <DISP_S1_DIR>/runconfig/`

NOTE:  There will be 2 sets of runconfig files one `historical` and one `forward`.  These will be used as input for separate runs of the container.

 * Update the `algorithm_parameters_file` setting in `<DISP_S1_DIR>/runconfig/runconfig_historical.yaml` to point at the version we just copied:

```yaml
     # REQUIRED: Path to file containing SAS algorithm parameters.
     #   Type: string.
     algorithm_parameters_file: runconfig/algorithm_parameters_historical_20251202.yaml
```

 * Update the `algorithm_parameters_file` setting in `<DISP_S1_DIR>/runconfig/runconfig_forward.yaml` to point at the version we just copied:

```yaml
    # REQUIRED: Path to file containing SAS algorithm parameters.
    #   Type: string.
    algorithm_parameters_file: runconfig/algorithm_parameters_forward_20260205.yaml
```

# Executing the DISP-S1 container on the sample datasets

### Running the Forward case

Change directory into the `<DISP_S1_DIR>` directory.  

    cd <DISP_S1_DIR>/

We're now ready to execute the 'forward' configuration of the DISP-S1 Final delivery. Run the following the command to kick off execution with the test assets:

**NOTE**: the relative path to the runconfig file must be specified in the docker run command. Assuming you are running from within `<DISP_S1_DIR>`, the `$(pwd)` command can be utilized as a shortcut.

    docker run --rm --user $(id -u):$(id -g) \
       --volume $(pwd):/work \
       opera/disp-s1:0.5.15 disp-s1 run runconfig/runconfig_forward.yaml

The docker container will output progress messages as it runs, e.g.:

```
mkdir -p failed for path /home/mamba/.cache/matplotlib: [Errno 13] Permission denied: '/home/mamba/.cache/matplotlib'
Matplotlib created a temporary cache directory at /tmp/matplotlib-ihqgwb37 because there was an issue with the default path (/home/mamba/.cache/matplotlib); it is highly recommended to set the MPLCONFIGDIR environment variable to a writable directory, in particular to speed up the import of Matplotlib and to better support multiprocessing.
[INFO|_masking|L157] 2026-10-13T22:09:25+0000: Extracting layover shadow mask from dynamic_ancillary_files/static_layers/OPERA_L2_CSLC-S1-STATIC_T027-056725-IW1_20140403_S1A_v1.0.h5 to /work/scratch/forward/layover_shadow_masks/layover_shadow_t027_056725_iw1.tif
[INFO|_masking|L157] 2026-10-13T22:09:26+0000: Extracting layover shadow mask from dynamic_ancillary_files/static_layers/OPERA_L2_CSLC-S1-STATIC_T027-056726-IW1_20140403_S1A_v1.0.h5 to /work/scratch/forward/layover_shadow_masks/layover_shadow_t027_056726_iw1.tif
[INFO|main|L145] 2026-10-13T22:09:27+0000: Combining old amplitudes with current SLCs
[INFO|_ps|L59] 2026-10-13T22:09:27+0000: Found SLC files from 2 bursts
```

(do not worry about the errors in the first lines)

Execution time for the small test case on opera-dev-pge (**r6a.4xlarge** at time of writing) was about 37 minutes.

When the docker run is finished, `scratch/forward/` and `output/forward/` directories will be created.

The output/forward directory will contain the following product files:

```
output/forward/
├── [  44M]  20170524_20170605.nc
├── [ 444K]  20170524_20170605.short_wavelength_displacement.png
└── [  134]  compressed_slcs
    ├── [ 180M]  compressed_t027_056725_iw1_20170605_20170325_20170605.h5
    └── [ 180M]  compressed_t027_056726_iw1_20170605_20170325_20170605.h5

1 directory, 4 files
```

### Running the Historical case

Change directory into the `DISP_S1_DIR` directory.  

    cd <DISP_S1_DIR>/

We're now ready to execute the 'historical' DISP-S1 Interface. 

Note: the relative path to the runconfig file must be specified in the docker run command 

    docker run --rm --user $(id -u):$(id -g) \
       --volume $(pwd):/work \
       opera/disp-s1:0.5.15 disp-s1 run runconfig/runconfig_historical.yaml

The docker container will output progress messages as it runs, e.g.:

```
mkdir -p failed for path /home/mamba/.cache/matplotlib: [Errno 13] Permission denied: '/home/mamba/.cache/matplotlib'
Matplotlib created a temporary cache directory at /tmp/matplotlib-2x6rup66 because there was an issue with the default path (/home/mamba/.cache/matplotlib); it is highly recommended to set the MPLCONFIGDIR environment variable to a writable directory, in particular to speed up the import of Matplotlib and to better support multiprocessing.
[INFO|_masking|L157] 2026-10-13T23:00:02+0000: Extracting layover shadow mask from dynamic_ancillary_files/static_layers/OPERA_L2_CSLC-S1-STATIC_T027-056725-IW1_20140403_S1A_v1.0.h5 to /work/scratch/historical/layover_shadow_masks/layover_shadow_t027_056725_iw1.tif
[INFO|_masking|L157] 2026-10-13T23:00:03+0000: Extracting layover shadow mask from dynamic_ancillary_files/static_layers/OPERA_L2_CSLC-S1-STATIC_T027-056726-IW1_20140403_S1A_v1.0.h5 to /work/scratch/historical/layover_shadow_masks/layover_shadow_t027_056726_iw1.tif
[INFO|displacement|L238] 2026-10-13T23:00:04+0000: Found SLC files from 2 bursts/blocks
```
(do not worry about the errors in the first lines)

# WIP BELOW

Execution time for the small test case on opera-dev-pge (**r6a.4xlarge** at time of writing) was about xx minutes.

**NOTE**: Due to the increased memory consumption used by DISP-S1 when running in historical mode, R-family instances (such as r6[a|i].4xlarge) are recommended when running this portion of the Acceptance Test. If the test instance needs to be converted to an R-family instance, contact an OPERA PGE developer. **Also note that for the purpose of the Quality Assurance test, an AMD-based instance type should be utilized.**

When the docker run is finished, `scratch/historical/` and `output/historical/` directories will be created.

The output/historical directory will contain the following product files:

```
output/historical
├── [  44M]  20170217_20170301.nc
├── [ 558K]  20170217_20170301.short_wavelength_displacement.png
├── [  44M]  20170217_20170313.nc
├── [ 551K]  20170217_20170313.short_wavelength_displacement.png
├── [  44M]  20170217_20170325.nc
├── [ 575K]  20170217_20170325.short_wavelength_displacement.png
├── [  44M]  20170217_20170406.nc
├── [ 597K]  20170217_20170406.short_wavelength_displacement.png
├── [  44M]  20170217_20170418.nc
├── [ 613K]  20170217_20170418.short_wavelength_displacement.png
├── [  44M]  20170217_20170430.nc
├── [ 621K]  20170217_20170430.short_wavelength_displacement.png
└── [  134]  compressed_slcs
    ├── [ 181M]  compressed_t027_056725_iw1_20170430_20170217_20170430.h5
    └── [ 180M]  compressed_t027_056726_iw1_20170430_20170217_20170430.h5
```

# Running the Quality Assurance test
Now that we've successfully executed the SAS container and generated outputs, the last step is to perform a QA check against the expected outputs.

A Python program to compare DISP-S1 products generated by DISP-S1-SAS with expected outputs “golden datasets” is included in the Docker image. The disp-s1 application can run a "validate" workflow that accepts two input files: the golden dataset and the test dataset.

The docker command to run this is:

    docker run --rm --user $(id -u):$(id -g) --volume $(pwd):/work \
        opera/disp-s1:0.5.15 \
        disp-s1 validate <path to golden dataset> <path to output dataset>

For example, if the SAS was run using the example command above and the result is in the output/ directory, the validation program can be run as as follows:

    docker run --rm --user $(id -u):$(id -g) --volume $(pwd):/work \
        opera/disp-s1:0.5.15 \
        disp-s1 validate golden_output/forward/20170524_20170605.nc output/forward/20170524_20170605.nc

    for f in `find golden_output/historical/ -type f -iname '*.nc' | sed 's|^.*/||'`; do docker run --rm --user $(id -u):$(id -g) --volume $(pwd):/work opera/disp-s1:0.5.15 disp-s1 validate golden_output/historical/$f output/historical/$f; done

<details>

<summary>Sample output from comparison of Forward mode product</summary>

```
$ 
```

</details>

<details>

<summary>Sample output from comparison of Historical mode products</summary>

```
$ for f in `find golden_output/historical/ -type f -iname '*.nc' | sed 's|^.*/||'`; do docker run --rm --user $(id -u):$(id -g) --volume $(pwd):/work opera/disp-s1:v0.5.14 disp-s1 validate golden_output/historical/$f output/historical/$f; done
++ find golden_output/historical/ -type f -iname '*.nc'
++ sed 's|^.*/||'
+ for f in `find golden_output/historical/ -type f -iname '*.nc' | sed 's|^.*/||'`
++ id -u
++ id -g
++ pwd

```

</details>

For the current delivery, checks are passing in both forward & historical modes when running on an AMD-family instance type.