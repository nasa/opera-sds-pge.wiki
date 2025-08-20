This page contains instructions for performing Acceptance Testing for the DIST-S1 CalVal delivery from the OPERA-ADT team. These instructions pertain to the latest version of the CalVal release, currently SAS **v2.0.1**. These instructions assume the user has Docker installed on their local machine.

**NOTE: For the current delivery, all checks are expected pass when the AT has been run on an AMD-family instance type.**

# Acquiring the DIST-S1 CalVal Docker Image

## For testing delivered images

The image is currently hosted on JPL FN-Artifactory, which requires JPL VPN access and JPL credentials. You may also need to be added to the gov.nasa.jpl.opera.adt organization.

Once you have access, the container tarball delivery is available under
`general/gov/nasa/jpl/opera/adt/dist_s1/r4/calval/dockerimg_dist-s1_calval_2.0.1.tar.gz` and sample data is available under `general/gov/nasa/jpl/opera/adt/dist_s1/r4/calval/test_data.zip`

### Loading the image into Docker

The first step in running the DIST-S1 image is to load it into Docker via the following command:

    docker load -i dockerimg_dist-s1_calval_2.0.1.tar.gz

This should add the Docker image to your local repository with the name `opera/dist-s1` and the tag `calval_2.0.1`. 

    tag="calval_2.0.1"

## For testing iterated images

When errors are found, ADT will push test images to GHCR that we can then quickly evaluate for them to make a new delivery

    tag="<GHCR tag>"
    docker pull ghcr.io/opera-adt/dist-s1:$tag
    docker tag ghcr.io/opera-adt/dist-s1:$tag opera/dist-s1:$tag
    docker rmi ghcr.io/opera-adt/dist-s1:$tag

# Preparing the test data

First we must extract the provided test data:

    unzip test_data.zip


* Create the output directory and ensure it is writable:

    `mkdir -p <DIST_S1_DIR>/output_dir`

    `chmod ga+w <DIST_S1_DIR>/output_dir`

* Create the runconfig directory:

    `mkdir -p <DIST_S1_DIR>/runconfig_dir`

* Create the scratch directory and ensure it is writable:

    `mkdir -p <DIST_S1_DIR>/scratch_dir`

    `chmod ga+w <DIST_S1_DIR>/scratch_dir`

Move the golden dataset runconfig to the runconfig directory:

    mv <DIST_S1_DIR>/test_data/runconfig.yml <DIST_S1_DIR>/runconfig_dir/runconfig.yaml
    mv <DIST_S1_DIR>/test_data/algo_params.yml <DIST_S1_DIR>/runconfig_dir/algorithm_parameters.yaml

You will then need to edit `<DIST_S1_DIR>/runconfig_dir/runconfig.yaml`
- For all input paths (`pre_rtc_copol`, `pre_rtc_crosspol`, `post_rtc_copol`, `post_rtc_crosspol`, `prior_dist_s1_product` and `water_mask_path`), prepend with `/home/ops/input_dir/` 
  - Most can be set with vim command: `:%s/out_1\//\/home\/ops\/input_dir\/out_1\//g`
- Replace `dst_dir` path with `/home/ops/scratch_dir`
- Replace `product_dst_dir` path with `/home/ops/output_dir`
- Replace `input_data_dir` path with `/home/ops/input_dir/out_1`
- Replace `algo_config_path` path with `/home/ops/runconfig_dir/algorithm_parameters.yaml`
# Executing the DIST-S1 container on the sample test data

Change directory into the `<DIST_S1_DIR>` directory.  

    cd <DIST_S1_DIR>/

We're now ready to execute the DIST-S1 CalVal delivery. Run the following the command to kick off execution with the test assets and copy the output products to the mounted `output_dir` volume:

**NOTE**: Docker requires absolute paths for volume arguments, so assuming you are running from within `<DIST_S1_DIR>`, the `$(pwd)` command can be utilized as a shortcut.

    docker run --rm -i --tty -u $(id -u):$(id -g) \
      -v $(pwd)/test_data:/home/ops/input_dir \
      -v $(pwd)/runconfig_dir:/home/ops/runconfig_dir \
      -v $(pwd)/output_dir:/home/ops/output_dir \
      -v $(pwd)/scratch_dir:/home/ops/scratch_dir \
      --entrypoint /opt/conda/envs/dist-s1-env/bin/dist-s1 \
      opera/dist-s1:$tag run_sas --run_config_path /home/ops/runconfig_dir/runconfig.yaml

You should see many progress bars filling your screen before the container exits.

An output product of ten GeoTIFFs and one PNG browse image should be created in the `output_dir`:

