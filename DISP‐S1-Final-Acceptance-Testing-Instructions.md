This page contains instructions for performing Acceptance Testing for the DISP-S1 Final delivery from the OPERA-ADT team. These instructions pertain to the latest version of the Final release, currently delivery **v6.7**. These instructions assume the user has access to the JPL Artifactory-FN, and has Docker installed on their local machine.

**NOTE: For the current delivery, all checks are expected pass when the AT has been run on an AMD-family instance type.**

# Acquiring the DISP-S1 CalVal Docker Image

The image is currently hosted on JPL Artifactory-FN, which requires JPL VPN access and JPL credentials. You may also need to be added to the gov.nasa.jpl.opera.adt organization.

Once you have access, the container tarball delivery is available under `general/gov/nasa/jpl/opera/adt/disp_s1/r6.7/final/dockerimg_disp_s1_final.tar`. Sample inputs and outputs are also available under `general/gov/nasa/jpl/opera/adt/disp_s1/r6.7/final/delivery_data_small.tar`. 

Documentation for the current delivery is at `general/gov/nasa/jpl/opera/adt/disp_s1/r6.4/final/documents/`.

Download both images to a location on your local machine. This location will be referred to throughout this instructions as `<DISP_S1_DIR>`

# Loading the image into Docker

The first step in running the DISP-S1 image is to load it into Docker via the following command:

    docker load -i <DISP_S1_DIR>/dockerimg_disp_s1_final.tar

This should add the Docker image to your local repository with the name `opera/disp-s1` and the tag `0.5.7`. 

# Preparing the test data

