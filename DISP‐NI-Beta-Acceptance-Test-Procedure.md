This page contains instructions for performing Acceptance Testing for the DISP-NI Beta delivery from the OPERA-ADT team. These instructions pertain to the latest version of the Beta release, currently delivery **v2**. These instructions assume the user has access to the JPL Artifactory-FN, and has Docker installed on their local machine.

**NOTE: For the current delivery, all checks are expected pass when the AT has been run on an AMD-family instance type.**

# Acquiring the DISP-NI Interface Docker Image

The image is currently hosted on JPL Artifactory-FN, which requires JPL VPN access and JPL credentials. You may also need to be added to the gov.nasa.jpl.opera.adt organization.

Once you have access, the container tarball delivery is available under `general/gov/nasa/jpl/opera/adt/disp_ni/r2/beta/dockerimg_disp_nisar_beta.tar`. Sample inputs and outputs are also available under `general/gov/nasa/jpl/opera/adt/disp_ni/r2.1/beta/delivery_data_small.tar`. 

Documentation for the current delivery is at `general/gov/nasa/jpl/opera/adt/disp_ni/r2/beta/documents/`.

Download both images to a location on your local machine. This location will be referred to throughout this instructions as `<DISP_NI_DIR>`

# Loading the image into Docker

The first step in running the DISP-NI image is to load it into Docker via the following command:

    docker load -i <DISP_NI_DIR>/dockerimg_disp_nisar_beta.tar

This should add a Docker image to your local repository with the sha256 checksum `sha256:75b4b6e7cea9acaa42cb8ee153ca06c8793d79fc093cc834e0b2858a0c13a765`. In this delivery, it is untagged, so tag it as `opera/disp-nisar:0.2.0` with

    docker tag 75b4b6e7cea9 opera/disp-nisar:0.2.0

# Preparing the test data

Once the `delivery_data_small.tar` file is downloaded to your local machine, unpack it to `<DISP_NI_DIR>`:

    tar -xvf delivery_data_small.tar
    # Note: for delivery r2 v0.2.0, delivery_data_small.tar is extremely large, 
    # you may not want to delete it here until the test is complete
    rm delivery_data_small.tar

This will create the following directories within `<DISP_NI_DIR>`:
* config_files/
  * algorithm_parameters_forward.yaml
  * algorithm_parameters_historical.yaml
  * runconfig_forward.yaml
  * runconfig_historical.yaml
* dynamic_ancillary_files/
   * gunw_files/
      * NISAR_L2_PR_GUNW_*.h5
   * water_binary_mask.tif
   * water_mask.tif
   * water_mask.vrt
* golden_output/
   * forward/
      * 20260107_20260119.nc
      * 20260107_20260119.short_wavelength_displacement.png
      * compressed_slcs/
        * compressed_20260119_20251108_20260119.h5
   * historical/
      * <expected .nc and .png products>
      * compressed_slcs/
        * compressed_20260119_20251108_20260119.h5
* input_slcs/
    * NISAR_L2_PR_GSLC_*.h5
* static_ancillary_files/
   * opera-disp-nisar-algorithm-parameters-overrides.json
   * opera-disp-nisar-reference-dates-dummy.json
   * opera-nisar-disp-0.1.0-frame-to-bounds.json

In order to execute the SAS, the input file directory, runconfig and an output location will be mounted into the container instance as Docker Volumes. To help streamline this process, we recommend making the following changes within the `<DISP_NI_DIR>` directory:

 * Create a directory named `runconfig` just under `<DISP_NI_DIR>`, and copy only the runconfig YAML files into it:

    `mkdir -p <DISP_NI_DIR>/runconfig`

    `cp <DISP_NI_DIR>/config_files/* <DISP_NI_DIR>/runconfig/`

 * Update the `dynamic_ancillary_file_group.algorithm_parameters_file` setting in `<DISP_NI_DIR>/runconfig/runconfig_historical.yaml` to point at the version we just copied:

```
     # REQUIRED: Path to file containing SAS algorithm parameters.
     #   Type: string.
     algorithm_parameters_file: runconfig/algorithm_parameters_historical.yaml
```
 * Update the `dynamic_ancillary_file_group.algorithm_parameters_file` setting in `<DISP_NI_DIR>/runconfig/runconfig_forward.yaml` to point at the version we just copied:

```
     # REQUIRED: Path to file containing SAS algorithm parameters.
     #   Type: string.
     algorithm_parameters_file: runconfig/algorithm_parameters_forward.yaml
```

# Executing the DISP-NI container on the sample datasets

## Running the Forward case

Change directory into the `DISP_NI_DIR` directory.  

    cd <DISP_NI_DIR>/

We're now ready to execute the 'forward' DISP-NI Interface. 

Note: the relative path to the runconfig file must be specified in the docker run command 

    docker run --rm --user $(id -u):$(id -g) \
       --volume $(pwd):/work \
       opera/disp-nisar:0.2.0 disp-nisar run runconfig/runconfig_forward.yaml

The docker container will output progress messages as it runs, e.g.:

```
Matplotlib created a temporary cache directory at /tmp/matplotlib-olntecen because the default path (/home/mamba/.cache/matplotlib) is not a writable directory; it is highly recommended to set the MPLCONFIGDIR environment variable to a writable directory, in particular to speed up the import of Matplotlib and to better support multiprocessing.
[INFO|displacement|L117] 2026-03-05T15:14:50+0000: Found SLC files from 1 bursts
[INFO|wrapped_phase|L103] 2026-03-05T15:14:50+0000: Running wrapped phase estimation in /work/scratch/forward/phase_linking
[INFO|masking|L317] 2026-03-05T15:17:15+0000: Creating mask for bounds POLYGON ((-153.98542241810978 17.313278360026157, -154.00313734279445 20.3256784222768, -157.2543815521091 20.276802474040757, -157.17950492256563 17.272128348739386, -153.98542241810978 17.313278360026157))
[INFO|masking|L341] 2026-03-05T15:17:34+0000: Created /work/scratch/forward/phase_linking/bounds_mask.tif
[INFO|wrapped_phase|L149] 2026-03-05T15:18:24+0000: Creating persistent scatterer file /work/scratch/forward/phase_linking/PS/ps_pixels.tif
```

Execution time for the small test case on opera-dev-pge (**r6a.4xlarge** at time of writing) was about 2 hours 20 minutes.

**NOTE**: Due to the increased memory consumption used by DISP-NI when running in forward mode, R-family instances (such as r6[a|i].4xlarge) are recommended when running this portion of the Acceptance Test. If the test instance needs to be converted to an R-family instance, contact an OPERA PGE developer. **Also note that for the purpose of the Quality Assurance test, an AMD-based instance type should be utilized.**

When the docker run is finished, `scratch/forward/` and `output/forward/` directories will be created.

The output/forward directory will contain the following product files:

```
output/forward
├── [  60M]  20260107_20260119.nc
├── [ 990K]  20260107_20260119.short_wavelength_displacement.png
└── [   54]  compressed_slcs
    └── [ 6.0G]  compressed_20260119_20251108_20260119.h5
```

## Running the Historical case

Change directory into the `DISP_NI_DIR` directory.  

    cd <DISP_NI_DIR>/

We're now ready to execute the 'historical' DISP-NI Interface. 

Note: the relative path to the runconfig file must be specified in the docker run command 

    docker run --rm --user $(id -u):$(id -g) \
       --volume $(pwd):/work \
       opera/disp-nisar:0.2.0 disp-nisar run runconfig/runconfig_historical.yaml

The docker container will output progress messages as it runs, e.g.:

```

```
...

Execution time for the small test case on opera-dev-pge (**r6a.4xlarge** at time of writing) was about hh hours mm minutes.

**NOTE**: Due to the increased memory consumption used by DISP-NI when running in historical mode, R-family instances (such as r6[a|i].4xlarge) are recommended when running this portion of the Acceptance Test. If the test instance needs to be converted to an R-family instance, contact an OPERA PGE developer. **Also note that for the purpose of the Quality Assurance test, an AMD-based instance type should be utilized.**

When the docker run is finished, `scratch/historical/` and `output/historical/` directories will be created.

The output/historical directory will contain the following product files:

```

```

# Running the Quality Assurance test
Now that we've successfully executed the SAS container and generated outputs, the last step is to perform a QA check against the expected outputs.

A Python program to compare DISP-NI products generated by DISP-NI-SAS with expected outputs “golden datasets” is included in the Docker image. The disp-nisar application can run a "validate" workflow that accepts two input files: the golden dataset and the test dataset.

The docker command to run this is:

    docker run --rm --user $(id -u):$(id -g) --volume $(pwd):/work \
        opera/disp-nisar:0.2.0 \
        disp-nisar validate <path to golden dataset> <path to output dataset>

For example, if the SAS was run using the example command above and the result is in the output/ directory, the validation program can be run as as follows:

    docker run --rm --user $(id -u):$(id -g) --volume $(pwd):/work \
        opera/disp-nisar:0.2.0 \
        disp-nisar validate golden_output/forward/20260107_20260119.nc output/forward/20260107_20260119.nc

    for f in `find golden_output/historical/ -type f -iname '*.nc' | sed 's|^.*/||'`; do docker run --rm --user $(id -u):$(id -g) --volume $(pwd):/work opera/disp-nisar:0.2.0 disp-nisar validate golden_output/historical/$f output/historical/$f; done

Sample outputs from comparisons: 

<details>
<summary>Forward mode product comparison</summary>

