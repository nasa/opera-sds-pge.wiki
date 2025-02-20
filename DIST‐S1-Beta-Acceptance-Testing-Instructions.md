This page contains instructions for performing Acceptance Testing for the DIST-S1 Beta delivery from the OPERA-ADT team. These instructions pertain to the latest version of the Interface release, currently SAS **v0.0.4**. These instructions assume the user has Docker installed on their local machine.

# Acquiring the DIST-S1 Beta Docker Image

## For testing delivered images

The image is currently hosted on JPL FN-Artifactory, which requires JPL VPN access and JPL credentials. You may also need to be added to the gov.nasa.jpl.opera.adt organization.

Once you have access, the container tarball delivery is available under
`general/gov/nasa/jpl/opera/adt/dist_s1/r2/beta/dockerimg_dist_s1_beta_0.0.4.tar`

Test inputs/golden dataset are bundled with the image.

### Loading the image into Docker

The first step in running the DIST-S1 image is to load it into Docker via the following command:

    docker load -i dockerimg_dist_s1_beta_0.0.4.tar

This should add the Docker image to your local repository with the name `opera/dist-s1` and the tag `beta_0.0.4`. 

    tag="beta_0.0.4"

## For testing iterated images

When errors are found, ADT will push test images to GHCR that we can then quickly evaluate for them to make a new delivery

    docker pull ghcr.io/opera-adt/dist-s1:test
    docker tag ghcr.io/opera-adt/dist-s1:test opera/dist-s1:test
    docker rmi ghcr.io/opera-adt/dist-s1:test
    tag="test"

# Preparing the test data

For the current DIST-S1 Beta delivery, a copy of the test data is bundled into the SAS Docker image for use with the built-in unit test suite. This test data can be copied to the local filesystem so we can execute the `dist-s1` container in a production-like fashion. The location the files are copied to will be referred to throughout these instructions as `<DIST_S1_DIR>`.

* Create the output directory:

    `mkdir -p <DIST_S1_DIR>/output_dir`

* Create the runconfig directory and ensure it is writable:

    `mkdir -p <DIST_S1_DIR>/runconfig_dir`

* Create the scratch directory and ensure it is writable:

    `mkdir -p <DIST_S1_DIR>/scratch_dir`

First start the `dist-s1` container with an infinite loop in detached mode (looping because it will exit immediately by default):

    container_id=$(docker run -d --rm --name dist-s1 opera/dist-s1:$tag "while true; do : ; done")

**NOTE**: We instruct the container to use the name "dist-s1" for easy reference in the following command. 

Next, to extract the test data:

    docker cp dist-s1:home/ops/dist-s1/tests/test_data <DIST_S1_DIR>

You should see something like `Successfully copied 33.1MB to <DIST_S1_DIR>/.`

Lastly, to terminate the running `dist-s1` container:

    docker kill $container_id

Move the golden dataset runconfig to the runconfig directory:

    mv <DIST_S1_DIR>/test_data/cropped/sample_runconfig_10SGD_cropped.yml <DIST_S1_DIR>/runconfig_dir/runconfig.yaml

You will then need to edit <DIST_S1_DIR>/runconfig_dir/run_config.yml
- For all input paths (`pre_rtc_copol`, `pre_rtc_crosspol`, `post_rtc_copol`, and `post_rtc_crosspol`), replace `test_data/cropped/` with `/home/ops/input_dir/` (vim command: `:%s/test_data\/cropped\//\/home\/ops\/input_dir\//g`)
- Replace `dst_dir` path with `/home/ops/scratch_dir`
- Replace `product_dst_dir` path with `/home/ops/output_dir`

# Executing the DIST-S1 container on the sample test data

Change directory into the `<DIST_S1_DIR>` directory.  

    cd <DIST_S1_DIR>/

We're now ready to execute the DIST-S1 Interface delivery. Run the following the command to kick off execution with the test assets and copy the output products to the mounted `output_dir` volume:

