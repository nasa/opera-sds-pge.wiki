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
[INFO|displacement|L117] 2026-03-02T17:06:25+0000: Found SLC files from 1 bursts
[INFO|wrapped_phase|L103] 2026-03-02T17:06:25+0000: Running wrapped phase estimation in /work/scratch/forward/phase_linking
[INFO|masking|L317] 2026-03-02T17:08:50+0000: Creating mask for bounds POLYGON ((-153.98542241810978 17.313278360026157, -154.00313734279445 20.3256784222768, -157.2543815521091 20.276802474040757, -157.17950492256563 17.272128348739386, -153.98542241810978 17.313278360026157))
[INFO|masking|L341] 2026-03-02T17:09:07+0000: Created /work/scratch/forward/phase_linking/bounds_mask.tif
```

Execution time for the small test case on opera-dev-pge (**r6a.4xlarge** at time of writing) was about 4 hours 50 minutes.

**NOTE**: Due to the increased memory consumption used by DISP-NI when running in forward mode, R-family instances (such as r6[a|i].4xlarge) are recommended when running this portion of the Acceptance Test. If the test instance needs to be converted to an R-family instance, contact an OPERA PGE developer. **Also note that for the purpose of the Quality Assurance test, an AMD-based instance type should be utilized.**

When the docker run is finished, `scratch/forward/` and `output/forward/` directories will be created.

The output/forward directory will contain the following product files:

```
output/forward/
├── [ 216M]  20260107_20260119.nc
├── [ 986K]  20260107_20260119.short_wavelength_displacement.png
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
[INFO|displacement|L117] 2026-03-02T22:00:25+0000: Found SLC files from 1 bursts
[INFO|wrapped_phase|L103] 2026-03-02T22:00:25+0000: Running wrapped phase estimation in /work/scratch/historical/phase_linking
[INFO|masking|L317] 2026-03-02T22:02:57+0000: Creating mask for bounds POLYGON ((-153.98542241810978 17.313278360026157, -154.00313734279445 20.3256784222768, -157.2543815521091 20.276802474040757, -157.17950492256563 17.272128348739386, -153.98542241810978 17.313278360026157))
[INFO|masking|L341] 2026-03-02T22:03:14+0000: Created /work/scratch/historical/phase_linking/bounds_mask.tif
```
...

Execution time for the small test case on opera-dev-pge (**r6a.4xlarge** at time of writing) was about 5 hours 40 minutes.

**NOTE**: Due to the increased memory consumption used by DISP-NI when running in historical mode, R-family instances (such as r6[a|i].4xlarge) are recommended when running this portion of the Acceptance Test. If the test instance needs to be converted to an R-family instance, contact an OPERA PGE developer. **Also note that for the purpose of the Quality Assurance test, an AMD-based instance type should be utilized.**

When the docker run is finished, `scratch/historical/` and `output/historical/` directories will be created.

The output/historical directory will contain the following product files:

```
output/historical/
├── [ 220M]  20251108_20251120.nc
├── [ 983K]  20251108_20251120.short_wavelength_displacement.png
├── [ 220M]  20251108_20251202.nc
├── [ 920K]  20251108_20251202.short_wavelength_displacement.png
├── [ 224M]  20251108_20251226.nc
├── [ 954K]  20251108_20251226.short_wavelength_displacement.png
├── [ 224M]  20251108_20260107.nc
├── [1007K]  20251108_20260107.short_wavelength_displacement.png
├── [ 224M]  20251108_20260119.nc
├── [ 965K]  20251108_20260119.short_wavelength_displacement.png
└── [   54]  compressed_slcs
    └── [ 6.0G]  compressed_20260119_20251108_20260119.h5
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
Matplotlib created a temporary cache directory at /tmp/matplotlib-7011cwit because the default path (/home/mamba/.cache/matplotlib) is not a writable directory; it is highly recommended to set the MPLCONFIGDIR environment variable to a writable directory, in particular to speed up the import of Matplotlib and to better support multiprocessing.
[INFO|validate|L502] 2026-03-03T15:26:59+0000: Comparing HDF5 contents...
[INFO|validate|L194] 2026-03-03T15:26:59+0000: Checking connected component labels...
[INFO|validate|L225] 2026-03-03T15:27:01+0000: Test unwrapped area: 9007145/125876736 (7.156%)
[INFO|validate|L226] 2026-03-03T15:27:01+0000: Reference unwrapped area: 9007546/125876736 (7.156%)
[INFO|validate|L227] 2026-03-03T15:27:01+0000: Intersection/Reference: 9002096/9007546 (99.939%)
[INFO|validate|L228] 2026-03-03T15:27:01+0000: Intersection/Union: 9002096/9012595 (99.884%)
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