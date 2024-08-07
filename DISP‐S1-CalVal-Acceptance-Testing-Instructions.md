This page contains instructions for performing Acceptance Testing for the DISP-S1 CalVal delivery from the OPERA-ADT team. These instructions pertain to the latest version of the CalVal release, currently delivery **v5.1**. These instructions assume the user has access to the JPL FN-Artifactory, and has Docker installed on their local machine.

# Acquiring the DISP-S1 CalVal Docker Image

The image is currently hosted on JPL FN-Artifactory, which requires JPL VPN access and JPL credentials. You may also need to be added to the gov.nasa.jpl.opera.adt organization.

Once you have access, the container tarball delivery is available under `general/gov/nasa/jpl/opera/adt/disp_s1/r5.1/calval/dockerimg_disp_s1_calval.tar`
. Sample inputs and outputs are also available under `general/gov/nasa/jpl/opera/adt/disp_s1/r5/calval/delivery_data_small.tar`. (Note, the delivery_data_full.tar should not be used with the AT due to long runtime). 

Documentation for the delivery is under `general/gov/nasa/jpl/opera/adt/disp_s1/r5/calval/documents/`

Download both images to a location on your local machine. This location will be referred to throughout this instructions as `<DISP_S1_DIR>`
Note that the sample data is about 13 gigabytes, so the download from AF may take some time. 

# Loading the image into Docker

The first step in running the DISP-S1 image is to load it into Docker via the following command:

    docker load -i <DISP_S1_DIR>/dockerimg_disp_s1_calval.tar

This should add the Docker image to your local repository with the name `opera/disp-s1` and the tag `0.4.1`. 

# Preparing the test data

Once the `delivery_data_small.tar` file is downloaded to your local machine, unpack it to `<DISP_S1_DIR>`:

    tar -xvf delivery_data_small.tar

This will create the following directories within `<DISP_S1_DIR>`:

* config_files/
* dynamic_ancillary_files/
   * ionosphere_files/
   * static_layers/
   * troposphere_files/
   * dem.tif
   * watermask.tif
* golden_output/
   * forward/
      * compressed_slcs/
   * historical/
      * compressed_slcs/
* input_slcs/

In order to execute the SAS, the input file directory, runconfig and an output location will be mounted into container instance as Docker Volumes. To help streamline this process, we recommend making the following changes within the `<DISP_S1_DIR>` directory:

 * Create a directory named `runconfig` just under `<DISP_S1_DIR>`, and copy the existing runconfig YAML files into it:

    `mkdir -p <DISP_S1_DIR>/runconfig`

    `cp <DISP_S1_DIR>/config_files/*.yaml <DISP_S1_DIR>/runconfig/`

NOTE:  There will be 2 sets of runconfig files one `historical` and one `forward`.  These will be used as input for separate runs of the container.

 * Update the `algorithm_parameters_file` setting in `<DISP_S1_DIR>/runconfig/runconfig_historical.yaml` to point at the version we just copied:

```
     # REQUIRED: Path to file containing SAS algorithm parameters.
     #   Type: string.
     algorithm_parameters_file: runconfig/algorithm_parameters_historical.yaml
```

 * Update the `algorithm_parameters_file` setting in `runconfig_forward.yaml` to point at the version we just copied:

```
    # REQUIRED: Path to file containing SAS algorithm parameters.
    #   Type: string.
    algorithm_parameters_file: runconfig/algorithm_parameters_forward.yaml
```

 * Edit the copied versions of the `runconfig_forward.yaml` and `runconfig_historical.yaml` to change the `threads_per_worker' setting from 16 to 1:

```
    # Number of threads to use per worker. This sets the OMP_NUM_THREADS environment variable in
    #   each python process.
    #   Type: integer.
    threads_per_worker: 1
```

 * Also change the `n_parallel_bursts` setting from 4 to 1:

```
    # If processing separate spatial bursts, number of bursts to run in parallel for wrapped-
    #   phase-estimation.
    #   Type: integer.
    n_parallel_bursts: 1
