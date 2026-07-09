This page contains instructions for performing Acceptance Testing for the DISP-S1 Final delivery from the OPERA-ADT team. These instructions pertain to the latest version of the Final release, currently delivery **v6.13**. These instructions assume the user has access to the JPL Artifactory-FN, and has Docker installed on their local machine.

**NOTE: For the current delivery, all checks are expected pass when the AT has been run on an AMD-family instance type.**

# Acquiring the DISP-S1 Final Docker Image

The image is currently hosted on JPL Artifactory-FN, which requires JPL VPN access and JPL credentials. You may also need to be added to the gov.nasa.jpl.opera.adt organization.

Once you have access, the container tarball delivery is available under `general/gov/nasa/jpl/opera/adt/disp_s1/r6.13/final/dockerimg_disp_s1_patch_3.tar`. Sample inputs and outputs are also available under `<TBD>` **TODO: A NEW SAMPLE INPUT IS NEEDED FOR r6.13**

Documentation for the current delivery is at `general/gov/nasa/jpl/opera/adt/disp_s1/r6.6/final/documents/`.

Download both images to a location on your local machine. This location will be referred to throughout this instructions as `<DISP_S1_DIR>`

# Loading the image into Docker

The first step in running the DISP-S1 image is to load it into Docker via the following command:

    docker load -i <DISP_S1_DIR>/dockerimg_disp_s1_patch_3.tar

This should add the Docker image to your local repository with the name `opera/disp-s1` and the tag `v0.5.14`. 

# Preparing the test data

Once the `delivery_data_small.tar` file is downloaded to your local machine, unpack it to `<DISP_S1_DIR>`:

    tar -xvf delivery_data_small.tar
    mv delivery_data_small/* .
    rmdir delivery_data_small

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
       opera/disp-s1:v0.5.14 disp-s1 run runconfig/runconfig_forward.yaml

The docker container will output progress messages as it runs, e.g.:

```
mkdir -p failed for path /home/mamba/.cache/matplotlib: [Errno 13] Permission denied: '/home/mamba/.cache/matplotlib'
Matplotlib created a temporary cache directory at /tmp/matplotlib-szxd6y6o because there was an issue with the default path (/home/mamba/.cache/matplotlib); it is highly recommended to set the MPLCONFIGDIR environment variable to a writable directory, in particular to speed up the import of Matplotlib and to better support multiprocessing.
Traceback (most recent call last):
  File "/opt/conda/bin/disp-s1", line 8, in <module>
    sys.exit(cli_app())
             ~~~~~~~^^
  File "/opt/conda/lib/python3.13/site-packages/click/core.py", line 1442, in __call__
    return self.main(*args, **kwargs)
           ~~~~~~~~~^^^^^^^^^^^^^^^^^
  File "/opt/conda/lib/python3.13/site-packages/click/core.py", line 1363, in main
    rv = self.invoke(ctx)
  File "/opt/conda/lib/python3.13/site-packages/click/core.py", line 1830, in invoke
    return _process_result(sub_ctx.command.invoke(sub_ctx))
                           ~~~~~~~~~~~~~~~~~~~~~~^^^^^^^^^
  File "/opt/conda/lib/python3.13/site-packages/click/core.py", line 1226, in invoke
    return ctx.invoke(self.callback, **ctx.params)
           ~~~~~~~~~~^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/opt/conda/lib/python3.13/site-packages/click/core.py", line 794, in invoke
    return callback(*args, **kwargs)
  File "/opt/conda/lib/python3.13/site-packages/click/decorators.py", line 34, in new_func
    return f(get_current_context(), *args, **kwargs)
  File "/opt/conda/lib/python3.13/site-packages/disp_s1/cli/run.py", line 45, in run_cli
    run_main(config_file=config_file, debug=ctx.obj["debug"])
    ~~~~~~~~^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/opt/conda/lib/python3.13/site-packages/disp_s1/cli/run.py", line 24, in run_main
    run(cfg, pge_runconfig=pge_runconfig, debug=debug)
    ~~~^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/opt/conda/lib/python3.13/site-packages/dolphin/_log.py", line 92, in wrapper
    result = f(*args, **kwargs)
  File "/opt/conda/lib/python3.13/site-packages/disp_s1/main.py", line 83, in run
    _assert_forward_mode_compressed(cfg.cslc_file_list)
    ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~^^^^^^^^^^^^^^^^^^^^
  File "/opt/conda/lib/python3.13/site-packages/disp_s1/main.py", line 507, in _assert_forward_mode_compressed
    raise InputValidationError(
    ...<3 lines>...
    )
disp_s1._log.InputValidationError: [error 2000] Forward mode requires at least one compressed SLC (CCSLC) in the input CSLC list, but none was found.
```

**CURRENTLY IMMEDIATELY FAILING VALIDATIONS WITH THE OLD DATASET, WILL FOLLOW UP W/ ADT**

(do not worry about the errors in the first lines)

Execution time for the small test case on opera-dev-pge (**r6a.4xlarge** at time of writing) was about xx minutes.

When the docker run is finished, `scratch/forward/` and `output/forward/` directories will be created.

The output/forward directory will contain the following product files:

```
<no output>
```

### Running the Historical case

Change directory into the `DISP_S1_DIR` directory.  

    cd <DISP_S1_DIR>/

We're now ready to execute the 'historical' DISP-S1 Interface. 

Note: the relative path to the runconfig file must be specified in the docker run command 

    docker run --rm --user $(id -u):$(id -g) \
       --volume $(pwd):/work \
       opera/disp-s1:v0.5.14 disp-s1 run runconfig/runconfig_historical.yaml

The docker container will output progress messages as it runs, e.g.:

```
mkdir -p failed for path /home/mamba/.cache/matplotlib: [Errno 13] Permission denied: '/home/mamba/.cache/matplotlib'
Matplotlib created a temporary cache directory at /tmp/matplotlib-hwtlyv7t because there was an issue with the default path (/home/mamba/.cache/matplotlib); it is highly recommended to set the MPLCONFIGDIR environment variable to a writable directory, in particular to speed up the import of Matplotlib and to better support multiprocessing.
[INFO|_masking|L157] 2026-07-09T22:18:08+0000: Extracting layover shadow mask from dynamic_ancillary_files/static_layers/OPERA_L2_CSLC-S1-STATIC_T027-056725-IW1_20140403_S1A_v1.0.h5 to /work/scratch/historical/layover_shadow_masks/layover_shadow_t027_056725_iw1.tif
[INFO|_masking|L157] 2026-07-09T22:18:09+0000: Extracting layover shadow mask from dynamic_ancillary_files/static_layers/OPERA_L2_CSLC-S1-STATIC_T027-056726-IW1_20140403_S1A_v1.0.h5 to /work/scratch/historical/layover_shadow_masks/layover_shadow_t027_056726_iw1.tif
[INFO|displacement|L117] 2026-07-09T22:18:10+0000: Found SLC files from 2 bursts
```
(do not worry about the errors in the first lines)

Execution time for the small test case on opera-dev-pge (**r6a.4xlarge** at time of writing) was about 60 minutes.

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
        opera/disp-s1:v0.5.14 \
        disp-s1 validate <path to golden dataset> <path to output dataset>

For example, if the SAS was run using the example command above and the result is in the output/ directory, the validation program can be run as as follows:

    docker run --rm --user $(id -u):$(id -g) --volume $(pwd):/work \
        opera/disp-s1:v0.5.14 \
        disp-s1 validate golden_output/forward/20170418_20170430.nc output/forward/20170418_20170430.nc

    for f in `find golden_output/historical/ -type f -iname '*.nc' | sed 's|^.*/||'`; do docker run --rm --user $(id -u):$(id -g) --volume $(pwd):/work opera/disp-s1:v0.5.14 disp-s1 validate golden_output/historical/$f output/historical/$f; done

