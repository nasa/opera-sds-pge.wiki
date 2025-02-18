This page contains instructions for performing Acceptance Testing for the DIST-S1 Beta delivery from the OPERA-ADT team. These instructions pertain to the latest version of the Interface release, currently SAS **v0.0.4**. These instructions assume the user has Docker installed on their local machine.

# Acquiring the DIST-S1 Interface Docker Image

The image is currently hosted on JPL FN-Artifactory, which requires JPL VPN access and JPL credentials. You may also need to be added to the gov.nasa.jpl.opera.adt organization.

Once you have access, the container tarball delivery is available under
`general/gov/nasa/jpl/opera/adt/dist_s1/r2/beta/dockerimg_dist_s1_beta_0.0.4.tar`

Test inputs/golden dataset are bundled with the image.

# Loading the image into Docker

The first step in running the DIST-S1 image is to load it into Docker via the following command:

    docker load -i dockerimg_dist_s1_beta_0.0.4.tar

This should add the Docker image to your local repository with the name `opera/dist-s1` and the tag `beta_0.0.4`. 

# Preparing the test data

For the current DIST-S1 Beta delivery, a partial copy of the test data is bundled into the SAS Docker image for use with the built-in unit test suite. This test data can be copied to the local filesystem so we can execute the `dist-s1` container in a production-like fashion. The location the files are copied to will be referred to throughout these instructions as `<DIST_S1_DIR>`. Before copying out of the container, we must run the provided preparation command to download the remaining test data and produce the runconfig file.

* Create the output directory:

    `mkdir -p <DIST_S1_DIR>/output_dir`

* Create the runconfig directory and ensure it is writable:

    `mkdir -p <DIST_S1_DIR>/runconfig_dir`

**NOTE**: Make sure you have a .netrc file with credentials for urs.earthdata.nasa.gov:
```netrc
machine urs.earthdata.nasa.gov
    login <username>
    password <password>
```

First start the `dist-s1` container with an infinite loop in detached mode (looping because it will exit immediately by default):

    container_id=$(docker run -d --rm --name dist-s1 -v <NETRC_FILE_PATH>:/home/ops/.netrc opera/dist-s1:beta_0.0.4 "while true; do : ; done")

Then start an interactive shell in the container
    docker exec -it dist-s1 bash
    
**NOTE**: We instruct the container to use the name "dist-s1" for easy reference in the following command. 

**TEMPORARY**: Due to a bug, you will need to edit the script code and remove some lines:

    vim dist-s1/src/dist_s1/__main__.py

and delete the following lines around line number 95
```python
@click.option(
    '--bucket',
    type=str,
    default=None,
    required=False,
    help='S3 bucket to upload the final products to.',
)
@click.option(
    '--bucket_prefix',
    type=str,
    default='',
    required=False,
    help='S3 bucket prefix to upload the final products to.',
)
```

then save and exit vim and rebuild

    python -m pip install --no-cache-dir /home/ops/dist-s1

**END TEMPORARY PATCH**

Now run the following command to download the remaining test data and produce the runconfig and transfer it out of the container:

    dist-s1 run_sas_prep --post_date '2025-01-02' --track_number 137 --dst_dir /home/ops/dist-s1/tests/test_data/cropped/  --memory_strategy high  --moderate_confidence_threshold 3.5 --high_confidence_threshold 5.5 --post_date_buffer_days 1 --apply_water_mask false --n_lookbacks 3 --product_dst_dir /home/ops/output_dir --mgrs_tile_id 10SGD

Now exit the shell with Ctrl+D

Next, to extract the test data and the runconfig:

    docker cp dist-s1:home/ops/dist-s1/tests/test_data <DIST_S1_DIR>
    docker cp dist-s1:home/ops/run_config.yml <DIST_S1_DIR>/runconfig_dir/

You should see something like `Successfully copied 1.62MB to <DIST_S1_DIR>/.`

Lastly, to terminate the running `dist-s1` container:

    docker kill $container_id

# NOTE -- Below this line is an unedited duplicate of the I/F instructions - Will be updated soon

In order to execute the SAS, the test data directory, runconfig and an output location will be mounted into the container instance as Docker Volumes. To help streamline this process, we recommend making the following changes within the `<DIST_S1_DIR>` directory:

* Create the output directory:

    `mkdir -p <DIST_S1_DIR>/output_dir`