**NOTE**: Docker requires absolute paths for volume arguments, so assuming you are running from within `<DIST_S1_DIR>`, the `$(pwd)` command can be utilized as a shortcut.

    docker run --rm -i --tty -u $(id -u):$(id -g) \
      -v $(pwd)/test_data/cropped:/home/ops/input_dir \
      -v $(pwd)/runconfig_dir:/home/ops/runconfig_dir \
      -v $(pwd)/output_dir:/home/ops/output_dir \
      -v $(pwd)/scratch_dir:/home/ops/scratch_dir \
      opera/dist-s1:$tag "/opt/miniforge/envs/dist-s1-env/bin/dist-s1 run_sas --runconfig_yml_path /home/ops/runconfig_dir/runconfig.yaml"

**NOTE**: For delivered 0.0.4 image, use `/opt/conda/envs/dist-s1-env/bin/dist-s1`

You should see many progress bars filling your screen before the container exits.

Currently, the output product is placed in the scratch_dir:

```
(base) [rileykk@opera-dev-pge dist-s1-beta]$ ll scratch_dir/
total 8
drwxr-xr-x  6 rileykk cloud-user   74 Feb 19 23:07 disturbance
drwxr-xr-x  3 rileykk cloud-user   21 Feb 19 23:07 metrics
drwxr-xr-x  5 rileykk cloud-user   51 Feb 19 23:07 normal_params
drwxr-xr-x  2 rileykk cloud-user 4096 Feb 19 23:08 OPERA_L3_DIST-ALERT-S1_T10SGD_20250102T015857Z_20250219T230831Z_S1_30_v0.1
drwxr-xr-x  2 rileykk cloud-user  127 Feb 19 23:08 pre_product
drwxr-xr-x 13 rileykk cloud-user 4096 Feb 19 23:07 tv_despeckle

(base) [rileykk@opera-dev-pge dist-s1-beta]$ ll scratch_dir/OPERA_L3_DIST-ALERT-S1_T10SGD_20250102T015857Z_20250219T230831Z_S1_30_v0.1/
total 1192
-rw-r--r-- 1 rileykk cloud-user 131741 Feb 19 23:08 OPERA_L3_DIST-ALERT-S1_T10SGD_20250102T015857Z_20250219T230831Z_S1_30_v0.1_DIST-GEN-STATUS-ACQ.tif
-rw-r--r-- 1 rileykk cloud-user 131835 Feb 19 23:08 OPERA_L3_DIST-ALERT-S1_T10SGD_20250102T015857Z_20250219T230831Z_S1_30_v0.1_DIST-GEN-STATUS.tif
-rw-r--r-- 1 rileykk cloud-user 918527 Feb 19 23:08 OPERA_L3_DIST-ALERT-S1_T10SGD_20250102T015857Z_20250219T230831Z_S1_30_v0.1_GEN-METRIC.tif
-rw-r--r-- 1 rileykk cloud-user  26844 Feb 19 23:08 OPERA_L3_DIST-ALERT-S1_T10SGD_20250102T015857Z_20250219T230831Z_S1_30_v0.1.png
```

**NOTE**: The `20250219T230831Z` portion of this sample product name is the production time, and will be different for each execution of the `dist-s1` container. All other portions of the file name should match.

For this Acceptance Test, ensure the same set of expected files has been created on the local machine.

# Comparing SAS output to golden dataset

First get the output and golden product names (for ease)

GOLDEN_PRODUCT=$(find test_data/golden_datasets/10SGD/ -maxdepth 1 -mindepth 1 -type d -name 'OPERA_L3_DIST-ALERT-S1_*' | rev | cut -d / -f 1 | rev | head -1)
OUTPUT_PRODUCT=$(find scratch_dir/ -maxdepth 1 -mindepth 1 -type d -name 'OPERA_L3_DIST-ALERT-S1_*' | rev | cut -d / -f 1 | rev | head -1)