```

# Executing the DISP-S1 container on the sample datasets

### Running the Forward case

Change directory into the `delivery_data_small/` directory.  

    cd <DISP_S1_DIR>/delivery_data_small

We're now ready to execute the 'forward' configuration of the DISP-S1 Gamma delivery. Run the following the command to kick off execution with the test assets:

**NOTE**: the relative path to the runconfig file must be specified in the docker run command. Assuming you are running from within `<DISP_S1_DIR>`, the `$(pwd)` command can be utilized as a shortcut.

    docker run --rm --user $(id -u):$(id -g) \
       --volume $(pwd):/work \
       opera/disp-s1:0.4.1 disp-s1 run runconfig/runconfig_forward.yaml

The docker container will output progress messages as it runs, e.g.:

`[INFO|displacement|L108] 2024-08-05T18:08:33+0000: Found SLC files from 2 bursts`
...

Execution time for the small test case on opera-dev-pge (**c6i.2xlarge** at time of writing) was about 12 minutes.

When the docker run is finished, `scratch/forward/` and `output/forward/` directories will be created.

The output/forward directory will contain the product file:

`-rw-r--r-- 1 collinss cloud-user 58720256 Aug  5 18:20 20170217_20170430.nc`

There will also be a several .png files and a `compressed_slcs/` directory:

```
-rw-r--r-- 1 collinss cloud-user   301704 Aug  5 18:20 20170217_20170430.displacement.png
-rw-r--r-- 1 collinss cloud-user   307179 Aug  5 18:20 20170217_20170430.short_wavelength_displacement.png
drwxr-xr-x 2 collinss cloud-user      134 Aug  5 18:20 compressed_slcs
```

The `compressed_slcs/` directory contains compressed .h5 files:

```
-rw-r--r-- 1 collinss cloud-user 193774447 Aug  5 18:21 compressed_t027_056725_iw1_20170217_20170217_20170430.h5
-rw-r--r-- 1 collinss cloud-user 193552608 Aug  5 18:21 compressed_t027_056726_iw1_20170217_20170217_20170430.h5
```

### Running the Historical case

Change directory into the `DISP_S1_DIR` directory.  

    cd <DISP_S1_DIR>/

We're now ready to execute the 'historical' DISP-S1 Interface. 

Note: the relative path to the runconfig file must be specified in the docker run command 

    docker run --rm --user $(id -u):$(id -g) \
       --volume $(pwd):/work \
       opera/disp-s1:0.4.1 disp-s1 run runconfig/runconfig_historical.yaml

The docker container will output progress messages as it runs, e.g.:

`[INFO|displacement|L108] 2024-08-05T18:24:55+0000: Found SLC files from 2 bursts`
...

Execution time for the small test case on opera-dev-pge (**r6i.2xlarge** at time of writing) was about 25 minutes.

**NOTE**: Due to the increased memory consumption used by DISP-S1 when running in historical mode, R-family instances (such as r6i.2xlarge) are recommended when running this portion of the Acceptance Test. If the test instance needs to be converted to an R-family instance, contact an OPERA PGE developer. Also note that for the purpose of the Quality Assurance test, an intel-based instance type should be utilized.

When the docker run is finished, `scratch/historical/` and `output/historical/` directories will be created.

The output/historical directory will contain the following product files:

```
-rw-r--r-- 1 collinss cloud-user   293545 Aug  5 19:09 20170217_20170301.displacement.png
-rw-r--r-- 1 collinss cloud-user 62914560 Aug  5 19:09 20170217_20170301.nc
-rw-r--r-- 1 collinss cloud-user   297237 Aug  5 19:09 20170217_20170301.short_wavelength_displacement.png
-rw-r--r-- 1 collinss cloud-user   288945 Aug  5 19:09 20170217_20170313.displacement.png
-rw-r--r-- 1 collinss cloud-user 58720256 Aug  5 19:09 20170217_20170313.nc
-rw-r--r-- 1 collinss cloud-user   294518 Aug  5 19:09 20170217_20170313.short_wavelength_displacement.png
-rw-r--r-- 1 collinss cloud-user   294418 Aug  5 19:10 20170217_20170325.displacement.png
-rw-r--r-- 1 collinss cloud-user 62914560 Aug  5 19:11 20170217_20170325.nc
-rw-r--r-- 1 collinss cloud-user   299086 Aug  5 19:11 20170217_20170325.short_wavelength_displacement.png
-rw-r--r-- 1 collinss cloud-user   299139 Aug  5 19:10 20170217_20170406.displacement.png
-rw-r--r-- 1 collinss cloud-user 58720256 Aug  5 19:11 20170217_20170406.nc
-rw-r--r-- 1 collinss cloud-user   304811 Aug  5 19:11 20170217_20170406.short_wavelength_displacement.png
-rw-r--r-- 1 collinss cloud-user   301072 Aug  5 19:12 20170217_20170418.displacement.png
-rw-r--r-- 1 collinss cloud-user 62914560 Aug  5 19:12 20170217_20170418.nc
-rw-r--r-- 1 collinss cloud-user   304986 Aug  5 19:12 20170217_20170418.short_wavelength_displacement.png
-rw-r--r-- 1 collinss cloud-user   301704 Aug  5 19:12 20170217_20170430.displacement.png
-rw-r--r-- 1 collinss cloud-user 58720256 Aug  5 19:12 20170217_20170430.nc
-rw-r--r-- 1 collinss cloud-user   307179 Aug  5 19:12 20170217_20170430.short_wavelength_displacement.png
drwxr-xr-x 2 collinss cloud-user      134 Aug  5 19:12 compressed_slcs
```

The `compressed_slcs/` directory should contain the following:

```
-rw-r--r-- 1 collinss cloud-user 193774447 Aug  5 19:13 compressed_t027_056725_iw1_20170217_20170217_20170430.h5
-rw-r--r-- 1 collinss cloud-user 193552608 Aug  5 19:13 compressed_t027_056726_iw1_20170217_20170217_20170430.h5
```

# Running the Quality Assurance test
Now that we've successfully executed the SAS container and generated outputs, the last step is to perform a QA check against the expected outputs.

A Python program to compare DISP-S1 products generated by DISP-S1-SAS with expected outputs “golden datasets” is included in the Docker image. The disp-s1 application can run a "validate" workflow that accepts two input files: the golden dataset and the test dataset.

The docker command to run this is:

    docker run --rm --volume $(pwd):/work \
        opera/disp-s1:0.4.1 \
        disp-s1 validate <path to golden dataset> <path to output dataset>

For example, if the SAS was run using the example command above and the result is in the output/ directory, the validation program can be run as as follows:

    docker run --rm --volume $(pwd):/work \
        opera/disp-s1:0.4.1 \
        disp-s1 validate golden_output/forward/20170217_20170430.nc output/forward/20170217_20170430.nc

Currently the small test case produces the following when validating the "forward" mode products:

```
[INFO|validate|L495] 2024-08-07T17:57:22+0000: Comparing HDF5 contents...
[INFO|validate|L187] 2024-08-07T17:57:22+0000: Checking connected component labels...
[INFO|validate|L218] 2024-08-07T17:57:23+0000: Test unwrapped area: 68483111/69037976 (99.196%)
[INFO|validate|L219] 2024-08-07T17:57:23+0000: Reference unwrapped area: 68483111/69037976 (99.196%)
[INFO|validate|L220] 2024-08-07T17:57:23+0000: Intersection/Reference: 68483111/68483111 (100.000%)
[INFO|validate|L221] 2024-08-07T17:57:23+0000: Intersection/Union: 68483111/68483111 (100.000%)
[INFO|validate|L278] 2024-08-07T17:57:35+0000: Checking displacement...
[INFO|validate|L329] 2024-08-07T17:57:39+0000: Test nan count: 0/3026998 (0.000%)
[INFO|validate|L330] 2024-08-07T17:57:39+0000: Reference nan count: 0/3026998 (0.000%)
[INFO|validate|L358] 2024-08-07T17:57:41+0000: Mean absolute re-wrapped phase error: 0.00000 rad
[INFO|validate|L359] 2024-08-07T17:57:41+0000: Max absolute re-wrapped phase error: 0.00173 rad
[INFO|validate|L363] 2024-08-07T17:57:41+0000: Non-congruent pixel count: 0/3026998 (0.000%)
[INFO|validate|L407] 2024-08-07T17:57:41+0000: /identification/product_version: b'0.2' vs. b'0.2'
[INFO|validate|L407] 2024-08-07T17:57:43+0000: /metadata/disp_s1_software_version: b'0.3.0.post1.dev5+g1479096.d20240801' vs. b'0.4.1.post1.dev0+g318eeef.d20240806'
[INFO|validate|L407] 2024-08-07T17:57:43+0000: /metadata/dolphin_software_version: b'0.25.0.post1.dev2+g4cbd5b4' vs. b'0.26.0'
Traceback (most recent call last):
  File "/opt/conda/bin/disp-s1", line 8, in <module>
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
  File "/opt/conda/lib/python3.12/site-packages/disp_s1/cli/validate.py", line 15, in validate
    compare(golden, test, data_dset)
  File "/opt/conda/lib/python3.12/site-packages/disp_s1/validate.py", line 497, in compare
    compare_groups(hf_g, hf_t)
  File "/opt/conda/lib/python3.12/site-packages/disp_s1/validate.py", line 59, in compare_groups
    compare_groups(
  File "/opt/conda/lib/python3.12/site-packages/disp_s1/validate.py", line 68, in compare_groups
    _compare_datasets_attr(golden_dataset, test_dataset)
  File "/opt/conda/lib/python3.12/site-packages/disp_s1/validate.py", line 108, in _compare_datasets_attr
    raise ComparisonError(
disp_s1.validate.ComparisonError: /metadata/pge_runconfig dtypes do not match: |S10634 vs |S10630
```
The mismatch of `pge_runconfig` should be considered benign for this test.

Sample validation output for a pair of products created from the "historical" workflow:
```
[INFO|validate|L495] 2024-08-07T18:41:16+0000: Comparing HDF5 contents...
[INFO|validate|L187] 2024-08-07T18:41:16+0000: Checking connected component labels...
[INFO|validate|L218] 2024-08-07T18:41:17+0000: Test unwrapped area: 68483111/69037976 (99.196%)
[INFO|validate|L219] 2024-08-07T18:41:17+0000: Reference unwrapped area: 68483111/69037976 (99.196%)
[INFO|validate|L220] 2024-08-07T18:41:17+0000: Intersection/Reference: 68483111/68483111 (100.000%)
[INFO|validate|L221] 2024-08-07T18:41:17+0000: Intersection/Union: 68483111/68483111 (100.000%)
Traceback (most recent call last):
  File "/opt/conda/bin/disp-s1", line 8, in <module>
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
  File "/opt/conda/lib/python3.12/site-packages/disp_s1/cli/validate.py", line 15, in validate
    compare(golden, test, data_dset)
  File "/opt/conda/lib/python3.12/site-packages/disp_s1/validate.py", line 497, in compare
    compare_groups(hf_g, hf_t)
  File "/opt/conda/lib/python3.12/site-packages/disp_s1/validate.py", line 59, in compare_groups
    compare_groups(
  File "/opt/conda/lib/python3.12/site-packages/disp_s1/validate.py", line 82, in compare_groups
    _validate_dataset(
  File "/opt/conda/lib/python3.12/site-packages/disp_s1/validate.py", line 422, in _validate_dataset
    raise ComparisonError(
disp_s1.validate.ComparisonError: Dataset /corrections/ionospheric_delay values do not match: Number of pixels failed: 3883276 / 69037976 = 5.62%
```