* Create the runconfig directory and copy the test `runconfig.yml` file into it:

    `mkdir -p <DIST_S1_DIR>/runconfig_dir`

    `cp <DIST_S1_DIR>/test_data/10SGD_cropped/runconfig.yml <DIST_S1_DIR>/runconfig_dir`

# Executing the DIST-S1 container on the sample test data

Change directory into the `<DIST_S1_DIR>` directory.  

    cd <DIST_S1_DIR>/

We're now ready to execute the DIST-S1 Interface delivery. Run the following the command to kick off execution with the test assets and copy the output products to the mounted `output_dir` volume:

**NOTE**: Docker requires absolute paths for volume arguments, so assuming you are running from within `<DIST_S1_DIR>`, the `$(pwd)` command can be utilized as a shortcut.

    docker run --rm -i --tty -u $(id -u):$(id -g) \
      -v $(pwd)/test_data:/home/ops/test_data \
      -v $(pwd)/runconfig_dir:/home/ops/runconfig_dir \
      -v $(pwd)/output_dir:/home/ops/output_dir \
      ghcr.io/opera-adt/dist-s1:0.0.3 sh -c "/opt/conda/envs/dist-s1-env/bin/dist-s1 run_sas --runconfig_yml_path /home/ops/runconfig_dir/runconfig.yml && mv /home/ops/OPERA_L3_DIST-ALERT-S1* /home/ops/output_dir/"

You should see the following almost instantaneously:

    Writing to DIST-S1 product to directory: /home/ops/OPERA_L3_DIST-ALERT-S1_T10SGD_20241103T015902Z_20241204T175000Z_S1_30_v0.0.1

**NOTE**: The `20241204T175000Z` portion of this sample product name is the production time, and will be different for each execution of the `dist-s1` container. All other portions of the file name should match.

The output results should also have been copied to `<DIST_S1_DIR>/output_dir`:

     $ ls $(pwd)/output_dir/*
    <DIST_S1_DIR>/output_dir/OPERA_L3_DIST-ALERT-S1_T10SGD_20241103T015902Z_20241204T175000Z_S1_30_v0.0.1:
    OPERA_L3_DIST-ALERT-S1_T10SGD_20241103T015902Z_20241204T175000Z_S1_30_v0.0.1_DATE-FIRST.tif       OPERA_L3_DIST-ALERT-S1_T10SGD_20241103T015902Z_20241204T175000Z_S1_30_v0.0.1_GEN-METRIC.tif
    OPERA_L3_DIST-ALERT-S1_T10SGD_20241103T015902Z_20241204T175000Z_S1_30_v0.0.1_DATE-LATEST.tif      OPERA_L3_DIST-ALERT-S1_T10SGD_20241103T015902Z_20241204T175000Z_S1_30_v0.0.1_N-DIST.tif
    OPERA_L3_DIST-ALERT-S1_T10SGD_20241103T015902Z_20241204T175000Z_S1_30_v0.0.1_DIST-STATUS-ACQ.tif  OPERA_L3_DIST-ALERT-S1_T10SGD_20241103T015902Z_20241204T175000Z_S1_30_v0.0.1_N-OBS.tif
    OPERA_L3_DIST-ALERT-S1_T10SGD_20241103T015902Z_20241204T175000Z_S1_30_v0.0.1_DIST-STATUS.tif

For this Acceptance Test, ensure the same set of expected files has been created on the local machine.

# Executing the unit test suite within the DIST-S1 container

To ensure the `dist-s1` container is executing as expected, we can also run its built-in Python unit test suite from within the container:

    docker run --rm ghcr.io/opera-adt/dist-s1:0.0.3 bash -l -c 'cd dist-s1 && pytest tests'

For this Acceptance Test, all tests within the suite are expected to pass. A passing pytest report should match the following:

```
$ docker run ghcr.io/opera-adt/dist-s1:0.0.3 bash -l -c 'cd dist-s1 && pytest tests'
============================= test session starts ==============================
platform linux -- Python 3.13.0, pytest-8.3.3, pluggy-1.5.0
rootdir: /home/ops/dist-s1
configfile: pyproject.toml
plugins: anyio-4.6.2.post1, cov-6.0.0
collected 3 items

tests/test_main.py .                                                     [ 33%]
tests/test_package.py .                                                  [ 66%]
tests/test_runconfig_model.py .                                          [100%]

============================== 3 passed in 1.44s ===============================
```