Once the `delivery_data_small.tar` file is downloaded to your local machine, unpack it to `<DISP_S1_DIR>`:

    tar -xvf delivery_data_small.tar
    mv delivery_data_small/* .
    rm -rf delivery_data_small

This will create the following directories within `<DISP_S1_DIR>`:
* config_files/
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
* input_slcs/
    * <expected input .h5 products>
* opera-disp-s1-algorithm-parameters-overrides-2025-02-21.json
* static_ancillary_files/
   * opera-disp-s1-reference-dates-2025-02-13.json
   * opera-s1-disp-0.9.0-frame-to-burst.json.zip

Note there are no runconfigs or golden outputs for the "forward" case in this delivery. There are also no troposphere files or DEM to be used with this release.

In order to execute the SAS, the input file directory, runconfig and an output location will be mounted into the container instance as Docker Volumes. To help streamline this process, we recommend making the following changes within the `<DISP_S1_DIR>` directory:

 * Create a directory named `runconfig` just under `<DISP_S1_DIR>`, and copy the existing runconfig YAML files into it:

    `mkdir -p <DISP_S1_DIR>/runconfig`

    `cp <DISP_S1_DIR>/config_files/*.yaml <DISP_S1_DIR>/runconfig/`

~NOTE:  There will be 2 sets of runconfig files one `historical` and one `forward`.  These will be used as input for separate runs of the container.~

 * Update the `algorithm_parameters_file` setting in `<DISP_S1_DIR>/runconfig/runconfig_historical.yaml` to point at the version we just copied:

```
     # REQUIRED: Path to file containing SAS algorithm parameters.
     #   Type: string.
     algorithm_parameters_file: runconfig/algorithm_parameters_historical_20250227.yaml
```

 * ~Update the `algorithm_parameters_file` setting in `runconfig_forward.yaml` to point at the version we just copied:~

```
    # REQUIRED: Path to file containing SAS algorithm parameters.
    #   Type: string.
    algorithm_parameters_file: runconfig/algorithm_parameters_forward.yaml
```

# Executing the DISP-S1 container on the sample datasets

### Running the Forward case (*SKIP FOR DELIVERY 6.4*)

Change directory into the `<DISP_S1_DIR>` directory.  

    cd <DISP_S1_DIR>/

We're now ready to execute the 'forward' configuration of the DISP-S1 Final delivery. Run the following the command to kick off execution with the test assets:

**NOTE**: the relative path to the runconfig file must be specified in the docker run command. Assuming you are running from within `<DISP_S1_DIR>`, the `$(pwd)` command can be utilized as a shortcut.

    docker run --rm --user $(id -u):$(id -g) \
       --volume $(pwd):/work \
       opera/disp-s1:0.5.0 disp-s1 run runconfig/runconfig_forward.yaml

The docker container will output progress messages as it runs, e.g.:

`[INFO|displacement|L100] 2024-10-01T16:05:32+0000: Found SLC files from 2 bursts`
...

Execution time for the small test case on opera-dev-pge (**r6i.2xlarge** at time of writing) was about 15 minutes.

When the docker run is finished, `scratch/forward/` and `output/forward/` directories will be created.

The output/forward directory will contain the product file:

`-rw-r--r-- 1 collinss cloud-user 83886080 Oct  1 16:19 20170217_20170430.nc`

There will also be a several .png files and a `compressed_slcs/` directory:

```
-rw-r--r-- 1 collinss cloud-user   252733 Oct  1 16:18 20170217_20170430.displacement.png
-rw-r--r-- 1 collinss cloud-user   247842 Oct  1 16:18 20170217_20170430.short_wavelength_displacement.png
drwxr-xr-x 2 collinss cloud-user      134 Oct  1 16:19 compressed_slcs
```

The `compressed_slcs/` directory contains compressed .h5 files:

```
-rw-r--r-- 1 collinss cloud-user 193776645 Oct  1 16:19 compressed_t027_056725_iw1_20170217_20170217_20170430.h5
-rw-r--r-- 1 collinss cloud-user 193550640 Oct  1 16:19 compressed_t027_056726_iw1_20170217_20170217_20170430.h5
```

### Running the Historical case

Change directory into the `DISP_S1_DIR` directory.  

    cd <DISP_S1_DIR>/

We're now ready to execute the 'historical' DISP-S1 Interface. 

Note: the relative path to the runconfig file must be specified in the docker run command 

    docker run --rm --user $(id -u):$(id -g) \
       --volume $(pwd):/work \
       opera/disp-s1:0.5.7 disp-s1 run runconfig/runconfig_historical.yaml

The docker container will output progress messages as it runs, e.g.:

```
[INFO|_masking|L157] 2025-03-28T22:25:50+0000: Extracting layover shadow mask from dynamic_ancillary_files/static_layers/OPERA_L2_CSLC-S1-STATIC_T027-056725-IW1_20140403_S1A_v1.0.h5 to /work/scratch/historical/layover_shadow_masks/layover_shadow_t027_056725_iw1.tif
[INFO|_masking|L157] 2025-03-28T22:25:51+0000: Extracting layover shadow mask from dynamic_ancillary_files/static_layers/OPERA_L2_CSLC-S1-STATIC_T027-056726-IW1_20140403_S1A_v1.0.h5 to /work/scratch/historical/layover_shadow_masks/layover_shadow_t027_056726_iw1.tif
[INFO|displacement|L107] 2025-03-28T22:25:52+0000: Found SLC files from 2 bursts
```
...

Execution time for the small test case on opera-dev-pge (**r6a.4xlarge** at time of writing) was about 55 minutes.

**NOTE**: Due to the increased memory consumption used by DISP-S1 when running in historical mode, R-family instances (such as r6[a|i].4xlarge) are recommended when running this portion of the Acceptance Test. If the test instance needs to be converted to an R-family instance, contact an OPERA PGE developer. **Also note that for the purpose of the Quality Assurance test, an AMD-based instance type should be utilized.**

When the docker run is finished, `scratch/historical/` and `output/historical/` directories will be created.

The output/historical directory will contain the following product files:

```
output/historical/
├── 20170217_20170301.nc
├── 20170217_20170301.short_wavelength_displacement.png
├── 20170217_20170313.nc
├── 20170217_20170313.short_wavelength_displacement.png
├── 20170217_20170325.nc
├── 20170217_20170325.short_wavelength_displacement.png
├── 20170217_20170406.nc
├── 20170217_20170406.short_wavelength_displacement.png
├── 20170217_20170418.nc
├── 20170217_20170418.short_wavelength_displacement.png
├── 20170217_20170430.nc
├── 20170217_20170430.short_wavelength_displacement.png
└── compressed_slcs
    ├── compressed_t027_056725_iw1_20170430_20170217_20170430.h5
    └── compressed_t027_056726_iw1_20170430_20170217_20170430.h5
```

# Running the Quality Assurance test
Now that we've successfully executed the SAS container and generated outputs, the last step is to perform a QA check against the expected outputs.

A Python program to compare DISP-S1 products generated by DISP-S1-SAS with expected outputs “golden datasets” is included in the Docker image. The disp-s1 application can run a "validate" workflow that accepts two input files: the golden dataset and the test dataset.

The docker command to run this is:

    docker run --rm --volume $(pwd):/work \
        opera/disp-s1:0.5.7 \
        disp-s1 validate <path to golden dataset> <path to output dataset>

For example, if the SAS was run using the example command above and the result is in the output/ directory, the validation program can be run as as follows:

    docker run --rm --volume $(pwd):/work \
        opera/disp-s1:0.5.7 \
        disp-s1 validate golden_output/forward/20170217_20170430.nc output/forward/20170217_20170430.nc

    for f in `find golden_output/historical/ -type f -iname '*.nc' | sed 's|^.*/||'`; do docker run --rm --volume $(pwd):/work opera/disp-s1:0.5.7 disp-s1 validate golden_output/historical/$f output/historical/$f; done

