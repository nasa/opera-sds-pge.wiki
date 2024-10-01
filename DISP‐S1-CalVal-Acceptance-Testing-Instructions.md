This page contains instructions for performing Acceptance Testing for the DISP-S1 CalVal delivery from the OPERA-ADT team. These instructions pertain to the latest version of the CalVal release, currently delivery **v5.4**. These instructions assume the user has access to the JPL Artifactory-FN, and has Docker installed on their local machine.

# Acquiring the DISP-S1 CalVal Docker Image

The image is currently hosted on JPL Artifactory-FN, which requires JPL VPN access and JPL credentials. You may also need to be added to the gov.nasa.jpl.opera.adt organization.

Once you have access, the container tarball delivery is available under `general/gov/nasa/jpl/opera/adt/disp_s1/r5.4/calval/dockerimg_disp_s1_calval.tar`. Sample inputs and outputs are also available under `general/gov/nasa/jpl/opera/adt/disp_s1/r5.4/calval/delivery_data_small.tar`. 

Documentation for the current delivery is under `general/gov/nasa/jpl/opera/adt/disp_s1/r5/calval/documents/`

Download both images to a location on your local machine. This location will be referred to throughout this instructions as `<DISP_S1_DIR>`

# Loading the image into Docker

The first step in running the DISP-S1 image is to load it into Docker via the following command:

    docker load -i <DISP_S1_DIR>/dockerimg_disp_s1_calval.tar

This should add the Docker image to your local repository with the name `opera/disp-s1` and the tag `0.4.4`. 

# Preparing the test data

Once the `delivery_data_small.tar` file is downloaded to your local machine, unpack it to `<DISP_S1_DIR>`:

    tar -xvf delivery_data_small.tar
    mv delivery_data_small/* .
    rm -rf delivery_data_small

This will create the following directories within `<DISP_S1_DIR>`:

* config_files/
* dynamic_ancillary_files/
   * dem.tif
   * ionosphere_files/
   * static_layers/
   * troposphere_files/
   * water_mask.tif
   * water_mask.tif.aux.xml
* golden_output/
   * forward/
      * compressed_slcs/
   * historical/
      * compressed_slcs/
* input_slcs/
* static_ancillary_files/

In order to execute the SAS, the input file directory, runconfig and an output location will be mounted into the container instance as Docker Volumes. To help streamline this process, we recommend making the following changes within the `<DISP_S1_DIR>` directory:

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

Change directory into the `<DISP_S1_DIR>` directory.  

    cd <DISP_S1_DIR>/

We're now ready to execute the 'forward' configuration of the DISP-S1 CalVal delivery. Run the following the command to kick off execution with the test assets:

**NOTE**: the relative path to the runconfig file must be specified in the docker run command. Assuming you are running from within `<DISP_S1_DIR>`, the `$(pwd)` command can be utilized as a shortcut.

    docker run --rm --user $(id -u):$(id -g) \
       --volume $(pwd):/work \
       opera/disp-s1:0.4.4 disp-s1 run runconfig/runconfig_forward.yaml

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
       opera/disp-s1:0.4.4 disp-s1 run runconfig/runconfig_historical.yaml

The docker container will output progress messages as it runs, e.g.:

`[INFO|displacement|L100] 2024-10-01T16:23:19+0000: Found SLC files from 2 bursts`
...

Execution time for the small test case on opera-dev-pge (**r6i.2xlarge** at time of writing) was about 40 minutes.

**NOTE**: Due to the increased memory consumption used by DISP-S1 when running in historical mode, R-family instances (such as r6i.2xlarge) are recommended when running this portion of the Acceptance Test. If the test instance needs to be converted to an R-family instance, contact an OPERA PGE developer. Also note that for the purpose of the Quality Assurance test, an intel-based instance type should be utilized.

When the docker run is finished, `scratch/historical/` and `output/historical/` directories will be created.

The output/historical directory will contain the following product files:

```
-rw-r--r-- 1 collinss cloud-user   245083 Oct  1 16:58 20170217_20170301.displacement.png
-rw-r--r-- 1 collinss cloud-user 83886080 Oct  1 16:58 20170217_20170301.nc
-rw-r--r-- 1 collinss cloud-user   239899 Oct  1 16:58 20170217_20170301.short_wavelength_displacement.png
-rw-r--r-- 1 collinss cloud-user   240711 Oct  1 16:58 20170217_20170313.displacement.png
-rw-r--r-- 1 collinss cloud-user 83886080 Oct  1 16:58 20170217_20170313.nc
-rw-r--r-- 1 collinss cloud-user   242537 Oct  1 16:58 20170217_20170313.short_wavelength_displacement.png
-rw-r--r-- 1 collinss cloud-user   250131 Oct  1 16:59 20170217_20170325.displacement.png
-rw-r--r-- 1 collinss cloud-user 83886080 Oct  1 16:59 20170217_20170325.nc
-rw-r--r-- 1 collinss cloud-user   253410 Oct  1 16:59 20170217_20170325.short_wavelength_displacement.png
-rw-r--r-- 1 collinss cloud-user   246973 Oct  1 16:59 20170217_20170406.displacement.png
-rw-r--r-- 1 collinss cloud-user 83886080 Oct  1 16:59 20170217_20170406.nc
-rw-r--r-- 1 collinss cloud-user   250881 Oct  1 16:59 20170217_20170406.short_wavelength_displacement.png
-rw-r--r-- 1 collinss cloud-user   248986 Oct  1 17:00 20170217_20170418.displacement.png
-rw-r--r-- 1 collinss cloud-user 83886080 Oct  1 17:00 20170217_20170418.nc
-rw-r--r-- 1 collinss cloud-user   249955 Oct  1 17:00 20170217_20170418.short_wavelength_displacement.png
-rw-r--r-- 1 collinss cloud-user   252733 Oct  1 17:00 20170418_20170430.displacement.png
-rw-r--r-- 1 collinss cloud-user 83886080 Oct  1 17:00 20170418_20170430.nc
-rw-r--r-- 1 collinss cloud-user   247840 Oct  1 17:00 20170418_20170430.short_wavelength_displacement.png
drwxr-xr-x 2 collinss cloud-user      134 Oct  1 17:00 compressed_slcs
```

The `compressed_slcs/` directory should contain the following:

```
-rw-r--r-- 1 collinss cloud-user 193773799 Oct  1 17:01 compressed_t027_056725_iw1_20170418_20170217_20170430.h5
-rw-r--r-- 1 collinss cloud-user 193550062 Oct  1 17:01 compressed_t027_056726_iw1_20170418_20170217_20170430.h5
```

# Running the Quality Assurance test
Now that we've successfully executed the SAS container and generated outputs, the last step is to perform a QA check against the expected outputs.

A Python program to compare DISP-S1 products generated by DISP-S1-SAS with expected outputs “golden datasets” is included in the Docker image. The disp-s1 application can run a "validate" workflow that accepts two input files: the golden dataset and the test dataset.

The docker command to run this is:

    docker run --rm --volume $(pwd):/work \
        opera/disp-s1:0.4.4 \
        disp-s1 validate <path to golden dataset> <path to output dataset>

For example, if the SAS was run using the example command above and the result is in the output/ directory, the validation program can be run as as follows:

    docker run --rm --volume $(pwd):/work \
        opera/disp-s1:0.4.3 \
        disp-s1 validate golden_output/forward/20170217_20170430.nc output/forward/20170217_20170430.nc

    for f in `find golden_output/historical/ -type f -iname '*.nc' | sed 's|^.*/||'`; do docker run --rm --volume $(pwd):/work opera/disp-s1:0.4.4 disp-s1 validate golden_output/historical/$f output/historical/$f; done