```
$ tree output_dir/
output_dir/
└── OPERA_L3_DIST-ALERT-S1_T11SLT_20250121T135246Z_20250820T144503Z_S1_30_v0.1
    ├── OPERA_L3_DIST-ALERT-S1_T11SLT_20250121T135246Z_20250820T144503Z_S1_30_v0.1_GEN-DIST-CONF.tif
    ├── OPERA_L3_DIST-ALERT-S1_T11SLT_20250121T135246Z_20250820T144503Z_S1_30_v0.1_GEN-DIST-COUNT.tif
    ├── OPERA_L3_DIST-ALERT-S1_T11SLT_20250121T135246Z_20250820T144503Z_S1_30_v0.1_GEN-DIST-DATE.tif
    ├── OPERA_L3_DIST-ALERT-S1_T11SLT_20250121T135246Z_20250820T144503Z_S1_30_v0.1_GEN-DIST-DUR.tif
    ├── OPERA_L3_DIST-ALERT-S1_T11SLT_20250121T135246Z_20250820T144503Z_S1_30_v0.1_GEN-DIST-LAST-DATE.tif
    ├── OPERA_L3_DIST-ALERT-S1_T11SLT_20250121T135246Z_20250820T144503Z_S1_30_v0.1_GEN-DIST-PERC.tif
    ├── OPERA_L3_DIST-ALERT-S1_T11SLT_20250121T135246Z_20250820T144503Z_S1_30_v0.1_GEN-DIST-STATUS-ACQ.tif
    ├── OPERA_L3_DIST-ALERT-S1_T11SLT_20250121T135246Z_20250820T144503Z_S1_30_v0.1_GEN-DIST-STATUS.tif
    ├── OPERA_L3_DIST-ALERT-S1_T11SLT_20250121T135246Z_20250820T144503Z_S1_30_v0.1_GEN-METRIC-MAX.tif
    ├── OPERA_L3_DIST-ALERT-S1_T11SLT_20250121T135246Z_20250820T144503Z_S1_30_v0.1_GEN-METRIC.tif
    └── OPERA_L3_DIST-ALERT-S1_T11SLT_20250121T135246Z_20250820T144503Z_S1_30_v0.1.png

1 directory, 11 files
```

**NOTE**: The `20250820T144503Z` portion of this sample product name is the production time, and will be different for each execution of the `dist-s1` container. All other portions of the file names should match.

For this Acceptance Test, ensure the same set of expected files has been created on the local machine.

# Comparing SAS output to golden dataset

First get the output and golden product names (for ease)

    GOLDEN_PRODUCT=$(find test_data/golden_dataset/ -maxdepth 1 -mindepth 1 -type d -name 'OPERA_L3_DIST-ALERT-S1_*' | rev | cut -d / -f 1 | rev | head -1)
    OUTPUT_PRODUCT=$(find output_dir/ -maxdepth 1 -mindepth 1 -type d -name 'OPERA_L3_DIST-ALERT-S1_*' | rev | cut -d / -f 1 | rev | head -1)

The comparison between DIST-S1 products is provided in the SAS Python module. Mount the products into a new, interactive container started to a python interpreter in the DIST conda environment.

    docker run --rm -i --tty --entrypoint /opt/conda/envs/dist-s1-env/bin/python \
      -v $(pwd)/test_data/golden_dataset/:/home/ops/golden_product \
      -v $(pwd)/output_dir:/home/ops/test_product \
      --entrypoint /opt/conda/envs/dist-s1-env/bin/dist-s1 \
      opera/dist-s1:$tag check_equality "/home/ops/golden_product/${GOLDEN_PRODUCT}" "/home/ops/test_product/${OUTPUT_PRODUCT}"

If `Products match` is printed, the test has passed.

## Sample output

```
TBA
```

For the current delivery, all checks are expected pass when the AT has been run on an AMD-family instance type.

# Executing the unit test suite within the DIST-S1 container

To ensure the `dist-s1` container is executing as expected, we can also run its built-in Python unit test suite from within the container:

    docker run --rm --entrypoint '/bin/bash' opera/dist-s1:$tag -c -l 'cd dist-s1 && pytest tests'

For this Acceptance Test, we're currently seeing 6 failures in critical test cases, but this seems to be traced to a) the aforementioned optimization issue or b) the test expecting Earthdata Login credentials. This will be referred to ADT.

Below is the current test output: 

````
$ docker run --rm --entrypoint '/bin/bash' opera/dist-s1:$tag -c -l 'cd dist-s1 && pytest tests'
TBA
````