Sample output from comparison of Historical mode products: 

```
$ for f in `find golden_output/historical/ -type f -iname '*.nc' | sed 's|^.*/||'`; do docker run --rm --volume $(pwd):/work opera/disp-s1:0.5.7 disp-s1 validate golden_output/historical/$f output/historical/$f; done
[INFO|validate|L503] 2025-03-28T23:21:47+0000: Comparing HDF5 contents...
[INFO|validate|L286] 2025-03-28T23:21:47+0000: Checking displacement...
[INFO|validate|L337] 2025-03-28T23:21:50+0000: Test nan count: 0/3625636 (0.000%)
[INFO|validate|L338] 2025-03-28T23:21:51+0000: Reference nan count: 0/3625636 (0.000%)
[INFO|validate|L366] 2025-03-28T23:21:52+0000: Mean absolute re-wrapped phase error: 0.00000 rad
[INFO|validate|L367] 2025-03-28T23:21:52+0000: Max absolute re-wrapped phase error: 0.00000 rad
[INFO|validate|L371] 2025-03-28T23:21:52+0000: Non-congruent pixel count: 0/3625636 (0.000%)
Traceback (most recent call last):
  File "/opt/conda/bin/disp-s1", line 8, in <module>
    sys.exit(cli_app())
             ^^^^^^^^^
  File "/opt/conda/lib/python3.12/site-packages/click/core.py", line 1161, in __call__
    return self.main(*args, **kwargs)
           ^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/opt/conda/lib/python3.12/site-packages/click/core.py", line 1082, in main
    rv = self.invoke(ctx)
         ^^^^^^^^^^^^^^^^
  File "/opt/conda/lib/python3.12/site-packages/click/core.py", line 1697, in invoke
    return _process_result(sub_ctx.command.invoke(sub_ctx))
                           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/opt/conda/lib/python3.12/site-packages/click/core.py", line 1443, in invoke
    return ctx.invoke(self.callback, **ctx.params)
           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/opt/conda/lib/python3.12/site-packages/click/core.py", line 788, in invoke
    return __callback(*args, **kwargs)
           ^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/opt/conda/lib/python3.12/site-packages/disp_s1/cli/validate.py", line 18, in validate
    compare(golden, test, data_dset)
  File "/opt/conda/lib/python3.12/site-packages/disp_s1/validate.py", line 505, in compare
    compare_groups(hf_g, hf_t)
  File "/opt/conda/lib/python3.12/site-packages/disp_s1/validate.py", line 90, in compare_groups
    _validate_dataset(
  File "/opt/conda/lib/python3.12/site-packages/disp_s1/validate.py", line 430, in _validate_dataset
    raise ComparisonError(
disp_s1.validate.ComparisonError: Dataset /short_wavelength_displacement values do not match: Number of pixels failed: 3583817 / 69037976 = 5.19%
[INFO|validate|L503] 2025-03-28T23:21:57+0000: Comparing HDF5 contents...
[INFO|validate|L286] 2025-03-28T23:21:57+0000: Checking displacement...
[INFO|validate|L337] 2025-03-28T23:22:00+0000: Test nan count: 0/3623364 (0.000%)
[INFO|validate|L338] 2025-03-28T23:22:00+0000: Reference nan count: 0/3623364 (0.000%)
[INFO|validate|L366] 2025-03-28T23:22:02+0000: Mean absolute re-wrapped phase error: 0.00000 rad
[INFO|validate|L367] 2025-03-28T23:22:02+0000: Max absolute re-wrapped phase error: 0.00000 rad
[INFO|validate|L371] 2025-03-28T23:22:02+0000: Non-congruent pixel count: 0/3623364 (0.000%)
Traceback (most recent call last):
  File "/opt/conda/bin/disp-s1", line 8, in <module>
    sys.exit(cli_app())
             ^^^^^^^^^
  File "/opt/conda/lib/python3.12/site-packages/click/core.py", line 1161, in __call__
    return self.main(*args, **kwargs)
           ^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/opt/conda/lib/python3.12/site-packages/click/core.py", line 1082, in main
    rv = self.invoke(ctx)
         ^^^^^^^^^^^^^^^^
  File "/opt/conda/lib/python3.12/site-packages/click/core.py", line 1697, in invoke
    return _process_result(sub_ctx.command.invoke(sub_ctx))
                           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/opt/conda/lib/python3.12/site-packages/click/core.py", line 1443, in invoke
    return ctx.invoke(self.callback, **ctx.params)
           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/opt/conda/lib/python3.12/site-packages/click/core.py", line 788, in invoke
    return __callback(*args, **kwargs)
           ^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/opt/conda/lib/python3.12/site-packages/disp_s1/cli/validate.py", line 18, in validate
    compare(golden, test, data_dset)
  File "/opt/conda/lib/python3.12/site-packages/disp_s1/validate.py", line 505, in compare
    compare_groups(hf_g, hf_t)
  File "/opt/conda/lib/python3.12/site-packages/disp_s1/validate.py", line 90, in compare_groups
    _validate_dataset(
  File "/opt/conda/lib/python3.12/site-packages/disp_s1/validate.py", line 430, in _validate_dataset
    raise ComparisonError(
disp_s1.validate.ComparisonError: Dataset /short_wavelength_displacement values do not match: Number of pixels failed: 3569054 / 69037976 = 5.17%
[INFO|validate|L503] 2025-03-28T23:22:06+0000: Comparing HDF5 contents...
[INFO|validate|L286] 2025-03-28T23:22:06+0000: Checking displacement...
[INFO|validate|L337] 2025-03-28T23:22:09+0000: Test nan count: 0/3623871 (0.000%)
[INFO|validate|L338] 2025-03-28T23:22:09+0000: Reference nan count: 0/3623871 (0.000%)
[INFO|validate|L366] 2025-03-28T23:22:11+0000: Mean absolute re-wrapped phase error: 0.00000 rad
[INFO|validate|L367] 2025-03-28T23:22:11+0000: Max absolute re-wrapped phase error: 0.00000 rad
[INFO|validate|L371] 2025-03-28T23:22:11+0000: Non-congruent pixel count: 0/3623871 (0.000%)
Traceback (most recent call last):
  File "/opt/conda/bin/disp-s1", line 8, in <module>
    sys.exit(cli_app())
             ^^^^^^^^^
  File "/opt/conda/lib/python3.12/site-packages/click/core.py", line 1161, in __call__
    return self.main(*args, **kwargs)
           ^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/opt/conda/lib/python3.12/site-packages/click/core.py", line 1082, in main
    rv = self.invoke(ctx)
         ^^^^^^^^^^^^^^^^
  File "/opt/conda/lib/python3.12/site-packages/click/core.py", line 1697, in invoke
    return _process_result(sub_ctx.command.invoke(sub_ctx))
                           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/opt/conda/lib/python3.12/site-packages/click/core.py", line 1443, in invoke
    return ctx.invoke(self.callback, **ctx.params)
           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/opt/conda/lib/python3.12/site-packages/click/core.py", line 788, in invoke
    return __callback(*args, **kwargs)
           ^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/opt/conda/lib/python3.12/site-packages/disp_s1/cli/validate.py", line 18, in validate
    compare(golden, test, data_dset)
  File "/opt/conda/lib/python3.12/site-packages/disp_s1/validate.py", line 505, in compare
    compare_groups(hf_g, hf_t)
  File "/opt/conda/lib/python3.12/site-packages/disp_s1/validate.py", line 90, in compare_groups
    _validate_dataset(
  File "/opt/conda/lib/python3.12/site-packages/disp_s1/validate.py", line 430, in _validate_dataset
    raise ComparisonError(
disp_s1.validate.ComparisonError: Dataset /short_wavelength_displacement values do not match: Number of pixels failed: 3561310 / 69037976 = 5.16%
[INFO|validate|L503] 2025-03-28T23:22:15+0000: Comparing HDF5 contents...
[INFO|validate|L286] 2025-03-28T23:22:16+0000: Checking displacement...
[INFO|validate|L337] 2025-03-28T23:22:19+0000: Test nan count: 0/3617628 (0.000%)
[INFO|validate|L338] 2025-03-28T23:22:19+0000: Reference nan count: 0/3617628 (0.000%)
[INFO|validate|L366] 2025-03-28T23:22:20+0000: Mean absolute re-wrapped phase error: 0.00000 rad
[INFO|validate|L367] 2025-03-28T23:22:20+0000: Max absolute re-wrapped phase error: 0.00000 rad
[INFO|validate|L371] 2025-03-28T23:22:20+0000: Non-congruent pixel count: 0/3617628 (0.000%)
Traceback (most recent call last):
  File "/opt/conda/bin/disp-s1", line 8, in <module>
    sys.exit(cli_app())
             ^^^^^^^^^
  File "/opt/conda/lib/python3.12/site-packages/click/core.py", line 1161, in __call__
    return self.main(*args, **kwargs)
           ^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/opt/conda/lib/python3.12/site-packages/click/core.py", line 1082, in main
    rv = self.invoke(ctx)
         ^^^^^^^^^^^^^^^^
  File "/opt/conda/lib/python3.12/site-packages/click/core.py", line 1697, in invoke
    return _process_result(sub_ctx.command.invoke(sub_ctx))
                           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/opt/conda/lib/python3.12/site-packages/click/core.py", line 1443, in invoke
    return ctx.invoke(self.callback, **ctx.params)
           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/opt/conda/lib/python3.12/site-packages/click/core.py", line 788, in invoke
    return __callback(*args, **kwargs)
           ^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/opt/conda/lib/python3.12/site-packages/disp_s1/cli/validate.py", line 18, in validate
    compare(golden, test, data_dset)
  File "/opt/conda/lib/python3.12/site-packages/disp_s1/validate.py", line 505, in compare
    compare_groups(hf_g, hf_t)
  File "/opt/conda/lib/python3.12/site-packages/disp_s1/validate.py", line 90, in compare_groups
    _validate_dataset(
  File "/opt/conda/lib/python3.12/site-packages/disp_s1/validate.py", line 430, in _validate_dataset
    raise ComparisonError(
disp_s1.validate.ComparisonError: Dataset /short_wavelength_displacement values do not match: Number of pixels failed: 3571959 / 69037976 = 5.17%
[INFO|validate|L503] 2025-03-28T23:22:25+0000: Comparing HDF5 contents...
[INFO|validate|L286] 2025-03-28T23:22:25+0000: Checking displacement...
[INFO|validate|L337] 2025-03-28T23:22:28+0000: Test nan count: 0/3614639 (0.000%)
[INFO|validate|L338] 2025-03-28T23:22:28+0000: Reference nan count: 0/3614639 (0.000%)
[INFO|validate|L366] 2025-03-28T23:22:30+0000: Mean absolute re-wrapped phase error: 0.00000 rad
[INFO|validate|L367] 2025-03-28T23:22:30+0000: Max absolute re-wrapped phase error: 0.00000 rad
[INFO|validate|L371] 2025-03-28T23:22:30+0000: Non-congruent pixel count: 0/3614639 (0.000%)
Traceback (most recent call last):
  File "/opt/conda/bin/disp-s1", line 8, in <module>
    sys.exit(cli_app())
             ^^^^^^^^^
  File "/opt/conda/lib/python3.12/site-packages/click/core.py", line 1161, in __call__
    return self.main(*args, **kwargs)
           ^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/opt/conda/lib/python3.12/site-packages/click/core.py", line 1082, in main
    rv = self.invoke(ctx)
         ^^^^^^^^^^^^^^^^
  File "/opt/conda/lib/python3.12/site-packages/click/core.py", line 1697, in invoke
    return _process_result(sub_ctx.command.invoke(sub_ctx))
                           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/opt/conda/lib/python3.12/site-packages/click/core.py", line 1443, in invoke
    return ctx.invoke(self.callback, **ctx.params)
           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/opt/conda/lib/python3.12/site-packages/click/core.py", line 788, in invoke
    return __callback(*args, **kwargs)
           ^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/opt/conda/lib/python3.12/site-packages/disp_s1/cli/validate.py", line 18, in validate
    compare(golden, test, data_dset)
  File "/opt/conda/lib/python3.12/site-packages/disp_s1/validate.py", line 505, in compare
    compare_groups(hf_g, hf_t)
  File "/opt/conda/lib/python3.12/site-packages/disp_s1/validate.py", line 90, in compare_groups
    _validate_dataset(
  File "/opt/conda/lib/python3.12/site-packages/disp_s1/validate.py", line 430, in _validate_dataset
    raise ComparisonError(
disp_s1.validate.ComparisonError: Dataset /short_wavelength_displacement values do not match: Number of pixels failed: 3561916 / 69037976 = 5.16%
[INFO|validate|L503] 2025-03-28T23:22:34+0000: Comparing HDF5 contents...
[INFO|validate|L286] 2025-03-28T23:22:34+0000: Checking displacement...
[INFO|validate|L337] 2025-03-28T23:22:37+0000: Test nan count: 0/3609716 (0.000%)
[INFO|validate|L338] 2025-03-28T23:22:37+0000: Reference nan count: 0/3609716 (0.000%)
[INFO|validate|L366] 2025-03-28T23:22:39+0000: Mean absolute re-wrapped phase error: 0.00000 rad
[INFO|validate|L367] 2025-03-28T23:22:39+0000: Max absolute re-wrapped phase error: 0.00000 rad
[INFO|validate|L371] 2025-03-28T23:22:39+0000: Non-congruent pixel count: 0/3609716 (0.000%)
Traceback (most recent call last):
  File "/opt/conda/bin/disp-s1", line 8, in <module>
    sys.exit(cli_app())
             ^^^^^^^^^
  File "/opt/conda/lib/python3.12/site-packages/click/core.py", line 1161, in __call__
    return self.main(*args, **kwargs)
           ^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/opt/conda/lib/python3.12/site-packages/click/core.py", line 1082, in main
    rv = self.invoke(ctx)
         ^^^^^^^^^^^^^^^^
  File "/opt/conda/lib/python3.12/site-packages/click/core.py", line 1697, in invoke
    return _process_result(sub_ctx.command.invoke(sub_ctx))
                           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/opt/conda/lib/python3.12/site-packages/click/core.py", line 1443, in invoke
    return ctx.invoke(self.callback, **ctx.params)
           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/opt/conda/lib/python3.12/site-packages/click/core.py", line 788, in invoke
    return __callback(*args, **kwargs)
           ^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/opt/conda/lib/python3.12/site-packages/disp_s1/cli/validate.py", line 18, in validate
    compare(golden, test, data_dset)
  File "/opt/conda/lib/python3.12/site-packages/disp_s1/validate.py", line 505, in compare
    compare_groups(hf_g, hf_t)
  File "/opt/conda/lib/python3.12/site-packages/disp_s1/validate.py", line 90, in compare_groups
    _validate_dataset(
  File "/opt/conda/lib/python3.12/site-packages/disp_s1/validate.py", line 430, in _validate_dataset
    raise ComparisonError(
disp_s1.validate.ComparisonError: Dataset /short_wavelength_displacement values do not match: Number of pixels failed: 3572939 / 69037976 = 5.18%
```

<!-- For the current delivery, all checks are expected pass when the AT has been run on an AMD-family instance type. -->

For the current delivery, checks are failing. Delivery data was seen to contain an outdated algorithm parameters file. This has been reported to ADT.