```
$ docker run --rm --user $(id -u):$(id -g) --volume $(pwd):/work \
>         opera/disp-nisar:0.2.0 \
>         disp-nisar validate golden_output/forward/20260107_20260119.nc output/forward/20260107_20260119.nc
Matplotlib created a temporary cache directory at /tmp/matplotlib-ee5hi89f because the default path (/home/mamba/.cache/matplotlib) is not a writable directory; it is highly recommended to set the MPLCONFIGDIR environment variable to a writable directory, in particular to speed up the import of Matplotlib and to better support multiprocessing.
[INFO|validate|L502] 2026-03-05T17:39:55+0000: Comparing HDF5 contents...
[INFO|validate|L194] 2026-03-05T17:39:55+0000: Checking connected component labels...
[INFO|validate|L225] 2026-03-05T17:39:56+0000: Test unwrapped area: 2238606/31469184 (7.114%)
[INFO|validate|L226] 2026-03-05T17:39:56+0000: Reference unwrapped area: 2238606/31469184 (7.114%)
[INFO|validate|L227] 2026-03-05T17:39:56+0000: Intersection/Reference: 2238606/2238606 (100.000%)
[INFO|validate|L228] 2026-03-05T17:39:56+0000: Intersection/Union: 2238606/2238606 (100.000%)
[INFO|validate|L285] 2026-03-05T17:39:58+0000: Checking displacement...
[INFO|validate|L336] 2026-03-05T17:40:00+0000: Test nan count: 0/2238606 (0.000%)
[INFO|validate|L337] 2026-03-05T17:40:00+0000: Reference nan count: 0/2238606 (0.000%)
[INFO|validate|L365] 2026-03-05T17:40:01+0000: Mean absolute re-wrapped phase error: 0.00000 rad
[INFO|validate|L366] 2026-03-05T17:40:01+0000: Max absolute re-wrapped phase error: 0.00000 rad
[INFO|validate|L370] 2026-03-05T17:40:01+0000: Non-congruent pixel count: 0/2238606 (0.000%)
[INFO|validate|L414] 2026-03-05T17:40:02+0000: /identification/product_version: b'0.4' vs. b'0.4'
[INFO|validate|L414] 2026-03-05T17:40:02+0000: /identification/processing_start_datetime: b'2026-03-04 01:09:50' vs. b'2026-03-05 15:14:48'
[INFO|validate|L414] 2026-03-05T17:40:02+0000: /metadata/disp_nisar_software_version: b'0.2.0.post1.dev0+gd3a76557a.d20260226' vs. b'0.2.0.post1.dev0+gd3a76557a.d20260227'
[INFO|validate|L414] 2026-03-05T17:40:02+0000: /metadata/dolphin_software_version: b'0.42.4' vs. b'0.42.4'
[INFO|validate|L414] 2026-03-05T17:40:02+0000: /metadata/pge_runconfig: b"input_file_group:\n  # REQUIRED: list of paths to GSLC files.\n  #   Type: array.\n  gslc_file_list:\n    - input_slcs/NISAR_L2_PR_GSLC_004_151_A_011_4005_DHDH_A_20251108T155041_20251108T155058_X05009_N_P_J_001.h5\n    - input_slcs/NISAR_L2_PR_GSLC_005_151_A_011_4005_DHDH_A_20251120T155041_20251120T155058_X05009_N_P_J_001.h5\n    - input_slcs/NISAR_L2_PR_GSLC_006_151_A_011_4005_DHDH_A_20251202T155042_20251202T155059_X05009_N_P_J_001.h5\n    - input_slcs/NISAR_L2_PR_GSLC_008_151_A_011_4005_DHDH_A_20251226T155043_20251226T155100_X05009_N_P_J_001.h5\n    - input_slcs/NISAR_L2_PR_GSLC_009_151_A_011_4005_DHDH_A_20260107T155044_20260107T155100_X05010_N_P_J_001.h5\n    - input_slcs/NISAR_L2_PR_GSLC_010_151_A_011_4005_DHDH_A_20260119T155044_20260119T155101_X05010_N_P_J_001.h5\n  # REQUIRED: Frame ID of the gslcs contained in `gslc_file_list`.\n  #   Type: integer.\n  frame_id: 26410\n  # REQUIRED: Frequency in which gslcs are acquired.\n  #   Type: string.\n  frequency: frequencyA\n  # REQUIRED: Polarization of the gslcs contained in `gslc_file_list`.\n  #   Type: string.\n  polarization: HH\n  # (For FORWARD/'Catch up' HISTORICAL processing mode) last processed date for the frame. If\n  #   provided, the SAS will only output products whose secondary datetime is *after*\n  #   `last_processed`. Otherwise, the SAS will output all products.\n  #   Type: string | null.\n  last_processed: '2026-01-08T00:00:00'\ndynamic_ancillary_file_group:\n  # REQUIRED: Path to file containing SAS algorithm parameters.\n  #   Type: string.\n  algorithm_parameters_file: config_files/algorithm_parameters_forward.yaml\n  # Optional Byte mask file used to ignore low correlation/bad data (e.g water mask).\n  #   Convention is 0 for no data/invalid, and 1 for good data. Dtype must be uint8.\n  #   Type: string | null.\n  mask_file: dynamic_ancillary_files/water_mask.vrt\n  # Path to the DEM file covering full frame. If none provided, corrections using DEM are\n  #   skipped.\n  #   Type: string | null.\n  dem_file:\n  # List of paths to GUNW files for ionosphere, SET and static geometry layers.\n  #   Type: array | null.\n  gunw_files:\n    - dynamic_ancillary_files/gunw_files/NISAR_L2_PR_GUNW_004_151_A_011_005_4000_SH_20251108T155041_20251108T155058_20251120T155041_20251120T155058_X05010_N_P_J_001.h5\n    - dynamic_ancillary_files/gunw_files/NISAR_L2_PR_GUNW_005_151_A_011_006_4000_SH_20251120T155041_20251120T155058_20251202T155042_20251202T155059_X05010_N_P_J_001.h5\n    - dynamic_ancillary_files/gunw_files/NISAR_L2_PR_GUNW_006_151_A_011_008_4000_SH_20251202T155042_20251202T155059_20251226T155043_20251226T155100_X05010_N_P_J_001.h5\n    - dynamic_ancillary_files/gunw_files/NISAR_L2_PR_GUNW_008_151_A_011_009_4000_SH_20251226T155043_20251226T155100_20260107T155044_20260107T155100_X05010_N_P_J_001.h5\n    - dynamic_ancillary_files/gunw_files/NISAR_L2_PR_GUNW_009_151_A_011_010_4000_SH_20260107T155044_20260107T155100_20260119T155044_20260119T155101_X05010_N_P_J_001.h5\n  # List of paths to troposphere weather model files (1 per date). If none provided,\n  #   troposphere corrections are skipped.\n  #   Type: array | null.\n  troposphere_files:\nstatic_ancillary_file_group:\n  # JSON file containing frame-specific algorithm parameters to override the defaults passed\n  #   in the `algorithm_parameters.yaml`.\n  #   Type: string | null.\n  algorithm_parameters_overrides_json: static_ancillary_files/opera-disp-nisar-algorithm-parameters-overrides.json\n  # JSON file containing the mapping from frame_id to bounds information.\n  #   Type: string | null.\n  frame_to_bounds_json: static_ancillary_files/opera-nisar-disp-0.1.0-frame-to-bounds.json\n  # JSON file containing list of reference date changes for each frame.\n  #   Type: string | null.\n  reference_date_database_json: static_ancillary_files/opera-disp-nisar-reference-dates-dummy.json\nprimary_executable:\n  # Product type of the PGE.\n  #   Type: string.\n  #   Options: ['DISP_NISAR_FORWARD', 'DISP_NISAR_HISTORICAL'].\n  product_type: DISP_NISAR_FORWARD\nproduct_path_group:\n  # REQUIRED: Directory where PGE will place results.\n  #   Type: string.\n  product_path: output/forward\n  # Path to the scratch directory.\n  #   Type: string.\n  scratch_path: scratch/forward\n  # Path to the SAS output directory.\n  #   Type: string.\n  sas_output_path: output/forward\n  # Version of the product, in <major>.<minor> format.\n  #   Type: string.\n  product_version: '0.4'\n  # Whether the SAS should output and save the Compressed SLCs in addition to the standard\n  #   product output.\n  #   Type: boolean.\n  save_compressed_slc: true\nworker_settings:\n  # Whether to use GPU for processing (if available).\n  #   Type: boolean.\n  gpu_enabled: false\n  # Number of threads to use per worker. This sets the OMP_NUM_THREADS environment variable in\n  #   each python process.\n  #   Type: integer.\n  threads_per_worker: 2\n  # If processing separate spatial bursts, number of bursts to run in parallel for wrapped-\n  #   phase-estimation. For large, single-swath SLC stacks (e.g. UAVSAR, NISAR), this sets the\n  #   number of chunks processed in parallel during phase linking.\n  #   Type: integer.\n  n_parallel_bursts: 1\n  # Size (rows, columns) of blocks of data to load at a time.\n  #   Type: array.\n  block_shape:\n    - 512\n    - 512\n# Path to the output log file in addition to logging to stderr.\n#   Type: string | null.\nlog_file: scratch/forward/log_sas.log\n" vs. b"input_file_group:\n  # REQUIRED: list of paths to GSLC files.\n  #   Type: array.\n  gslc_file_list:\n    - input_slcs/NISAR_L2_PR_GSLC_004_151_A_011_4005_DHDH_A_20251108T155041_20251108T155058_X05009_N_P_J_001.h5\n    - input_slcs/NISAR_L2_PR_GSLC_005_151_A_011_4005_DHDH_A_20251120T155041_20251120T155058_X05009_N_P_J_001.h5\n    - input_slcs/NISAR_L2_PR_GSLC_006_151_A_011_4005_DHDH_A_20251202T155042_20251202T155059_X05009_N_P_J_001.h5\n    - input_slcs/NISAR_L2_PR_GSLC_008_151_A_011_4005_DHDH_A_20251226T155043_20251226T155100_X05009_N_P_J_001.h5\n    - input_slcs/NISAR_L2_PR_GSLC_009_151_A_011_4005_DHDH_A_20260107T155044_20260107T155100_X05010_N_P_J_001.h5\n    - input_slcs/NISAR_L2_PR_GSLC_010_151_A_011_4005_DHDH_A_20260119T155044_20260119T155101_X05010_N_P_J_001.h5\n  # REQUIRED: Frame ID of the gslcs contained in `gslc_file_list`.\n  #   Type: integer.\n  frame_id: 26410\n  # REQUIRED: Frequency in which gslcs are acquired.\n  #   Type: string.\n  frequency: frequencyA\n  # REQUIRED: Polarization of the gslcs contained in `gslc_file_list`.\n  #   Type: string.\n  polarization: HH\n  # (For FORWARD/'Catch up' HISTORICAL processing mode) last processed date for the frame. If\n  #   provided, the SAS will only output products whose secondary datetime is *after*\n  #   `last_processed`. Otherwise, the SAS will output all products.\n  #   Type: string | null.\n  last_processed: '2026-01-08T00:00:00'\ndynamic_ancillary_file_group:\n  # REQUIRED: Path to file containing SAS algorithm parameters.\n  #   Type: string.\n  algorithm_parameters_file: runconfig/algorithm_parameters_forward.yaml\n  # Optional Byte mask file used to ignore low correlation/bad data (e.g water mask).\n  #   Convention is 0 for no data/invalid, and 1 for good data. Dtype must be uint8.\n  #   Type: string | null.\n  mask_file: dynamic_ancillary_files/water_mask.vrt\n  # Path to the DEM file covering full frame. If none provided, corrections using DEM are\n  #   skipped.\n  #   Type: string | null.\n  dem_file:\n  # List of paths to GUNW files for ionosphere, SET and static geometry layers.\n  #   Type: array | null.\n  gunw_files:\n    - dynamic_ancillary_files/gunw_files/NISAR_L2_PR_GUNW_004_151_A_011_005_4000_SH_20251108T155041_20251108T155058_20251120T155041_20251120T155058_X05010_N_P_J_001.h5\n    - dynamic_ancillary_files/gunw_files/NISAR_L2_PR_GUNW_005_151_A_011_006_4000_SH_20251120T155041_20251120T155058_20251202T155042_20251202T155059_X05010_N_P_J_001.h5\n    - dynamic_ancillary_files/gunw_files/NISAR_L2_PR_GUNW_006_151_A_011_008_4000_SH_20251202T155042_20251202T155059_20251226T155043_20251226T155100_X05010_N_P_J_001.h5\n    - dynamic_ancillary_files/gunw_files/NISAR_L2_PR_GUNW_008_151_A_011_009_4000_SH_20251226T155043_20251226T155100_20260107T155044_20260107T155100_X05010_N_P_J_001.h5\n    - dynamic_ancillary_files/gunw_files/NISAR_L2_PR_GUNW_009_151_A_011_010_4000_SH_20260107T155044_20260107T155100_20260119T155044_20260119T155101_X05010_N_P_J_001.h5\n  # List of paths to troposphere weather model files (1 per date). If none provided,\n  #   troposphere corrections are skipped.\n  #   Type: array | null.\n  troposphere_files:\nstatic_ancillary_file_group:\n  # JSON file containing frame-specific algorithm parameters to override the defaults passed\n  #   in the `algorithm_parameters.yaml`.\n  #   Type: string | null.\n  algorithm_parameters_overrides_json: static_ancillary_files/opera-disp-nisar-algorithm-parameters-overrides.json\n  # JSON file containing the mapping from frame_id to bounds information.\n  #   Type: string | null.\n  frame_to_bounds_json: static_ancillary_files/opera-nisar-disp-0.1.0-frame-to-bounds.json\n  # JSON file containing list of reference date changes for each frame.\n  #   Type: string | null.\n  reference_date_database_json: static_ancillary_files/opera-disp-nisar-reference-dates-dummy.json\nprimary_executable:\n  # Product type of the PGE.\n  #   Type: string.\n  #   Options: ['DISP_NISAR_FORWARD', 'DISP_NISAR_HISTORICAL'].\n  product_type: DISP_NISAR_FORWARD\nproduct_path_group:\n  # REQUIRED: Directory where PGE will place results.\n  #   Type: string.\n  product_path: output/forward\n  # Path to the scratch directory.\n  #   Type: string.\n  scratch_path: scratch/forward\n  # Path to the SAS output directory.\n  #   Type: string.\n  sas_output_path: output/forward\n  # Version of the product, in <major>.<minor> format.\n  #   Type: string.\n  product_version: '0.4'\n  # Whether the SAS should output and save the Compressed SLCs in addition to the standard\n  #   product output.\n  #   Type: boolean.\n  save_compressed_slc: true\nworker_settings:\n  # Whether to use GPU for processing (if available).\n  #   Type: boolean.\n  gpu_enabled: false\n  # Number of threads to use per worker. This sets the OMP_NUM_THREADS environment variable in\n  #   each python process.\n  #   Type: integer.\n  threads_per_worker: 2\n  # If processing separate spatial bursts, number of bursts to run in parallel for wrapped-\n  #   phase-estimation. For large, single-swath SLC stacks (e.g. UAVSAR, NISAR), this sets the\n  #   number of chunks processed in parallel during phase linking.\n  #   Type: integer.\n  n_parallel_bursts: 1\n  # Size (rows, columns) of blocks of data to load at a time.\n  #   Type: array.\n  block_shape:\n    - 512\n    - 512\n# Path to the output log file in addition to logging to stderr.\n#   Type: string | null.\nlog_file: scratch/forward/log_sas.log\n"
[INFO|validate|L414] 2026-03-05T17:40:02+0000: /metadata/dolphin_workflow_config: b"input_options:\n  # If passing HDF5/NetCDF files, subdataset to use from CSLC files. .\n  #   Type: string | null.\n  subdataset: /science/LSAR/GSLC/grids/frequencyA/HH\n  # Format of dates contained in CSLC filenames.\n  #   Type: string.\n  cslc_date_fmt: '%Y%m%d'\n  # Radar wavelength (in meters) of the transmitted data. used to convert the units in the\n  #   rasters in `timeseries/` to from radians to meters. If None and sensor is not\n  #   recognized, outputs remain in radians.\n  #   Type: number | null.\n  wavelength: 0.2419632429378531\n# Mask file used to ignore low correlation/bad data (e.g water mask). Convention is 0 for no\n#   data/invalid, and 1 for good data. Dtype must be uint8.\n#   Type: string | null.\nmask_file: /work/scratch/forward/water_binary_mask.tif\n# Name of sub-directory to use for writing output files.\n#   Type: string.\nwork_directory: /work/scratch/forward\n# Don't resolve filepaths that are given as relative to be absolute.\n#   Type: boolean.\nkeep_paths_relative: false\nworker_settings:\n  # Whether to use GPU for processing (if available).\n  #   Type: boolean.\n  gpu_enabled: false\n  # Number of threads to use per worker. This sets the OMP_NUM_THREADS environment variable in\n  #   each python process.\n  #   Type: integer.\n  threads_per_worker: 2\n  # If processing separate spatial bursts, number of bursts to run in parallel for wrapped-\n  #   phase-estimation. For large, single-swath SLC stacks (e.g. UAVSAR, NISAR), this sets the\n  #   number of chunks processed in parallel during phase linking.\n  #   Type: integer.\n  n_parallel_bursts: 1\n  # Size (rows, columns) of blocks of data to load at a time.\n  #   Type: array.\n  block_shape:\n    - 512\n    - 512\n# Path to output log file (in addition to logging to `stderr`). Default logs to\n#   `dolphin.log` within `work_directory`.\n#   Type: string | null.\nlog_file: scratch/forward/log_sas.log\n# REQUIRED: list of CSLC files, or newline-delimited file containing list of CSLC files.\n#   Type: array.\ncslc_file_list:\n  - /work/input_slcs/NISAR_L2_PR_GSLC_004_151_A_011_4005_DHDH_A_20251108T155041_20251108T155058_X05009_N_P_J_001.h5\n  - /work/input_slcs/NISAR_L2_PR_GSLC_005_151_A_011_4005_DHDH_A_20251120T155041_20251120T155058_X05009_N_P_J_001.h5\n  - /work/input_slcs/NISAR_L2_PR_GSLC_006_151_A_011_4005_DHDH_A_20251202T155042_20251202T155059_X05009_N_P_J_001.h5\n  - /work/input_slcs/NISAR_L2_PR_GSLC_008_151_A_011_4005_DHDH_A_20251226T155043_20251226T155100_X05009_N_P_J_001.h5\n  - /work/input_slcs/NISAR_L2_PR_GSLC_009_151_A_011_4005_DHDH_A_20260107T155044_20260107T155100_X05010_N_P_J_001.h5\n  - /work/input_slcs/NISAR_L2_PR_GSLC_010_151_A_011_4005_DHDH_A_20260119T155044_20260119T155101_X05010_N_P_J_001.h5\noutput_options:\n  strides:\n    # Decimation factor (stride) in the y/row direction.\n    #   Type: integer.\n    y: 12\n    # Decimation factor (stride) in the x/column direction.\n    #   Type: integer.\n    x: 12\n  # EPSG code of desired output products (for geocoded SLCs only). If None, uses the most\n  #   common projection of the input data.\n  #   Type: integer | null.\n  epsg: 32605\n  # Area of interest: [left, bottom, right, top] coordinates. e.g.\n  #   `bbox=[-150.2,65.0,-150.1,65.5]`.\n  #   Type: array | null.\n  bounds:\n    - 55440.0\n    - 1914480.0\n    - 395280.0\n    - 2247840.0\n  # EPSG code for the `bounds` or `bounds_wkt` coordinates, if specified.\n  #   Type: integer | null.\n  bounds_epsg: 32605\n  # Area of interest as a simple Polygon in well-known-text (WKT) format. Can pass a string,\n  #   or a `.wkt` filename containing the Polygon text.\n  #   Type: string | null.\n  bounds_wkt:\n  # Options for `create_dataset` with h5py.\n  #   Type: object.\n  hdf5_creation_options:\n    chunks:\n      - 128\n      - 128\n    compression: gzip\n    compression_opts: 4\n    shuffle: true\n  # GDAL creation options for GeoTIFF files.\n  #   Type: array.\n  gtiff_creation_options:\n    - COMPRESS=lzw\n    - ZLEVEL=4\n    - BIGTIFF=yes\n    - TILED=yes\n    - INTERLEAVE=band\n    - BLOCKXSIZE=128\n    - BLOCKYSIZE=128\n  # Whether to add overviews to the output GeoTIFF files. This will increase file size, but\n  #   can be useful for visualizing the data with web mapping tools. See\n  #   https://gdal.org/programs/gdaladdo.html for more.\n  #   Type: boolean.\n  add_overviews: false\n  # List of overview levels to create (if `add_overviews=True`).\n  #   Type: array.\n  overview_levels:\n    - 4\n    - 8\n    - 16\n    - 32\n    - 64\n  # Specify an extra reference datetime in UTC. Adding this lets you to create and unwrap two\n  #   single reference networks; the later resets at the given date (e.g. for a large\n  #   earthquake event). If passing strings, formats accepted are YYYY-MM-\n  #   DD[T]HH:MM[:SS[.ffffff]][Z or []HH[:]MM], or YYYY-MM-DD.\n  #   Type: string | null.\n  extra_reference_date:\nps_options:\n  # Amplitude dispersion threshold to consider a pixel a PS.\n  #   Type: number.\n  amp_dispersion_threshold: 0.15\n# Paths to existing Amplitude Dispersion file (1 per SLC region) for PS update calculation.\n#   If none provided, computed using the input SLC stack.\n#   Type: array.\namplitude_dispersion_files: []\n# Paths to an existing Amplitude Mean files (1 per SLC region) for PS update calculation. If\n#   none provided, computed using the input SLC stack.\n#   Type: array.\namplitude_mean_files: []\n# Paths to layover/shadow binary masks, where 0 indicates a pixel in layover/shadow, 1 is a\n#   good pixel. If none provided, no masking is performed for layover/shadow.\n#   Type: array.\nlayover_shadow_mask_files: []\nphase_linking:\n  # Size of the ministack for sequential estimator.\n  #   Type: integer.\n  ministack_size: 100\n  # Maximum number of compressed images to use in sequential estimator. If there are more\n  #   ministacks than this, the earliest CCSLCs will be left out of the later stacks. .\n  #   Type: integer.\n  max_num_compressed: 100\n  # Index of the SLC to use as interferogram reference after phase linking. If not set, uses\n  #   the CompressedSlcPlan default.\n  #   Type: integer | null.\n  output_reference_idx: 0\n  half_window:\n    # Half window size (in pixels) for y direction.\n    #   Type: integer.\n    y: 12\n    # Half window size (in pixels) for x direction.\n    #   Type: integer.\n    x: 12\n  # Use EVD on the coherence instead of using the EMI algorithm.\n  #   Type: boolean.\n  use_evd: false\n  # Beta regularization parameter for correlation matrix inversion. 0 is no regularization.\n  #   Type: number.\n  beta: 0.0\n  # Snap correlation values in the coherence matrix below this value to 0.\n  #   Type: number.\n  zero_correlation_threshold: 0.0\n  # Method for finding SHPs during phase linking.\n  #   Type: string.\n  #   Options: ['glrt', 'ks', 'rect', 'rect'].\n  shp_method: glrt\n  # Significance level (probability of false alarm) for SHP tests. Lower numbers include more\n  #   pixels within the multilook window during covariance estimation.\n  #   Type: number.\n  shp_alpha: 0.001\n  # If True, pixels labeled as PS will get set to NaN during phase linking to avoid summing\n  #   their phase. Default of False means that the SHP algorithm will decide if a pixel should\n  #   be included, regardless of its PS label.\n  #   Type: boolean.\n  mask_input_ps: false\n  # StBAS parameter to include only nearest-N interferograms forphase linking. A\n  #   `baseline_lag` of `n` will only include the closest`n` interferograms. `baseline_line`\n  #   must be positive.\n  #   Type: integer | null.\n  baseline_lag:\n  # Plan for creating Compressed SLCs during phase linking.\n  #   Type: string.\n  #   Options: ['always_first', 'first_per_ministack', 'last_per_ministack'].\n  compressed_slc_plan: last_per_ministack\n  # Write out (and stitch, if processing multiple geocoded bursts) rasters containing the\n  #   Cramer-Rao Lower Bound (CRLB) estimates.\n  #   Type: boolean.\n  write_crlb: false\n  # Write out (and stitch, if processing multiple geocoded bursts) rasters containing the\n  #   sequential closure phase from the nearest-3 triplets in the coherence matrix.\n  #   Type: boolean.\n  write_closure_phase: false\ninterferogram_network:\n  # For single-reference network: Index of the reference image in the network.\n  #   Type: integer | null.\n  reference_idx:\n  # Max `n` to form the nearest-`n` interferograms by index.\n  #   Type: integer | null.\n  max_bandwidth:\n  # Maximum temporal baseline of interferograms.\n  #   Type: integer | null.\n  max_temporal_baseline:\n  # For manual-index network: list of (ref_idx, sec_idx) defining the interferograms to form.\n  #   Type: array | null.\n  indexes:\n    -   - -2\n        - -1\n    -   - -3\n        - -1\n    -   - -4\n        - -1\n    -   - -3\n        - -2\n    -   - -4\n        - -2\n    -   - -4\n        - -3\n    -   - -5\n        - -1\n    -   - -5\n        - -2\n    -   - -5\n        - -3\n    -   - -5\n        - -2\nunwrap_options:\n  # Whether to run the unwrapping step after wrapped phase estimation.\n  #   Type: boolean.\n  run_unwrap: true\n  # Whether to run Goldstein filtering step on wrapped interferogram.\n  #   Type: boolean.\n  run_goldstein: false\n  # Whether to run interpolation step on wrapped interferogram.\n  #   Type: boolean.\n  run_interpolation: true\n  # Phase unwrapping method.\n  #   Type: string.\n  #   Options: ['snaphu', 'icu', 'phass', 'spurt', 'whirlwind'].\n  unwrap_method: snaphu\n  # Number of interferograms to unwrap in parallel.\n  #   Type: integer.\n  n_parallel_jobs: 4\n  # Set wrapped phase/correlation to 0 where mask is 0 before unwrapping. .\n  #   Type: boolean.\n  zero_where_masked: false\n  preprocess_options:\n    # Adaptive phase (Goldstein) filter exponent parameter.\n    #   Type: number.\n    alpha: 0.5\n    # (for interpolation) Maximum radius to find scatterers.\n    #   Type: integer.\n    max_radius: 150\n    # Threshold on the sliding-window correlation to use for masking+interpolation.Pixels with\n    #   less than this value are replaced by a weighted combination of neighboring pixels.\n    #   Type: number.\n    interpolation_cor_threshold: 0.01\n    # Threshold on the phase similarity to use for masking+interpolation. Pixels with less than\n    #   this value are replaced by a weighted combination of neighboring pixels.\n    #   Type: number.\n    interpolation_similarity_threshold: 0.1\n    # (for interpolation) Set the pixels where we have masked + interpolated data to have 0\n    #   correlation for the unwrapper. If False, the interpolated pixels keep their old\n    #   correlation. If True, the behavior can be unwrapper dependent (the unwrapper may choose\n    #   to skip over these pixels when solving).\n    #   Type: boolean.\n    zero_correlation_where_interpolating: false\n  snaphu_options:\n    # Number of tiles to split the inputs into using SNAPHU's internal tiling.\n    #   Type: array.\n    ntiles:\n      - 5\n      - 5\n    # Amount of tile overlap (in pixels) along the (row, col) directions.\n    #   Type: array.\n    tile_overlap:\n      - 400\n      - 400\n    # Number of tiles to unwrap in parallel for each interferogram.\n    #   Type: integer.\n    n_parallel_tiles: 5\n    # Initialization method for SNAPHU.\n    #   Type: string.\n    #   Options: ['mcf', 'mst'].\n    init_method: mcf\n    # Statistical cost mode method for SNAPHU.\n    #   Type: string.\n    #   Options: ['defo', 'smooth'].\n    cost: smooth\n    # If True, after unwrapping with multiple tiles, an additional post-processing unwrapping\n    #   step is performed to re-optimize the unwrapped phase using a single tile.\n    #   Type: boolean.\n    single_tile_reoptimize: true\n  tophu_options:\n    # Number of tiles to split the inputs into.\n    #   Type: array.\n    ntiles:\n      - 1\n      - 1\n    # Extra multilook factor to use for the coarse unwrap.\n    #   Type: array.\n    downsample_factor:\n      - 1\n      - 1\n    # Initialization method for SNAPHU.\n    #   Type: string.\n    #   Options: ['mcf', 'mst'].\n    init_method: mcf\n    # Statistical cost mode method for SNAPHU.\n    #   Type: string.\n    #   Options: ['defo', 'smooth'].\n    cost: smooth\n  spurt_options:\n    # Temporal coherence to pick pixels used on an irregular grid.\n    #   Type: number.\n    temporal_coherence_threshold: 0.7\n    # Similarity to pick pixels used on an irregular grid. Any pixel with similarity above\n    #   `similarity_threshold` *or* above the temporal coherence threshold is chosen.\n    #   Type: number.\n    similarity_threshold: 0.5\n    # After running spurt, interpolate the values that were masked during unwrapping (which are\n    #   otherwise left as nan).\n    #   Type: boolean.\n    run_ambiguity_interpolation: true\n    general_settings:\n      # Tile up data spatially.\n      #   Type: boolean.\n      use_tiles: true\n    tiler_settings:\n      # Maximum number of tiles allowed.\n      #   Type: integer.\n      max_tiles: 25\n      # Number of points used for determining tiles based on density.\n      #   Type: integer.\n      target_points_for_generation: 120000\n      # Target points per tile when generating tiles.\n      #   Type: integer.\n      target_points_per_tile: 1400000\n      # Dilation factor of non-overlapping tiles. 0.05 would lead to 5 percent dilation of the\n      #   tile.\n      #   Type: number.\n      dilation_factor: 0.04\n    solver_settings:\n      # Number of workers for temporal unwrapping in parallel. Set value to <=0 to let workflow\n      #   use default workers (ncpus - 1).\n      #   Type: integer.\n      t_worker_count: 16\n      # Number of workers for spatial unwrapping in parallel. Set value to <=0 to let workflow use\n      #   (ncpus - 1).\n      #   Type: integer.\n      s_worker_count: 3\n      # Temporal unwrapping operations over spatial links are performed in batches and each batch\n      #   is solved in parallel.\n      #   Type: integer.\n      links_per_batch: 150000\n      # Temporal unwrapping costs.\n      #   Type: string.\n      #   Options: ['constant', 'distance', 'centroid'].\n      t_cost_type: distance\n      # Scale factor used to compute edge costs for temporal unwrapping.\n      #   Type: number.\n      t_cost_scale: 100.0\n      # Spatial unwrapping costs.\n      #   Type: string.\n      #   Options: ['constant', 'distance', 'centroid'].\n      s_cost_type: constant\n      # Scale factor used to compute edge costs for spatial unwrapping.\n      #   Type: number.\n      s_cost_scale: 100.0\n      # Number of tiles to process in parallel. Set to 0 for all tiles.\n      #   Type: integer.\n      num_parallel_tiles: 1\n    merger_settings:\n      # Minimum number of overlap pixels to be considered valid.\n      #   Type: integer.\n      min_overlap_points: 25\n      # Currently, only 'dirichlet' is supported.\n      #   Type: dirichlet.\n      #   Options: ['dirichlet'].\n      method: dirichlet\n      # Method used to estimate bulk offset between tiles.\n      #   Type: string.\n      #   Options: ['integer', 'L2'].\n      bulk_method: L2\n      # Number of interferograms to merge in one batch. Use zero to merge all interferograms in a\n      #   single batch.\n      #   Type: integer.\n      num_parallel_ifgs: 21\ntimeseries_options:\n  # Whether to run the inversion step after unwrapping, if more than  a single-reference\n  #   network is used.\n  #   Type: boolean.\n  run_inversion: true\n  # Norm to use during timeseries inversion.\n  #   Type: string.\n  #   Options: ['L1', 'L2'].\n  method: L1\n  # Reference point (row, col) used if performing a time series inversion. If not provided, a\n  #   point will be selected from a consistent connected component with low amplitude\n  #   dispersion.\n  #   Type: array | null.\n  reference_point:\n  # Run the velocity estimation from the phase time series.\n  #   Type: boolean.\n  run_velocity: false\n  # If providing a mask file, whether to apply the mask to the timeseries. If True, the time\n  #   series rasters will zero out pixels labeled as 0 in the mask file.\n  #   Type: boolean.\n  apply_mask_to_timeseries: false\n  # Pixels with correlation below this value will be masked out.\n  #   Type: number.\n  correlation_threshold: 0.0\n  # Size (rows, columns) of blocks of data to load at a time. 3D dimension is number of\n  #   interferograms (during inversion) and number of SLC dates (during velocity fitting).\n  #   Type: array.\n  block_shape:\n    - 256\n    - 256\n  # Number of parallel blocks to process at once.\n  #   Type: integer.\n  num_parallel_blocks: 4\ncorrection_options:\n  ionosphere_files:\n    - dynamic_ancillary_files/gunw_files/NISAR_L2_PR_GUNW_004_151_A_011_005_4000_SH_20251108T155041_20251108T155058_20251120T155041_20251120T155058_X05010_N_P_J_001.h5\n    - dynamic_ancillary_files/gunw_files/NISAR_L2_PR_GUNW_005_151_A_011_006_4000_SH_20251120T155041_20251120T155058_20251202T155042_20251202T155059_X05010_N_P_J_001.h5\n    - dynamic_ancillary_files/gunw_files/NISAR_L2_PR_GUNW_006_151_A_011_008_4000_SH_20251202T155042_20251202T155059_20251226T155043_20251226T155100_X05010_N_P_J_001.h5\n    - dynamic_ancillary_files/gunw_files/NISAR_L2_PR_GUNW_008_151_A_011_009_4000_SH_20251226T155043_20251226T155100_20260107T155044_20260107T155100_X05010_N_P_J_001.h5\n    - dynamic_ancillary_files/gunw_files/NISAR_L2_PR_GUNW_009_151_A_011_010_4000_SH_20260107T155044_20260107T155100_20260119T155044_20260119T155101_X05010_N_P_J_001.h5\n  geometry_files: []\n  dem_file:\nsubdataset: /science/LSAR/GSLC/grids/frequencyA/HH\nrecommended_temporal_coherence_threshold: 0.6\nrecommended_similarity_threshold: 0.3\nrecommended_use_conncomp: false\nspatial_wavelength_cutoff: 30000.0\nbrowse_image_vmin_vmax:\n  - -0.05\n  - 0.05\nnum_parallel_products: 4\nforward_mode_network_size: 4\n" vs. b"input_options:\n  # If passing HDF5/NetCDF files, subdataset to use from CSLC files. .\n  #   Type: string | null.\n  subdataset: /science/LSAR/GSLC/grids/frequencyA/HH\n  # Format of dates contained in CSLC filenames.\n  #   Type: string.\n  cslc_date_fmt: '%Y%m%d'\n  # Radar wavelength (in meters) of the transmitted data. used to convert the units in the\n  #   rasters in `timeseries/` to from radians to meters. If None and sensor is not\n  #   recognized, outputs remain in radians.\n  #   Type: number | null.\n  wavelength: 0.2419632429378531\n# Mask file used to ignore low correlation/bad data (e.g water mask). Convention is 0 for no\n#   data/invalid, and 1 for good data. Dtype must be uint8.\n#   Type: string | null.\nmask_file: /work/scratch/forward/water_binary_mask.tif\n# Name of sub-directory to use for writing output files.\n#   Type: string.\nwork_directory: /work/scratch/forward\n# Don't resolve filepaths that are given as relative to be absolute.\n#   Type: boolean.\nkeep_paths_relative: false\nworker_settings:\n  # Whether to use GPU for processing (if available).\n  #   Type: boolean.\n  gpu_enabled: false\n  # Number of threads to use per worker. This sets the OMP_NUM_THREADS environment variable in\n  #   each python process.\n  #   Type: integer.\n  threads_per_worker: 2\n  # If processing separate spatial bursts, number of bursts to run in parallel for wrapped-\n  #   phase-estimation. For large, single-swath SLC stacks (e.g. UAVSAR, NISAR), this sets the\n  #   number of chunks processed in parallel during phase linking.\n  #   Type: integer.\n  n_parallel_bursts: 1\n  # Size (rows, columns) of blocks of data to load at a time.\n  #   Type: array.\n  block_shape:\n    - 512\n    - 512\n# Path to output log file (in addition to logging to `stderr`). Default logs to\n#   `dolphin.log` within `work_directory`.\n#   Type: string | null.\nlog_file: scratch/forward/log_sas.log\n# REQUIRED: list of CSLC files, or newline-delimited file containing list of CSLC files.\n#   Type: array.\ncslc_file_list:\n  - /work/input_slcs/NISAR_L2_PR_GSLC_004_151_A_011_4005_DHDH_A_20251108T155041_20251108T155058_X05009_N_P_J_001.h5\n  - /work/input_slcs/NISAR_L2_PR_GSLC_005_151_A_011_4005_DHDH_A_20251120T155041_20251120T155058_X05009_N_P_J_001.h5\n  - /work/input_slcs/NISAR_L2_PR_GSLC_006_151_A_011_4005_DHDH_A_20251202T155042_20251202T155059_X05009_N_P_J_001.h5\n  - /work/input_slcs/NISAR_L2_PR_GSLC_008_151_A_011_4005_DHDH_A_20251226T155043_20251226T155100_X05009_N_P_J_001.h5\n  - /work/input_slcs/NISAR_L2_PR_GSLC_009_151_A_011_4005_DHDH_A_20260107T155044_20260107T155100_X05010_N_P_J_001.h5\n  - /work/input_slcs/NISAR_L2_PR_GSLC_010_151_A_011_4005_DHDH_A_20260119T155044_20260119T155101_X05010_N_P_J_001.h5\noutput_options:\n  strides:\n    # Decimation factor (stride) in the y/row direction.\n    #   Type: integer.\n    y: 12\n    # Decimation factor (stride) in the x/column direction.\n    #   Type: integer.\n    x: 12\n  # EPSG code of desired output products (for geocoded SLCs only). If None, uses the most\n  #   common projection of the input data.\n  #   Type: integer | null.\n  epsg: 32605\n  # Area of interest: [left, bottom, right, top] coordinates. e.g.\n  #   `bbox=[-150.2,65.0,-150.1,65.5]`.\n  #   Type: array | null.\n  bounds:\n    - 55440.0\n    - 1914480.0\n    - 395280.0\n    - 2247840.0\n  # EPSG code for the `bounds` or `bounds_wkt` coordinates, if specified.\n  #   Type: integer | null.\n  bounds_epsg: 32605\n  # Area of interest as a simple Polygon in well-known-text (WKT) format. Can pass a string,\n  #   or a `.wkt` filename containing the Polygon text.\n  #   Type: string | null.\n  bounds_wkt:\n  # Options for `create_dataset` with h5py.\n  #   Type: object.\n  hdf5_creation_options:\n    chunks:\n      - 128\n      - 128\n    compression: gzip\n    compression_opts: 4\n    shuffle: true\n  # GDAL creation options for GeoTIFF files.\n  #   Type: array.\n  gtiff_creation_options:\n    - COMPRESS=lzw\n    - ZLEVEL=4\n    - BIGTIFF=yes\n    - TILED=yes\n    - INTERLEAVE=band\n    - BLOCKXSIZE=128\n    - BLOCKYSIZE=128\n  # Whether to add overviews to the output GeoTIFF files. This will increase file size, but\n  #   can be useful for visualizing the data with web mapping tools. See\n  #   https://gdal.org/programs/gdaladdo.html for more.\n  #   Type: boolean.\n  add_overviews: false\n  # List of overview levels to create (if `add_overviews=True`).\n  #   Type: array.\n  overview_levels:\n    - 4\n    - 8\n    - 16\n    - 32\n    - 64\n  # Specify an extra reference datetime in UTC. Adding this lets you to create and unwrap two\n  #   single reference networks; the later resets at the given date (e.g. for a large\n  #   earthquake event). If passing strings, formats accepted are YYYY-MM-\n  #   DD[T]HH:MM[:SS[.ffffff]][Z or []HH[:]MM], or YYYY-MM-DD.\n  #   Type: string | null.\n  extra_reference_date:\nps_options:\n  # Amplitude dispersion threshold to consider a pixel a PS.\n  #   Type: number.\n  amp_dispersion_threshold: 0.15\n# Paths to existing Amplitude Dispersion file (1 per SLC region) for PS update calculation.\n#   If none provided, computed using the input SLC stack.\n#   Type: array.\namplitude_dispersion_files: []\n# Paths to an existing Amplitude Mean files (1 per SLC region) for PS update calculation. If\n#   none provided, computed using the input SLC stack.\n#   Type: array.\namplitude_mean_files: []\n# Paths to layover/shadow binary masks, where 0 indicates a pixel in layover/shadow, 1 is a\n#   good pixel. If none provided, no masking is performed for layover/shadow.\n#   Type: array.\nlayover_shadow_mask_files: []\nphase_linking:\n  # Size of the ministack for sequential estimator.\n  #   Type: integer.\n  ministack_size: 100\n  # Maximum number of compressed images to use in sequential estimator. If there are more\n  #   ministacks than this, the earliest CCSLCs will be left out of the later stacks. .\n  #   Type: integer.\n  max_num_compressed: 100\n  # Index of the SLC to use as interferogram reference after phase linking. If not set, uses\n  #   the CompressedSlcPlan default.\n  #   Type: integer | null.\n  output_reference_idx: 0\n  half_window:\n    # Half window size (in pixels) for y direction.\n    #   Type: integer.\n    y: 12\n    # Half window size (in pixels) for x direction.\n    #   Type: integer.\n    x: 12\n  # Use EVD on the coherence instead of using the EMI algorithm.\n  #   Type: boolean.\n  use_evd: false\n  # Beta regularization parameter for correlation matrix inversion. 0 is no regularization.\n  #   Type: number.\n  beta: 0.0\n  # Snap correlation values in the coherence matrix below this value to 0.\n  #   Type: number.\n  zero_correlation_threshold: 0.0\n  # Method for finding SHPs during phase linking.\n  #   Type: string.\n  #   Options: ['glrt', 'ks', 'rect', 'rect'].\n  shp_method: glrt\n  # Significance level (probability of false alarm) for SHP tests. Lower numbers include more\n  #   pixels within the multilook window during covariance estimation.\n  #   Type: number.\n  shp_alpha: 0.001\n  # If True, pixels labeled as PS will get set to NaN during phase linking to avoid summing\n  #   their phase. Default of False means that the SHP algorithm will decide if a pixel should\n  #   be included, regardless of its PS label.\n  #   Type: boolean.\n  mask_input_ps: false\n  # StBAS parameter to include only nearest-N interferograms forphase linking. A\n  #   `baseline_lag` of `n` will only include the closest`n` interferograms. `baseline_line`\n  #   must be positive.\n  #   Type: integer | null.\n  baseline_lag:\n  # Plan for creating Compressed SLCs during phase linking.\n  #   Type: string.\n  #   Options: ['always_first', 'first_per_ministack', 'last_per_ministack'].\n  compressed_slc_plan: last_per_ministack\n  # Write out (and stitch, if processing multiple geocoded bursts) rasters containing the\n  #   Cramer-Rao Lower Bound (CRLB) estimates.\n  #   Type: boolean.\n  write_crlb: false\n  # Write out (and stitch, if processing multiple geocoded bursts) rasters containing the\n  #   sequential closure phase from the nearest-3 triplets in the coherence matrix.\n  #   Type: boolean.\n  write_closure_phase: false\ninterferogram_network:\n  # For single-reference network: Index of the reference image in the network.\n  #   Type: integer | null.\n  reference_idx:\n  # Max `n` to form the nearest-`n` interferograms by index.\n  #   Type: integer | null.\n  max_bandwidth:\n  # Maximum temporal baseline of interferograms.\n  #   Type: integer | null.\n  max_temporal_baseline:\n  # For manual-index network: list of (ref_idx, sec_idx) defining the interferograms to form.\n  #   Type: array | null.\n  indexes:\n    -   - -2\n        - -1\n    -   - -3\n        - -1\n    -   - -4\n        - -1\n    -   - -3\n        - -2\n    -   - -4\n        - -2\n    -   - -4\n        - -3\n    -   - -5\n        - -1\n    -   - -5\n        - -2\n    -   - -5\n        - -3\n    -   - -5\n        - -2\nunwrap_options:\n  # Whether to run the unwrapping step after wrapped phase estimation.\n  #   Type: boolean.\n  run_unwrap: true\n  # Whether to run Goldstein filtering step on wrapped interferogram.\n  #   Type: boolean.\n  run_goldstein: false\n  # Whether to run interpolation step on wrapped interferogram.\n  #   Type: boolean.\n  run_interpolation: true\n  # Phase unwrapping method.\n  #   Type: string.\n  #   Options: ['snaphu', 'icu', 'phass', 'spurt', 'whirlwind'].\n  unwrap_method: snaphu\n  # Number of interferograms to unwrap in parallel.\n  #   Type: integer.\n  n_parallel_jobs: 4\n  # Set wrapped phase/correlation to 0 where mask is 0 before unwrapping. .\n  #   Type: boolean.\n  zero_where_masked: false\n  preprocess_options:\n    # Adaptive phase (Goldstein) filter exponent parameter.\n    #   Type: number.\n    alpha: 0.5\n    # (for interpolation) Maximum radius to find scatterers.\n    #   Type: integer.\n    max_radius: 150\n    # Threshold on the sliding-window correlation to use for masking+interpolation.Pixels with\n    #   less than this value are replaced by a weighted combination of neighboring pixels.\n    #   Type: number.\n    interpolation_cor_threshold: 0.01\n    # Threshold on the phase similarity to use for masking+interpolation. Pixels with less than\n    #   this value are replaced by a weighted combination of neighboring pixels.\n    #   Type: number.\n    interpolation_similarity_threshold: 0.1\n    # (for interpolation) Set the pixels where we have masked + interpolated data to have 0\n    #   correlation for the unwrapper. If False, the interpolated pixels keep their old\n    #   correlation. If True, the behavior can be unwrapper dependent (the unwrapper may choose\n    #   to skip over these pixels when solving).\n    #   Type: boolean.\n    zero_correlation_where_interpolating: false\n  snaphu_options:\n    # Number of tiles to split the inputs into using SNAPHU's internal tiling.\n    #   Type: array.\n    ntiles:\n      - 5\n      - 5\n    # Amount of tile overlap (in pixels) along the (row, col) directions.\n    #   Type: array.\n    tile_overlap:\n      - 400\n      - 400\n    # Number of tiles to unwrap in parallel for each interferogram.\n    #   Type: integer.\n    n_parallel_tiles: 5\n    # Initialization method for SNAPHU.\n    #   Type: string.\n    #   Options: ['mcf', 'mst'].\n    init_method: mcf\n    # Statistical cost mode method for SNAPHU.\n    #   Type: string.\n    #   Options: ['defo', 'smooth'].\n    cost: smooth\n    # If True, after unwrapping with multiple tiles, an additional post-processing unwrapping\n    #   step is performed to re-optimize the unwrapped phase using a single tile.\n    #   Type: boolean.\n    single_tile_reoptimize: true\n  tophu_options:\n    # Number of tiles to split the inputs into.\n    #   Type: array.\n    ntiles:\n      - 1\n      - 1\n    # Extra multilook factor to use for the coarse unwrap.\n    #   Type: array.\n    downsample_factor:\n      - 1\n      - 1\n    # Initialization method for SNAPHU.\n    #   Type: string.\n    #   Options: ['mcf', 'mst'].\n    init_method: mcf\n    # Statistical cost mode method for SNAPHU.\n    #   Type: string.\n    #   Options: ['defo', 'smooth'].\n    cost: smooth\n  spurt_options:\n    # Temporal coherence to pick pixels used on an irregular grid.\n    #   Type: number.\n    temporal_coherence_threshold: 0.7\n    # Similarity to pick pixels used on an irregular grid. Any pixel with similarity above\n    #   `similarity_threshold` *or* above the temporal coherence threshold is chosen.\n    #   Type: number.\n    similarity_threshold: 0.5\n    # After running spurt, interpolate the values that were masked during unwrapping (which are\n    #   otherwise left as nan).\n    #   Type: boolean.\n    run_ambiguity_interpolation: true\n    general_settings:\n      # Tile up data spatially.\n      #   Type: boolean.\n      use_tiles: true\n    tiler_settings:\n      # Maximum number of tiles allowed.\n      #   Type: integer.\n      max_tiles: 25\n      # Number of points used for determining tiles based on density.\n      #   Type: integer.\n      target_points_for_generation: 120000\n      # Target points per tile when generating tiles.\n      #   Type: integer.\n      target_points_per_tile: 1400000\n      # Dilation factor of non-overlapping tiles. 0.05 would lead to 5 percent dilation of the\n      #   tile.\n      #   Type: number.\n      dilation_factor: 0.04\n    solver_settings:\n      # Number of workers for temporal unwrapping in parallel. Set value to <=0 to let workflow\n      #   use default workers (ncpus - 1).\n      #   Type: integer.\n      t_worker_count: 16\n      # Number of workers for spatial unwrapping in parallel. Set value to <=0 to let workflow use\n      #   (ncpus - 1).\n      #   Type: integer.\n      s_worker_count: 3\n      # Temporal unwrapping operations over spatial links are performed in batches and each batch\n      #   is solved in parallel.\n      #   Type: integer.\n      links_per_batch: 150000\n      # Temporal unwrapping costs.\n      #   Type: string.\n      #   Options: ['constant', 'distance', 'centroid'].\n      t_cost_type: distance\n      # Scale factor used to compute edge costs for temporal unwrapping.\n      #   Type: number.\n      t_cost_scale: 100.0\n      # Spatial unwrapping costs.\n      #   Type: string.\n      #   Options: ['constant', 'distance', 'centroid'].\n      s_cost_type: constant\n      # Scale factor used to compute edge costs for spatial unwrapping.\n      #   Type: number.\n      s_cost_scale: 100.0\n      # Number of tiles to process in parallel. Set to 0 for all tiles.\n      #   Type: integer.\n      num_parallel_tiles: 1\n    merger_settings:\n      # Minimum number of overlap pixels to be considered valid.\n      #   Type: integer.\n      min_overlap_points: 25\n      # Currently, only 'dirichlet' is supported.\n      #   Type: dirichlet.\n      #   Options: ['dirichlet'].\n      method: dirichlet\n      # Method used to estimate bulk offset between tiles.\n      #   Type: string.\n      #   Options: ['integer', 'L2'].\n      bulk_method: L2\n      # Number of interferograms to merge in one batch. Use zero to merge all interferograms in a\n      #   single batch.\n      #   Type: integer.\n      num_parallel_ifgs: 21\ntimeseries_options:\n  # Whether to run the inversion step after unwrapping, if more than  a single-reference\n  #   network is used.\n  #   Type: boolean.\n  run_inversion: true\n  # Norm to use during timeseries inversion.\n  #   Type: string.\n  #   Options: ['L1', 'L2'].\n  method: L1\n  # Reference point (row, col) used if performing a time series inversion. If not provided, a\n  #   point will be selected from a consistent connected component with low amplitude\n  #   dispersion.\n  #   Type: array | null.\n  reference_point:\n  # Run the velocity estimation from the phase time series.\n  #   Type: boolean.\n  run_velocity: false\n  # If providing a mask file, whether to apply the mask to the timeseries. If True, the time\n  #   series rasters will zero out pixels labeled as 0 in the mask file.\n  #   Type: boolean.\n  apply_mask_to_timeseries: false\n  # Pixels with correlation below this value will be masked out.\n  #   Type: number.\n  correlation_threshold: 0.0\n  # Size (rows, columns) of blocks of data to load at a time. 3D dimension is number of\n  #   interferograms (during inversion) and number of SLC dates (during velocity fitting).\n  #   Type: array.\n  block_shape:\n    - 256\n    - 256\n  # Number of parallel blocks to process at once.\n  #   Type: integer.\n  num_parallel_blocks: 4\ncorrection_options:\n  ionosphere_files:\n    - dynamic_ancillary_files/gunw_files/NISAR_L2_PR_GUNW_004_151_A_011_005_4000_SH_20251108T155041_20251108T155058_20251120T155041_20251120T155058_X05010_N_P_J_001.h5\n    - dynamic_ancillary_files/gunw_files/NISAR_L2_PR_GUNW_005_151_A_011_006_4000_SH_20251120T155041_20251120T155058_20251202T155042_20251202T155059_X05010_N_P_J_001.h5\n    - dynamic_ancillary_files/gunw_files/NISAR_L2_PR_GUNW_006_151_A_011_008_4000_SH_20251202T155042_20251202T155059_20251226T155043_20251226T155100_X05010_N_P_J_001.h5\n    - dynamic_ancillary_files/gunw_files/NISAR_L2_PR_GUNW_008_151_A_011_009_4000_SH_20251226T155043_20251226T155100_20260107T155044_20260107T155100_X05010_N_P_J_001.h5\n    - dynamic_ancillary_files/gunw_files/NISAR_L2_PR_GUNW_009_151_A_011_010_4000_SH_20260107T155044_20260107T155100_20260119T155044_20260119T155101_X05010_N_P_J_001.h5\n  geometry_files: []\n  dem_file:\nsubdataset: /science/LSAR/GSLC/grids/frequencyA/HH\nrecommended_temporal_coherence_threshold: 0.6\nrecommended_similarity_threshold: 0.3\nrecommended_use_conncomp: false\nspatial_wavelength_cutoff: 30000.0\nbrowse_image_vmin_vmax:\n  - -0.05\n  - 0.05\nnum_parallel_products: 4\nforward_mode_network_size: 4\n"
[INFO|validate|L506] 2026-03-05T17:40:07+0000: Checking geospatial metadata...
[INFO|validate|L512] 2026-03-05T17:40:07+0000: Files golden_output/forward/20260107_20260119.nc and output/forward/20260107_20260119.nc match.
```