The comparison between DIST-S1 products is provided in the SAS Python module. Mount the products into a new, interactive container started to a python interpreter in the DIST conda environment.

If the product was placed in scratch_dir:

    docker run --rm -i --tty --entrypoint /opt/miniforge/envs/dist-s1-env/bin/python \
      -v $(pwd)/test_data/golden_datasets/10SGD/$GOLDEN_PRODUCT:/home/ops/golden_product/$GOLDEN_PRODUCT \
      -v $(pwd)/scratch_dir/$OUTPUT_PRODUCT:/home/ops/test_product/$OUTPUT_PRODUCT \
      -e OUTPUT_PRODUCT=$OUTPUT_PRODUCT -e GOLDEN_PRODUCT=$GOLDEN_PRODUCT \
      opera/dist-s1:$tag 

If the product was placed in output_dir:

    docker run --rm -i --tty --entrypoint /opt/miniforge/envs/dist-s1-env/bin/python \
      -v $(pwd)/test_data/golden_datasets/10SGD/$GOLDEN_PRODUCT:/home/ops/golden_product/$GOLDEN_PRODUCT \
      -v $(pwd)/output_dir/$OUTPUT_PRODUCT:/home/ops/test_product/$OUTPUT_PRODUCT \
      -e OUTPUT_PRODUCT=$OUTPUT_PRODUCT -e GOLDEN_PRODUCT=$GOLDEN_PRODUCT \
      opera/dist-s1:$tag 

Copy the following script into it:

```python
import os
from dist_s1.data_models.output_models import ProductDirectoryData

golden_product_name = os.environ['GOLDEN_PRODUCT']
test_product_name = os.environ['OUTPUT_PRODUCT']

golden_product = ProductDirectoryData.from_product_path(f'/home/ops/golden_product/{golden_product_name}')
test_product = ProductDirectoryData.from_product_path(f'/home/ops/test_product/{test_product_name}')

if golden_product == test_product:
    print('Products match')
else:
    print('Products do not match')
```

If `Products match` is printed, the test has passed.

## Sample output

```
(base) [rileykk@opera-dev-pge dist-s1-beta]$ docker run --rm -i --tty --entrypoint /opt/miniforge/envs/dist-s1-env/bin/python       -v $(pwd)/test_data/golden_datasets/10SGD/$GOLDEN_PRODUCT:/home/ops/golden_product/$GOLDEN_PRODUCT       -v $(pwd)/scratch_dir/$OUTPUT_PRODUCT:/home/ops/test_product/$OUTPUT_PRODUCT       -e OUTPUT_PRODUCT=$OUTPUT_PRODUCT -e GOLDEN_PRODUCT=$GOLDEN_PRODUCT       opera/dist-s1:$tag
Python 3.13.2 | packaged by conda-forge | (main, Feb 17 2025, 14:10:22) [GCC 13.3.0] on linux
Type "help", "copyright", "credits" or "license" for more information.
>>> import os
... from dist_s1.data_models.output_models import ProductDirectoryData
...
... golden_product_name = os.environ['GOLDEN_PRODUCT']
... test_product_name = os.environ['OUTPUT_PRODUCT']
...
... golden_product = ProductDirectoryData.from_product_path(f'/home/ops/golden_product/{golden_product_name}')
... test_product = ProductDirectoryData.from_product_path(f'/home/ops/test_product/{test_product_name}')
...
... if golden_product == test_product:
...     print('Products match')
... else:
...     print('Products do not match')
...
Products match
>>>
```

# NOTE -- Below this line is an unedited duplicate of the I/F instructions - Will be updated soon


# Executing the unit test suite within the DIST-S1 container

To ensure the `dist-s1` container is executing as expected, we can also run its built-in Python unit test suite from within the container:

    docker run --rm opera/dist-s1:$tag 'cd dist-s1 && pytest tests'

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