Currently the test produces one the following two types of errors across all output products (both forward and historical): 

```
$ docker run --rm --volume $(pwd):/work opera/disp-s1:0.4.4 disp-s1 validate golden_output/historical/20170217_20170313.nc output/historical/20170217_20170313.nc
[INFO|validate|L501] 2024-10-01T18:07:07+0000: Comparing HDF5 contents...
[INFO|validate|L193] 2024-10-01T18:07:07+0000: Checking connected component labels...
[INFO|validate|L224] 2024-10-01T18:07:08+0000: Test unwrapped area: 68916084/69037976 (99.823%)
[INFO|validate|L225] 2024-10-01T18:07:08+0000: Reference unwrapped area: 68668368/69037976 (99.465%)
[INFO|validate|L226] 2024-10-01T18:07:08+0000: Intersection/Reference: 68599755/68668368 (99.900%)
[INFO|validate|L227] 2024-10-01T18:07:08+0000: Intersection/Union: 68599755/68984697 (99.442%)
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
  File "/opt/conda/lib/python3.12/site-packages/disp_s1/validate.py", line 503, in compare
    compare_groups(hf_g, hf_t)
  File "/opt/conda/lib/python3.12/site-packages/disp_s1/validate.py", line 65, in compare_groups
    compare_groups(
  File "/opt/conda/lib/python3.12/site-packages/disp_s1/validate.py", line 88, in compare_groups
    _validate_dataset(
  File "/opt/conda/lib/python3.12/site-packages/disp_s1/validate.py", line 428, in _validate_dataset
    raise ComparisonError(
disp_s1.validate.ComparisonError: Dataset /corrections/solid_earth_tide values do not match: Number of pixels failed: 3883276 / 69037976 = 5.62%
```
And
```
$ docker run --rm --volume $(pwd):/work opera/disp-s1:0.4.4 disp-s1 validate golden_output/historical/20170217_20170418.nc output/historical/20170217_20170418.nc
[INFO|validate|L501] 2024-10-01T18:07:49+0000: Comparing HDF5 contents...
[INFO|validate|L193] 2024-10-01T18:07:49+0000: Checking connected component labels...
[INFO|validate|L224] 2024-10-01T18:07:50+0000: Test unwrapped area: 68855124/69037976 (99.735%)
[INFO|validate|L225] 2024-10-01T18:07:50+0000: Reference unwrapped area: 68522564/69037976 (99.253%)
[INFO|validate|L226] 2024-10-01T18:07:50+0000: Intersection/Reference: 68422021/68522564 (99.853%)
[INFO|validate|L227] 2024-10-01T18:07:50+0000: Intersection/Union: 68422021/68955667 (99.226%)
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
  File "/opt/conda/lib/python3.12/site-packages/disp_s1/validate.py", line 503, in compare
    compare_groups(hf_g, hf_t)
  File "/opt/conda/lib/python3.12/site-packages/disp_s1/validate.py", line 65, in compare_groups
    compare_groups(
  File "/opt/conda/lib/python3.12/site-packages/disp_s1/validate.py", line 74, in compare_groups
    _compare_datasets_attr(golden_dataset, test_dataset)
  File "/opt/conda/lib/python3.12/site-packages/disp_s1/validate.py", line 136, in _compare_datasets_attr
    raise ComparisonError(
disp_s1.validate.ComparisonError: /corrections/reference_point attribute values for key 'rows' do not match: [3270] vs [3275]
```