</details>

<details>
<summary>Historical mode product comparison</summary>

```
$ for f in `find golden_output/historical/ -type f -iname '*.nc' | sed 's|^.*/||'`; do docker run --rm --user $(id -u):$(id -g) --volume $(pwd):/work opera/disp-nisar:0.2.0 disp-nisar validate golden_output/historical/$f output/historical/$f; done
Matplotlib created a temporary cache directory at /tmp/matplotlib-0pz56308 because the default path (/home/mamba/.cache/matplotlib) is not a writable directory; it is highly recommended to set the MPLCONFIGDIR environment variable to a writable directory, in particular to speed up the import of Matplotlib and to better support multiprocessing.
[INFO|validate|L502] 2026-03-03T15:29:00+0000: Comparing HDF5 contents...
[INFO|validate|L194] 2026-03-03T15:29:00+0000: Checking connected component labels...
[INFO|validate|L225] 2026-03-03T15:29:01+0000: Test unwrapped area: 9000769/125876736 (7.150%)
[INFO|validate|L226] 2026-03-03T15:29:01+0000: Reference unwrapped area: 9000769/125876736 (7.150%)
[INFO|validate|L227] 2026-03-03T15:29:01+0000: Intersection/Reference: 9000769/9000769 (100.000%)
[INFO|validate|L228] 2026-03-03T15:29:01+0000: Intersection/Union: 9000769/9000769 (100.000%)
Traceback (most recent call last):
  File "/opt/conda/bin/disp-nisar", line 8, in <module>
    sys.exit(cli_app())
             ^^^^^^^^^
  File "/opt/conda/lib/python3.12/site-packages/click/core.py", line 1157, in __call__
    return self.main(*args, **kwargs)
           ^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/opt/conda/lib/python3.12/site-packages/click/core.py", line 1078, in main
    rv = self.invoke(ctx)
         ^^^^^^^^^^^^^^^^
  File "/opt/conda/lib/python3.12/site-packages/click/core.py", line 1688, in invoke
    return _process_result(sub_ctx.command.invoke(sub_ctx))
                           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/opt/conda/lib/python3.12/site-packages/click/core.py", line 1434, in invoke
    return ctx.invoke(self.callback, **ctx.params)
           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/opt/conda/lib/python3.12/site-packages/click/core.py", line 783, in invoke
    return __callback(*args, **kwargs)
           ^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/opt/conda/lib/python3.12/site-packages/disp_nisar/cli/validate.py", line 15, in validate
    compare(golden, test, data_dset)
  File "/opt/conda/lib/python3.12/site-packages/disp_nisar/validate.py", line 504, in compare
    compare_groups(hf_g, hf_t)
  File "/opt/conda/lib/python3.12/site-packages/disp_nisar/validate.py", line 66, in compare_groups
    compare_groups(
  File "/opt/conda/lib/python3.12/site-packages/disp_nisar/validate.py", line 75, in compare_groups
    _compare_datasets_attr(golden_dataset, test_dataset)
  File "/opt/conda/lib/python3.12/site-packages/disp_nisar/validate.py", line 121, in _compare_datasets_attr
    raise ComparisonError(
disp_nisar.validate.ComparisonError: /corrections/y attribute keys do not match: <KeysViewHDF5 ['_Netcdf4Dimid', 'CLASS', 'NAME', '_Netcdf4Coordinates', 'standard_name', 'long_name', 'units', 'REFERENCE_LIST']> vs <KeysViewHDF5 ['_Netcdf4Dimid', 'CLASS', 'NAME', 'standard_name', 'long_name', 'units', 'REFERENCE_LIST']>
Matplotlib created a temporary cache directory at /tmp/matplotlib-x931p5qp because the default path (/home/mamba/.cache/matplotlib) is not a writable directory; it is highly recommended to set the MPLCONFIGDIR environment variable to a writable directory, in particular to speed up the import of Matplotlib and to better support multiprocessing.
[INFO|validate|L502] 2026-03-03T15:29:04+0000: Comparing HDF5 contents...
[INFO|validate|L194] 2026-03-03T15:29:04+0000: Checking connected component labels...
[INFO|validate|L225] 2026-03-03T15:29:06+0000: Test unwrapped area: 9011724/125876736 (7.159%)
[INFO|validate|L226] 2026-03-03T15:29:06+0000: Reference unwrapped area: 9011724/125876736 (7.159%)
[INFO|validate|L227] 2026-03-03T15:29:06+0000: Intersection/Reference: 9011724/9011724 (100.000%)
[INFO|validate|L228] 2026-03-03T15:29:06+0000: Intersection/Union: 9011724/9011724 (100.000%)
Traceback (most recent call last):
  File "/opt/conda/bin/disp-nisar", line 8, in <module>
    sys.exit(cli_app())
             ^^^^^^^^^
  File "/opt/conda/lib/python3.12/site-packages/click/core.py", line 1157, in __call__
    return self.main(*args, **kwargs)
           ^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/opt/conda/lib/python3.12/site-packages/click/core.py", line 1078, in main
    rv = self.invoke(ctx)
         ^^^^^^^^^^^^^^^^
  File "/opt/conda/lib/python3.12/site-packages/click/core.py", line 1688, in invoke
    return _process_result(sub_ctx.command.invoke(sub_ctx))
                           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/opt/conda/lib/python3.12/site-packages/click/core.py", line 1434, in invoke
    return ctx.invoke(self.callback, **ctx.params)
           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/opt/conda/lib/python3.12/site-packages/click/core.py", line 783, in invoke
    return __callback(*args, **kwargs)
           ^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/opt/conda/lib/python3.12/site-packages/disp_nisar/cli/validate.py", line 15, in validate
    compare(golden, test, data_dset)
  File "/opt/conda/lib/python3.12/site-packages/disp_nisar/validate.py", line 504, in compare
    compare_groups(hf_g, hf_t)
  File "/opt/conda/lib/python3.12/site-packages/disp_nisar/validate.py", line 66, in compare_groups
    compare_groups(
  File "/opt/conda/lib/python3.12/site-packages/disp_nisar/validate.py", line 75, in compare_groups
    _compare_datasets_attr(golden_dataset, test_dataset)
  File "/opt/conda/lib/python3.12/site-packages/disp_nisar/validate.py", line 121, in _compare_datasets_attr
    raise ComparisonError(
disp_nisar.validate.ComparisonError: /corrections/y attribute keys do not match: <KeysViewHDF5 ['_Netcdf4Dimid', 'CLASS', 'NAME', '_Netcdf4Coordinates', 'standard_name', 'long_name', 'units', 'REFERENCE_LIST']> vs <KeysViewHDF5 ['_Netcdf4Dimid', 'CLASS', 'NAME', 'standard_name', 'long_name', 'units', 'REFERENCE_LIST']>
Matplotlib created a temporary cache directory at /tmp/matplotlib-9nvffbq7 because the default path (/home/mamba/.cache/matplotlib) is not a writable directory; it is highly recommended to set the MPLCONFIGDIR environment variable to a writable directory, in particular to speed up the import of Matplotlib and to better support multiprocessing.
[INFO|validate|L502] 2026-03-03T15:29:09+0000: Comparing HDF5 contents...
[INFO|validate|L194] 2026-03-03T15:29:09+0000: Checking connected component labels...
[INFO|validate|L225] 2026-03-03T15:29:11+0000: Test unwrapped area: 8939529/125876736 (7.102%)
[INFO|validate|L226] 2026-03-03T15:29:11+0000: Reference unwrapped area: 8939529/125876736 (7.102%)
[INFO|validate|L227] 2026-03-03T15:29:11+0000: Intersection/Reference: 8939529/8939529 (100.000%)
[INFO|validate|L228] 2026-03-03T15:29:11+0000: Intersection/Union: 8939529/8939529 (100.000%)
Traceback (most recent call last):
  File "/opt/conda/bin/disp-nisar", line 8, in <module>
    sys.exit(cli_app())
             ^^^^^^^^^
  File "/opt/conda/lib/python3.12/site-packages/click/core.py", line 1157, in __call__
    return self.main(*args, **kwargs)
           ^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/opt/conda/lib/python3.12/site-packages/click/core.py", line 1078, in main
    rv = self.invoke(ctx)
         ^^^^^^^^^^^^^^^^
  File "/opt/conda/lib/python3.12/site-packages/click/core.py", line 1688, in invoke
    return _process_result(sub_ctx.command.invoke(sub_ctx))
                           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/opt/conda/lib/python3.12/site-packages/click/core.py", line 1434, in invoke
    return ctx.invoke(self.callback, **ctx.params)
           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/opt/conda/lib/python3.12/site-packages/click/core.py", line 783, in invoke
    return __callback(*args, **kwargs)
           ^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/opt/conda/lib/python3.12/site-packages/disp_nisar/cli/validate.py", line 15, in validate
    compare(golden, test, data_dset)
  File "/opt/conda/lib/python3.12/site-packages/disp_nisar/validate.py", line 504, in compare
    compare_groups(hf_g, hf_t)
  File "/opt/conda/lib/python3.12/site-packages/disp_nisar/validate.py", line 66, in compare_groups
    compare_groups(
  File "/opt/conda/lib/python3.12/site-packages/disp_nisar/validate.py", line 75, in compare_groups
    _compare_datasets_attr(golden_dataset, test_dataset)
  File "/opt/conda/lib/python3.12/site-packages/disp_nisar/validate.py", line 121, in _compare_datasets_attr
    raise ComparisonError(
disp_nisar.validate.ComparisonError: /corrections/y attribute keys do not match: <KeysViewHDF5 ['_Netcdf4Dimid', 'CLASS', 'NAME', '_Netcdf4Coordinates', 'standard_name', 'long_name', 'units', 'REFERENCE_LIST']> vs <KeysViewHDF5 ['_Netcdf4Dimid', 'CLASS', 'NAME', 'standard_name', 'long_name', 'units', 'REFERENCE_LIST']>
Matplotlib created a temporary cache directory at /tmp/matplotlib-r1jghg9_ because the default path (/home/mamba/.cache/matplotlib) is not a writable directory; it is highly recommended to set the MPLCONFIGDIR environment variable to a writable directory, in particular to speed up the import of Matplotlib and to better support multiprocessing.
[INFO|validate|L502] 2026-03-03T15:29:14+0000: Comparing HDF5 contents...
[INFO|validate|L194] 2026-03-03T15:29:14+0000: Checking connected component labels...
[INFO|validate|L225] 2026-03-03T15:29:15+0000: Test unwrapped area: 8997364/125876736 (7.148%)
[INFO|validate|L226] 2026-03-03T15:29:15+0000: Reference unwrapped area: 8997364/125876736 (7.148%)
[INFO|validate|L227] 2026-03-03T15:29:15+0000: Intersection/Reference: 8997364/8997364 (100.000%)
[INFO|validate|L228] 2026-03-03T15:29:15+0000: Intersection/Union: 8997364/8997364 (100.000%)
Traceback (most recent call last):
  File "/opt/conda/bin/disp-nisar", line 8, in <module>
    sys.exit(cli_app())
             ^^^^^^^^^
  File "/opt/conda/lib/python3.12/site-packages/click/core.py", line 1157, in __call__
    return self.main(*args, **kwargs)
           ^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/opt/conda/lib/python3.12/site-packages/click/core.py", line 1078, in main
    rv = self.invoke(ctx)
         ^^^^^^^^^^^^^^^^
  File "/opt/conda/lib/python3.12/site-packages/click/core.py", line 1688, in invoke
    return _process_result(sub_ctx.command.invoke(sub_ctx))
                           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/opt/conda/lib/python3.12/site-packages/click/core.py", line 1434, in invoke
    return ctx.invoke(self.callback, **ctx.params)
           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/opt/conda/lib/python3.12/site-packages/click/core.py", line 783, in invoke
    return __callback(*args, **kwargs)
           ^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/opt/conda/lib/python3.12/site-packages/disp_nisar/cli/validate.py", line 15, in validate
    compare(golden, test, data_dset)
  File "/opt/conda/lib/python3.12/site-packages/disp_nisar/validate.py", line 504, in compare
    compare_groups(hf_g, hf_t)
  File "/opt/conda/lib/python3.12/site-packages/disp_nisar/validate.py", line 66, in compare_groups
    compare_groups(
  File "/opt/conda/lib/python3.12/site-packages/disp_nisar/validate.py", line 75, in compare_groups
    _compare_datasets_attr(golden_dataset, test_dataset)
  File "/opt/conda/lib/python3.12/site-packages/disp_nisar/validate.py", line 121, in _compare_datasets_attr
    raise ComparisonError(
disp_nisar.validate.ComparisonError: /corrections/y attribute keys do not match: <KeysViewHDF5 ['_Netcdf4Dimid', 'CLASS', 'NAME', '_Netcdf4Coordinates', 'standard_name', 'long_name', 'units', 'REFERENCE_LIST']> vs <KeysViewHDF5 ['_Netcdf4Dimid', 'CLASS', 'NAME', 'standard_name', 'long_name', 'units', 'REFERENCE_LIST']>
Matplotlib created a temporary cache directory at /tmp/matplotlib-cab37keh because the default path (/home/mamba/.cache/matplotlib) is not a writable directory; it is highly recommended to set the MPLCONFIGDIR environment variable to a writable directory, in particular to speed up the import of Matplotlib and to better support multiprocessing.
[INFO|validate|L502] 2026-03-03T15:29:19+0000: Comparing HDF5 contents...
[INFO|validate|L194] 2026-03-03T15:29:19+0000: Checking connected component labels...
[INFO|validate|L225] 2026-03-03T15:29:20+0000: Test unwrapped area: 8945581/125876736 (7.107%)
[INFO|validate|L226] 2026-03-03T15:29:20+0000: Reference unwrapped area: 8945581/125876736 (7.107%)
[INFO|validate|L227] 2026-03-03T15:29:20+0000: Intersection/Reference: 8945581/8945581 (100.000%)
[INFO|validate|L228] 2026-03-03T15:29:20+0000: Intersection/Union: 8945581/8945581 (100.000%)
Traceback (most recent call last):
  File "/opt/conda/bin/disp-nisar", line 8, in <module>
    sys.exit(cli_app())
             ^^^^^^^^^
  File "/opt/conda/lib/python3.12/site-packages/click/core.py", line 1157, in __call__
    return self.main(*args, **kwargs)
           ^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/opt/conda/lib/python3.12/site-packages/click/core.py", line 1078, in main
    rv = self.invoke(ctx)
         ^^^^^^^^^^^^^^^^
  File "/opt/conda/lib/python3.12/site-packages/click/core.py", line 1688, in invoke
    return _process_result(sub_ctx.command.invoke(sub_ctx))
                           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/opt/conda/lib/python3.12/site-packages/click/core.py", line 1434, in invoke
    return ctx.invoke(self.callback, **ctx.params)
           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/opt/conda/lib/python3.12/site-packages/click/core.py", line 783, in invoke
    return __callback(*args, **kwargs)
           ^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/opt/conda/lib/python3.12/site-packages/disp_nisar/cli/validate.py", line 15, in validate
    compare(golden, test, data_dset)
  File "/opt/conda/lib/python3.12/site-packages/disp_nisar/validate.py", line 504, in compare
    compare_groups(hf_g, hf_t)
  File "/opt/conda/lib/python3.12/site-packages/disp_nisar/validate.py", line 66, in compare_groups
    compare_groups(
  File "/opt/conda/lib/python3.12/site-packages/disp_nisar/validate.py", line 75, in compare_groups
    _compare_datasets_attr(golden_dataset, test_dataset)
  File "/opt/conda/lib/python3.12/site-packages/disp_nisar/validate.py", line 121, in _compare_datasets_attr
    raise ComparisonError(
disp_nisar.validate.ComparisonError: /corrections/y attribute keys do not match: <KeysViewHDF5 ['_Netcdf4Dimid', 'CLASS', 'NAME', '_Netcdf4Coordinates', 'standard_name', 'long_name', 'units', 'REFERENCE_LIST']> vs <KeysViewHDF5 ['_Netcdf4Dimid', 'CLASS', 'NAME', 'standard_name', 'long_name', 'units', 'REFERENCE_LIST']>
```

</details>


For the current delivery, all checks are failing on metadata attributes.