<details>

<summary>Sample output from comparison of Forward mode product</summary>

```
$ docker run --rm --user $(id -u):$(id -g) --volume $(pwd):/work \
>         opera/disp-s1:v0.5.14 \
>         disp-s1 validate golden_output/forward/20170418_20170430.nc output/forward/20170418_20170430.nc
mkdir -p failed for path /home/mamba/.cache/matplotlib: [Errno 13] Permission denied: '/home/mamba/.cache/matplotlib'
Matplotlib created a temporary cache directory at /tmp/matplotlib-g6yg13q_ because there was an issue with the default path (/home/mamba/.cache/matplotlib); it is highly recommended to set the MPLCONFIGDIR environment variable to a writable directory, in 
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
+ docker run --rm --user 77744:1000 --volume /data/tmp/tmp.fXkBkdcH89:/work opera/disp-s1:v0.5.14 disp-s1 validate golden_output/historical/20170217_20170301.nc output/historical/20170217_20170301.nc
mkdir -p failed for path /home/mamba/.cache/matplotlib: [Errno 13] Permission denied: '/home/mamba/.cache/matplotlib'
Matplotlib created a temporary cache directory at /tmp/matplotlib-zfthdefy because there was an issue with the default path (/home/mamba/.cache/matplotlib); it is highly recommended to set the MPLCONFIGDIR environment variable to a writable directory, in particular to speed up the import of Matplotlib and to better support multiprocessing.
[INFO|validate|L503] 2026-07-09T23:21:58+0000: Comparing HDF5 contents...
[INFO|validate|L286] 2026-07-09T23:21:58+0000: Checking displacement...
[INFO|validate|L337] 2026-07-09T23:22:02+0000: Test nan count: 0/3623539 (0.000%)
[INFO|validate|L338] 2026-07-09T23:22:02+0000: Reference nan count: 0/3623539 (0.000%)
[INFO|validate|L366] 2026-07-09T23:22:06+0000: Mean absolute re-wrapped phase error: 0.00000 rad
[INFO|validate|L367] 2026-07-09T23:22:06+0000: Max absolute re-wrapped phase error: 0.00000 rad
[INFO|validate|L371] 2026-07-09T23:22:06+0000: Non-congruent pixel count: 0/3623539 (0.000%)
[INFO|validate|L195] 2026-07-09T23:22:09+0000: Checking connected component labels...
[INFO|validate|L226] 2026-07-09T23:22:10+0000: Test unwrapped area: 3623539/69037976 (5.249%)
[INFO|validate|L227] 2026-07-09T23:22:10+0000: Reference unwrapped area: 3623539/69037976 (5.249%)
[INFO|validate|L228] 2026-07-09T23:22:10+0000: Intersection/Reference: 3623539/3623539 (100.000%)
[INFO|validate|L229] 2026-07-09T23:22:10+0000: Intersection/Union: 3623539/3623539 (100.000%)
[INFO|validate|L415] 2026-07-09T23:22:27+0000: /identification/product_version: b'1.1' vs. b'1.1'
[INFO|validate|L415] 2026-07-09T23:22:27+0000: /identification/processing_start_datetime: b'2026-02-05 15:21:31' vs. b'2026-07-09 22:18:07'
Traceback (most recent call last):
  File "/opt/conda/bin/disp-s1", line 8, in <module>
    sys.exit(cli_app())
             ~~~~~~~^^
  File "/opt/conda/lib/python3.13/site-packages/click/core.py", line 1442, in __call__
    return self.main(*args, **kwargs)
           ~~~~~~~~~^^^^^^^^^^^^^^^^^
  File "/opt/conda/lib/python3.13/site-packages/click/core.py", line 1363, in main
    rv = self.invoke(ctx)
  File "/opt/conda/lib/python3.13/site-packages/click/core.py", line 1830, in invoke
    return _process_result(sub_ctx.command.invoke(sub_ctx))
                           ~~~~~~~~~~~~~~~~~~~~~~^^^^^^^^^
  File "/opt/conda/lib/python3.13/site-packages/click/core.py", line 1226, in invoke
    return ctx.invoke(self.callback, **ctx.params)
           ~~~~~~~~~~^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/opt/conda/lib/python3.13/site-packages/click/core.py", line 794, in invoke
    return callback(*args, **kwargs)
  File "/opt/conda/lib/python3.13/site-packages/disp_s1/cli/validate.py", line 18, in validate
    compare(golden, test, data_dset)
    ~~~~~~~^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/opt/conda/lib/python3.13/site-packages/disp_s1/validate.py", line 505, in compare
    compare_groups(hf_g, hf_t)
    ~~~~~~~~~~~~~~^^^^^^^^^^^^
  File "/opt/conda/lib/python3.13/site-packages/disp_s1/validate.py", line 67, in compare_groups
    compare_groups(
    ~~~~~~~~~~~~~~^
        golden_group[key],
        ^^^^^^^^^^^^^^^^^^
    ...<2 lines>...
        diff_threshold,
        ^^^^^^^^^^^^^^^
    )
    ^
  File "/opt/conda/lib/python3.13/site-packages/disp_s1/validate.py", line 76, in compare_groups
    _compare_datasets_attr(golden_dataset, test_dataset)
    ~~~~~~~~~~~~~~~~~~~~~~^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/opt/conda/lib/python3.13/site-packages/disp_s1/validate.py", line 116, in _compare_datasets_attr
    raise ComparisonError(
    ...<2 lines>...
    )
disp_s1.validate.ComparisonError: /identification/bounding_polygon dtypes do not match: |S197 vs |S209
+ for f in `find golden_output/historical/ -type f -iname '*.nc' | sed 's|^.*/||'`
++ id -u
++ id -g
++ pwd
+ docker run --rm --user 77744:1000 --volume /data/tmp/tmp.fXkBkdcH89:/work opera/disp-s1:v0.5.14 disp-s1 validate golden_output/historical/20170217_20170430.nc output/historical/20170217_20170430.nc
mkdir -p failed for path /home/mamba/.cache/matplotlib: [Errno 13] Permission denied: '/home/mamba/.cache/matplotlib'
Matplotlib created a temporary cache directory at /tmp/matplotlib-p0czsy0l because there was an issue with the default path (/home/mamba/.cache/matplotlib); it is highly recommended to set the MPLCONFIGDIR environment variable to a writable directory, in particular to speed up the import of Matplotlib and to better support multiprocessing.
[INFO|validate|L503] 2026-07-09T23:22:30+0000: Comparing HDF5 contents...
[INFO|validate|L286] 2026-07-09T23:22:30+0000: Checking displacement...
[INFO|validate|L337] 2026-07-09T23:22:35+0000: Test nan count: 0/3616628 (0.000%)
[INFO|validate|L338] 2026-07-09T23:22:35+0000: Reference nan count: 0/3616628 (0.000%)
[INFO|validate|L366] 2026-07-09T23:22:38+0000: Mean absolute re-wrapped phase error: 0.00000 rad
[INFO|validate|L367] 2026-07-09T23:22:38+0000: Max absolute re-wrapped phase error: 0.00000 rad
[INFO|validate|L371] 2026-07-09T23:22:38+0000: Non-congruent pixel count: 0/3616628 (0.000%)
[INFO|validate|L195] 2026-07-09T23:22:41+0000: Checking connected component labels...
[INFO|validate|L226] 2026-07-09T23:22:42+0000: Test unwrapped area: 3616628/69037976 (5.239%)
[INFO|validate|L227] 2026-07-09T23:22:42+0000: Reference unwrapped area: 3616628/69037976 (5.239%)
[INFO|validate|L228] 2026-07-09T23:22:42+0000: Intersection/Reference: 3616628/3616628 (100.000%)
[INFO|validate|L229] 2026-07-09T23:22:42+0000: Intersection/Union: 3616628/3616628 (100.000%)
[INFO|validate|L415] 2026-07-09T23:22:59+0000: /identification/product_version: b'1.1' vs. b'1.1'
[INFO|validate|L415] 2026-07-09T23:22:59+0000: /identification/processing_start_datetime: b'2026-02-05 15:21:31' vs. b'2026-07-09 22:18:07'
Traceback (most recent call last):
  File "/opt/conda/bin/disp-s1", line 8, in <module>
    sys.exit(cli_app())
             ~~~~~~~^^
  File "/opt/conda/lib/python3.13/site-packages/click/core.py", line 1442, in __call__
    return self.main(*args, **kwargs)
           ~~~~~~~~~^^^^^^^^^^^^^^^^^
  File "/opt/conda/lib/python3.13/site-packages/click/core.py", line 1363, in main
    rv = self.invoke(ctx)
  File "/opt/conda/lib/python3.13/site-packages/click/core.py", line 1830, in invoke
    return _process_result(sub_ctx.command.invoke(sub_ctx))
                           ~~~~~~~~~~~~~~~~~~~~~~^^^^^^^^^
  File "/opt/conda/lib/python3.13/site-packages/click/core.py", line 1226, in invoke
    return ctx.invoke(self.callback, **ctx.params)
           ~~~~~~~~~~^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/opt/conda/lib/python3.13/site-packages/click/core.py", line 794, in invoke
    return callback(*args, **kwargs)
  File "/opt/conda/lib/python3.13/site-packages/disp_s1/cli/validate.py", line 18, in validate
    compare(golden, test, data_dset)
    ~~~~~~~^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/opt/conda/lib/python3.13/site-packages/disp_s1/validate.py", line 505, in compare
    compare_groups(hf_g, hf_t)
    ~~~~~~~~~~~~~~^^^^^^^^^^^^
  File "/opt/conda/lib/python3.13/site-packages/disp_s1/validate.py", line 67, in compare_groups
    compare_groups(
    ~~~~~~~~~~~~~~^
        golden_group[key],
        ^^^^^^^^^^^^^^^^^^
    ...<2 lines>...
        diff_threshold,
        ^^^^^^^^^^^^^^^
    )
    ^
  File "/opt/conda/lib/python3.13/site-packages/disp_s1/validate.py", line 76, in compare_groups
    _compare_datasets_attr(golden_dataset, test_dataset)
    ~~~~~~~~~~~~~~~~~~~~~~^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/opt/conda/lib/python3.13/site-packages/disp_s1/validate.py", line 116, in _compare_datasets_attr
    raise ComparisonError(
    ...<2 lines>...
    )
disp_s1.validate.ComparisonError: /identification/bounding_polygon dtypes do not match: |S197 vs |S209
+ for f in `find golden_output/historical/ -type f -iname '*.nc' | sed 's|^.*/||'`
++ id -u
++ id -g
++ pwd
+ docker run --rm --user 77744:1000 --volume /data/tmp/tmp.fXkBkdcH89:/work opera/disp-s1:v0.5.14 disp-s1 validate golden_output/historical/20170217_20170325.nc output/historical/20170217_20170325.nc
mkdir -p failed for path /home/mamba/.cache/matplotlib: [Errno 13] Permission denied: '/home/mamba/.cache/matplotlib'
Matplotlib created a temporary cache directory at /tmp/matplotlib-iyz65jkk because there was an issue with the default path (/home/mamba/.cache/matplotlib); it is highly recommended to set the MPLCONFIGDIR environment variable to a writable directory, in particular to speed up the import of Matplotlib and to better support multiprocessing.
[INFO|validate|L503] 2026-07-09T23:23:02+0000: Comparing HDF5 contents...
[INFO|validate|L286] 2026-07-09T23:23:02+0000: Checking displacement...
[INFO|validate|L337] 2026-07-09T23:23:07+0000: Test nan count: 0/3624912 (0.000%)
[INFO|validate|L338] 2026-07-09T23:23:07+0000: Reference nan count: 0/3624912 (0.000%)
[INFO|validate|L366] 2026-07-09T23:23:10+0000: Mean absolute re-wrapped phase error: 0.00000 rad
[INFO|validate|L367] 2026-07-09T23:23:10+0000: Max absolute re-wrapped phase error: 0.00000 rad
[INFO|validate|L371] 2026-07-09T23:23:10+0000: Non-congruent pixel count: 0/3624912 (0.000%)
[INFO|validate|L195] 2026-07-09T23:23:13+0000: Checking connected component labels...
[INFO|validate|L226] 2026-07-09T23:23:14+0000: Test unwrapped area: 3624912/69037976 (5.251%)
[INFO|validate|L227] 2026-07-09T23:23:14+0000: Reference unwrapped area: 3624912/69037976 (5.251%)
[INFO|validate|L228] 2026-07-09T23:23:14+0000: Intersection/Reference: 3624912/3624912 (100.000%)
[INFO|validate|L229] 2026-07-09T23:23:14+0000: Intersection/Union: 3624912/3624912 (100.000%)
[INFO|validate|L415] 2026-07-09T23:23:31+0000: /identification/product_version: b'1.1' vs. b'1.1'
[INFO|validate|L415] 2026-07-09T23:23:31+0000: /identification/processing_start_datetime: b'2026-02-05 15:21:31' vs. b'2026-07-09 22:18:07'
Traceback (most recent call last):
  File "/opt/conda/bin/disp-s1", line 8, in <module>
    sys.exit(cli_app())
             ~~~~~~~^^
  File "/opt/conda/lib/python3.13/site-packages/click/core.py", line 1442, in __call__
    return self.main(*args, **kwargs)
           ~~~~~~~~~^^^^^^^^^^^^^^^^^
  File "/opt/conda/lib/python3.13/site-packages/click/core.py", line 1363, in main
    rv = self.invoke(ctx)
  File "/opt/conda/lib/python3.13/site-packages/click/core.py", line 1830, in invoke
    return _process_result(sub_ctx.command.invoke(sub_ctx))
                           ~~~~~~~~~~~~~~~~~~~~~~^^^^^^^^^
  File "/opt/conda/lib/python3.13/site-packages/click/core.py", line 1226, in invoke
    return ctx.invoke(self.callback, **ctx.params)
           ~~~~~~~~~~^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/opt/conda/lib/python3.13/site-packages/click/core.py", line 794, in invoke
    return callback(*args, **kwargs)
  File "/opt/conda/lib/python3.13/site-packages/disp_s1/cli/validate.py", line 18, in validate
    compare(golden, test, data_dset)
    ~~~~~~~^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/opt/conda/lib/python3.13/site-packages/disp_s1/validate.py", line 505, in compare
    compare_groups(hf_g, hf_t)
    ~~~~~~~~~~~~~~^^^^^^^^^^^^
  File "/opt/conda/lib/python3.13/site-packages/disp_s1/validate.py", line 67, in compare_groups
    compare_groups(
    ~~~~~~~~~~~~~~^
        golden_group[key],
        ^^^^^^^^^^^^^^^^^^
    ...<2 lines>...
        diff_threshold,
        ^^^^^^^^^^^^^^^
    )
    ^
  File "/opt/conda/lib/python3.13/site-packages/disp_s1/validate.py", line 76, in compare_groups
    _compare_datasets_attr(golden_dataset, test_dataset)
    ~~~~~~~~~~~~~~~~~~~~~~^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/opt/conda/lib/python3.13/site-packages/disp_s1/validate.py", line 116, in _compare_datasets_attr
    raise ComparisonError(
    ...<2 lines>...
    )
disp_s1.validate.ComparisonError: /identification/bounding_polygon dtypes do not match: |S197 vs |S209
+ for f in `find golden_output/historical/ -type f -iname '*.nc' | sed 's|^.*/||'`
++ id -u
++ id -g
++ pwd
+ docker run --rm --user 77744:1000 --volume /data/tmp/tmp.fXkBkdcH89:/work opera/disp-s1:v0.5.14 disp-s1 validate golden_output/historical/20170217_20170406.nc output/historical/20170217_20170406.nc
mkdir -p failed for path /home/mamba/.cache/matplotlib: [Errno 13] Permission denied: '/home/mamba/.cache/matplotlib'
Matplotlib created a temporary cache directory at /tmp/matplotlib-2nwmsgvo because there was an issue with the default path (/home/mamba/.cache/matplotlib); it is highly recommended to set the MPLCONFIGDIR environment variable to a writable directory, in particular to speed up the import of Matplotlib and to better support multiprocessing.
[INFO|validate|L503] 2026-07-09T23:23:34+0000: Comparing HDF5 contents...
[INFO|validate|L286] 2026-07-09T23:23:34+0000: Checking displacement...
[INFO|validate|L337] 2026-07-09T23:23:39+0000: Test nan count: 2/3623900 (0.000%)
[INFO|validate|L338] 2026-07-09T23:23:39+0000: Reference nan count: 2/3623900 (0.000%)
[INFO|validate|L366] 2026-07-09T23:23:42+0000: Mean absolute re-wrapped phase error: 0.00000 rad
[INFO|validate|L367] 2026-07-09T23:23:42+0000: Max absolute re-wrapped phase error: 0.00000 rad
[INFO|validate|L371] 2026-07-09T23:23:42+0000: Non-congruent pixel count: 0/3623898 (0.000%)
[INFO|validate|L195] 2026-07-09T23:23:45+0000: Checking connected component labels...
[INFO|validate|L226] 2026-07-09T23:23:46+0000: Test unwrapped area: 3623900/69037976 (5.249%)
[INFO|validate|L227] 2026-07-09T23:23:46+0000: Reference unwrapped area: 3623900/69037976 (5.249%)
[INFO|validate|L228] 2026-07-09T23:23:46+0000: Intersection/Reference: 3623900/3623900 (100.000%)
[INFO|validate|L229] 2026-07-09T23:23:46+0000: Intersection/Union: 3623900/3623900 (100.000%)
[INFO|validate|L415] 2026-07-09T23:24:03+0000: /identification/product_version: b'1.1' vs. b'1.1'
[INFO|validate|L415] 2026-07-09T23:24:03+0000: /identification/processing_start_datetime: b'2026-02-05 15:21:31' vs. b'2026-07-09 22:18:07'
Traceback (most recent call last):
  File "/opt/conda/bin/disp-s1", line 8, in <module>
    sys.exit(cli_app())
             ~~~~~~~^^
  File "/opt/conda/lib/python3.13/site-packages/click/core.py", line 1442, in __call__
    return self.main(*args, **kwargs)
           ~~~~~~~~~^^^^^^^^^^^^^^^^^
  File "/opt/conda/lib/python3.13/site-packages/click/core.py", line 1363, in main
    rv = self.invoke(ctx)
  File "/opt/conda/lib/python3.13/site-packages/click/core.py", line 1830, in invoke
    return _process_result(sub_ctx.command.invoke(sub_ctx))
                           ~~~~~~~~~~~~~~~~~~~~~~^^^^^^^^^
  File "/opt/conda/lib/python3.13/site-packages/click/core.py", line 1226, in invoke
    return ctx.invoke(self.callback, **ctx.params)
           ~~~~~~~~~~^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/opt/conda/lib/python3.13/site-packages/click/core.py", line 794, in invoke
    return callback(*args, **kwargs)
  File "/opt/conda/lib/python3.13/site-packages/disp_s1/cli/validate.py", line 18, in validate
    compare(golden, test, data_dset)
    ~~~~~~~^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/opt/conda/lib/python3.13/site-packages/disp_s1/validate.py", line 505, in compare
    compare_groups(hf_g, hf_t)
    ~~~~~~~~~~~~~~^^^^^^^^^^^^
  File "/opt/conda/lib/python3.13/site-packages/disp_s1/validate.py", line 67, in compare_groups
    compare_groups(
    ~~~~~~~~~~~~~~^
        golden_group[key],
        ^^^^^^^^^^^^^^^^^^
    ...<2 lines>...
        diff_threshold,
        ^^^^^^^^^^^^^^^
    )
    ^
  File "/opt/conda/lib/python3.13/site-packages/disp_s1/validate.py", line 76, in compare_groups
    _compare_datasets_attr(golden_dataset, test_dataset)
    ~~~~~~~~~~~~~~~~~~~~~~^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/opt/conda/lib/python3.13/site-packages/disp_s1/validate.py", line 116, in _compare_datasets_attr
    raise ComparisonError(
    ...<2 lines>...
    )
disp_s1.validate.ComparisonError: /identification/bounding_polygon dtypes do not match: |S197 vs |S209
+ for f in `find golden_output/historical/ -type f -iname '*.nc' | sed 's|^.*/||'`
++ id -u
++ id -g
++ pwd
+ docker run --rm --user 77744:1000 --volume /data/tmp/tmp.fXkBkdcH89:/work opera/disp-s1:v0.5.14 disp-s1 validate golden_output/historical/20170217_20170313.nc output/historical/20170217_20170313.nc
mkdir -p failed for path /home/mamba/.cache/matplotlib: [Errno 13] Permission denied: '/home/mamba/.cache/matplotlib'
Matplotlib created a temporary cache directory at /tmp/matplotlib-14rrzumx because there was an issue with the default path (/home/mamba/.cache/matplotlib); it is highly recommended to set the MPLCONFIGDIR environment variable to a writable directory, in particular to speed up the import of Matplotlib and to better support multiprocessing.
[INFO|validate|L503] 2026-07-09T23:24:07+0000: Comparing HDF5 contents...
[INFO|validate|L286] 2026-07-09T23:24:07+0000: Checking displacement...
[INFO|validate|L337] 2026-07-09T23:24:11+0000: Test nan count: 0/3625785 (0.000%)
[INFO|validate|L338] 2026-07-09T23:24:11+0000: Reference nan count: 0/3625785 (0.000%)
[INFO|validate|L366] 2026-07-09T23:24:15+0000: Mean absolute re-wrapped phase error: 0.00000 rad
[INFO|validate|L367] 2026-07-09T23:24:15+0000: Max absolute re-wrapped phase error: 0.00000 rad
[INFO|validate|L371] 2026-07-09T23:24:15+0000: Non-congruent pixel count: 0/3625785 (0.000%)
[INFO|validate|L195] 2026-07-09T23:24:17+0000: Checking connected component labels...
[INFO|validate|L226] 2026-07-09T23:24:18+0000: Test unwrapped area: 3625785/69037976 (5.252%)
[INFO|validate|L227] 2026-07-09T23:24:18+0000: Reference unwrapped area: 3625785/69037976 (5.252%)
[INFO|validate|L228] 2026-07-09T23:24:18+0000: Intersection/Reference: 3625785/3625785 (100.000%)
[INFO|validate|L229] 2026-07-09T23:24:18+0000: Intersection/Union: 3625785/3625785 (100.000%)
[INFO|validate|L415] 2026-07-09T23:24:36+0000: /identification/product_version: b'1.1' vs. b'1.1'
[INFO|validate|L415] 2026-07-09T23:24:36+0000: /identification/processing_start_datetime: b'2026-02-05 15:21:31' vs. b'2026-07-09 22:18:07'
Traceback (most recent call last):
  File "/opt/conda/bin/disp-s1", line 8, in <module>
    sys.exit(cli_app())
             ~~~~~~~^^
  File "/opt/conda/lib/python3.13/site-packages/click/core.py", line 1442, in __call__
    return self.main(*args, **kwargs)
           ~~~~~~~~~^^^^^^^^^^^^^^^^^
  File "/opt/conda/lib/python3.13/site-packages/click/core.py", line 1363, in main
    rv = self.invoke(ctx)
  File "/opt/conda/lib/python3.13/site-packages/click/core.py", line 1830, in invoke
    return _process_result(sub_ctx.command.invoke(sub_ctx))
                           ~~~~~~~~~~~~~~~~~~~~~~^^^^^^^^^
  File "/opt/conda/lib/python3.13/site-packages/click/core.py", line 1226, in invoke
    return ctx.invoke(self.callback, **ctx.params)
           ~~~~~~~~~~^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/opt/conda/lib/python3.13/site-packages/click/core.py", line 794, in invoke
    return callback(*args, **kwargs)
  File "/opt/conda/lib/python3.13/site-packages/disp_s1/cli/validate.py", line 18, in validate
    compare(golden, test, data_dset)
    ~~~~~~~^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/opt/conda/lib/python3.13/site-packages/disp_s1/validate.py", line 505, in compare
    compare_groups(hf_g, hf_t)
    ~~~~~~~~~~~~~~^^^^^^^^^^^^
  File "/opt/conda/lib/python3.13/site-packages/disp_s1/validate.py", line 67, in compare_groups
    compare_groups(
    ~~~~~~~~~~~~~~^
        golden_group[key],
        ^^^^^^^^^^^^^^^^^^
    ...<2 lines>...
        diff_threshold,
        ^^^^^^^^^^^^^^^
    )
    ^
  File "/opt/conda/lib/python3.13/site-packages/disp_s1/validate.py", line 76, in compare_groups
    _compare_datasets_attr(golden_dataset, test_dataset)
    ~~~~~~~~~~~~~~~~~~~~~~^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/opt/conda/lib/python3.13/site-packages/disp_s1/validate.py", line 116, in _compare_datasets_attr
    raise ComparisonError(
    ...<2 lines>...
    )
disp_s1.validate.ComparisonError: /identification/bounding_polygon dtypes do not match: |S197 vs |S209
+ for f in `find golden_output/historical/ -type f -iname '*.nc' | sed 's|^.*/||'`
++ id -u
++ id -g
++ pwd
+ docker run --rm --user 77744:1000 --volume /data/tmp/tmp.fXkBkdcH89:/work opera/disp-s1:v0.5.14 disp-s1 validate golden_output/historical/20170217_20170418.nc output/historical/20170217_20170418.nc
mkdir -p failed for path /home/mamba/.cache/matplotlib: [Errno 13] Permission denied: '/home/mamba/.cache/matplotlib'
Matplotlib created a temporary cache directory at /tmp/matplotlib-rggkvei4 because there was an issue with the default path (/home/mamba/.cache/matplotlib); it is highly recommended to set the MPLCONFIGDIR environment variable to a writable directory, in particular to speed up the import of Matplotlib and to better support multiprocessing.
[INFO|validate|L503] 2026-07-09T23:24:39+0000: Comparing HDF5 contents...
[INFO|validate|L286] 2026-07-09T23:24:39+0000: Checking displacement...
[INFO|validate|L337] 2026-07-09T23:24:43+0000: Test nan count: 0/3617837 (0.000%)
[INFO|validate|L338] 2026-07-09T23:24:43+0000: Reference nan count: 0/3617837 (0.000%)
[INFO|validate|L366] 2026-07-09T23:24:47+0000: Mean absolute re-wrapped phase error: 0.00000 rad
[INFO|validate|L367] 2026-07-09T23:24:47+0000: Max absolute re-wrapped phase error: 0.00000 rad
[INFO|validate|L371] 2026-07-09T23:24:47+0000: Non-congruent pixel count: 0/3617837 (0.000%)
[INFO|validate|L195] 2026-07-09T23:24:50+0000: Checking connected component labels...
[INFO|validate|L226] 2026-07-09T23:24:50+0000: Test unwrapped area: 3617837/69037976 (5.240%)
[INFO|validate|L227] 2026-07-09T23:24:50+0000: Reference unwrapped area: 3617837/69037976 (5.240%)
[INFO|validate|L228] 2026-07-09T23:24:50+0000: Intersection/Reference: 3617837/3617837 (100.000%)
[INFO|validate|L229] 2026-07-09T23:24:50+0000: Intersection/Union: 3617837/3617837 (100.000%)
[INFO|validate|L415] 2026-07-09T23:25:08+0000: /identification/product_version: b'1.1' vs. b'1.1'
[INFO|validate|L415] 2026-07-09T23:25:08+0000: /identification/processing_start_datetime: b'2026-02-05 15:21:31' vs. b'2026-07-09 22:18:07'
Traceback (most recent call last):
  File "/opt/conda/bin/disp-s1", line 8, in <module>
    sys.exit(cli_app())
             ~~~~~~~^^
  File "/opt/conda/lib/python3.13/site-packages/click/core.py", line 1442, in __call__
    return self.main(*args, **kwargs)
           ~~~~~~~~~^^^^^^^^^^^^^^^^^
  File "/opt/conda/lib/python3.13/site-packages/click/core.py", line 1363, in main
    rv = self.invoke(ctx)
  File "/opt/conda/lib/python3.13/site-packages/click/core.py", line 1830, in invoke
    return _process_result(sub_ctx.command.invoke(sub_ctx))
                           ~~~~~~~~~~~~~~~~~~~~~~^^^^^^^^^
  File "/opt/conda/lib/python3.13/site-packages/click/core.py", line 1226, in invoke
    return ctx.invoke(self.callback, **ctx.params)
           ~~~~~~~~~~^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/opt/conda/lib/python3.13/site-packages/click/core.py", line 794, in invoke
    return callback(*args, **kwargs)
  File "/opt/conda/lib/python3.13/site-packages/disp_s1/cli/validate.py", line 18, in validate
    compare(golden, test, data_dset)
    ~~~~~~~^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/opt/conda/lib/python3.13/site-packages/disp_s1/validate.py", line 505, in compare
    compare_groups(hf_g, hf_t)
    ~~~~~~~~~~~~~~^^^^^^^^^^^^
  File "/opt/conda/lib/python3.13/site-packages/disp_s1/validate.py", line 67, in compare_groups
    compare_groups(
    ~~~~~~~~~~~~~~^
        golden_group[key],
        ^^^^^^^^^^^^^^^^^^
    ...<2 lines>...
        diff_threshold,
        ^^^^^^^^^^^^^^^
    )
    ^
  File "/opt/conda/lib/python3.13/site-packages/disp_s1/validate.py", line 76, in compare_groups
    _compare_datasets_attr(golden_dataset, test_dataset)
    ~~~~~~~~~~~~~~~~~~~~~~^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/opt/conda/lib/python3.13/site-packages/disp_s1/validate.py", line 116, in _compare_datasets_attr
    raise ComparisonError(
    ...<2 lines>...
    )
disp_s1.validate.ComparisonError: /identification/bounding_polygon dtypes do not match: |S197 vs |S209
```

</details>

For the current delivery, checks are failing in both forward & historical modes when running on an AMD-family instance type due to an outdated golden dataset.