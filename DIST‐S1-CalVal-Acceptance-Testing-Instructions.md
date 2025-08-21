This page contains instructions for performing Acceptance Testing for the DIST-S1 CalVal delivery from the OPERA-ADT team. These instructions pertain to the latest version of the CalVal release, currently SAS **v2.0.4**. These instructions assume the user has Docker installed on their local machine.

**NOTE: For the current delivery, all checks are expected pass when the AT has been run on an AMD-family instance type.**

# Acquiring the DIST-S1 CalVal Docker Image

## For testing delivered images

The image is currently hosted on JPL FN-Artifactory, which requires JPL VPN access and JPL credentials. You may also need to be added to the gov.nasa.jpl.opera.adt organization.

Once you have access, the container tarball delivery is available under
`general/gov/nasa/jpl/opera/adt/dist_s1/r4.1/calval/dockerimg_dist-s1_calval_v2.0.4.tar.gz` and sample data is available under `general/gov/nasa/jpl/opera/adt/dist_s1/r4.1/calval/testdata_dist_s1_calval_2.0.4.zip`

### Loading the image into Docker

The first step in running the DIST-S1 image is to load it into Docker via the following command:

    docker load -i dockerimg_dist-s1_calval_v2.0.4.tar.gz
    rm dockerimg_dist-s1_calval_v2.0.4.tar.gz

Note: For the `2.0.4` delivery, the image is improperly tagged as `ghcr.io/opera-adt/dist-s1:latest`, I have verified this is the correct `2.0.4` image (`id:sha:b2042c80e19e4cfe7058edc9ca513ac0ea3d6b6790ca318ea7dd4f00f18c4dab`). Retag it with:

    docker tag ghcr.io/opera-adt/dist-s1:latest opera/dist-s1:calval_2.0.4
    docker rmi ghcr.io/opera-adt/dist-s1:latest

This should add the Docker image to your local repository with the name `opera/dist-s1` and the tag `calval_2.0.4`. 

    tag="calval_2.0.4"

## For testing iterated images

When errors are found, ADT will push test images to GHCR that we can then quickly evaluate for them to make a new delivery

    tag="<GHCR tag>"
    docker pull ghcr.io/opera-adt/dist-s1:$tag
    docker tag ghcr.io/opera-adt/dist-s1:$tag opera/dist-s1:$tag
    docker rmi ghcr.io/opera-adt/dist-s1:$tag

# Preparing the test data

First we must extract the provided test data:

    unzip testdata_dist_s1_calval_2.0.4.zip


* Create the output directory and ensure it is writable:

    `mkdir -p <DIST_S1_DIR>/output_dir`

    `chmod ga+w <DIST_S1_DIR>/output_dir`

* Create the runconfig directory:

    `mkdir -p <DIST_S1_DIR>/runconfig_dir`

* Create the scratch directory and ensure it is writable:

    `mkdir -p <DIST_S1_DIR>/scratch_dir`

    `chmod ga+w <DIST_S1_DIR>/scratch_dir`

Move the golden dataset runconfig & algorithm parameters files to the runconfig directory:

    mv <DIST_S1_DIR>/testdata_dist_s1_calval_2.0.4/runconfig.yml <DIST_S1_DIR>/runconfig_dir/runconfig.yaml
    mv <DIST_S1_DIR>/testdata_dist_s1_calval_2.0.4/algo_params.yml <DIST_S1_DIR>/runconfig_dir/algorithm_parameters.yaml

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

**NOTE**: Before you run: ensure you're running on an AMD-family instance type

    docker run --rm -i --tty -u $(id -u):$(id -g) \
      -v $(pwd)/testdata_dist_s1_calval_2.0.4:/home/ops/input_dir \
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
└── OPERA_L3_DIST-ALERT-S1_T11SLT_20250121T135246Z_20250821T204250Z_S1_30_v0.1
    ├── OPERA_L3_DIST-ALERT-S1_T11SLT_20250121T135246Z_20250821T204250Z_S1_30_v0.1_GEN-DIST-CONF.tif
    ├── OPERA_L3_DIST-ALERT-S1_T11SLT_20250121T135246Z_20250821T204250Z_S1_30_v0.1_GEN-DIST-COUNT.tif
    ├── OPERA_L3_DIST-ALERT-S1_T11SLT_20250121T135246Z_20250821T204250Z_S1_30_v0.1_GEN-DIST-DATE.tif
    ├── OPERA_L3_DIST-ALERT-S1_T11SLT_20250121T135246Z_20250821T204250Z_S1_30_v0.1_GEN-DIST-DUR.tif
    ├── OPERA_L3_DIST-ALERT-S1_T11SLT_20250121T135246Z_20250821T204250Z_S1_30_v0.1_GEN-DIST-LAST-DATE.tif
    ├── OPERA_L3_DIST-ALERT-S1_T11SLT_20250121T135246Z_20250821T204250Z_S1_30_v0.1_GEN-DIST-PERC.tif
    ├── OPERA_L3_DIST-ALERT-S1_T11SLT_20250121T135246Z_20250821T204250Z_S1_30_v0.1_GEN-DIST-STATUS-ACQ.tif
    ├── OPERA_L3_DIST-ALERT-S1_T11SLT_20250121T135246Z_20250821T204250Z_S1_30_v0.1_GEN-DIST-STATUS.tif
    ├── OPERA_L3_DIST-ALERT-S1_T11SLT_20250121T135246Z_20250821T204250Z_S1_30_v0.1_GEN-METRIC-MAX.tif
    ├── OPERA_L3_DIST-ALERT-S1_T11SLT_20250121T135246Z_20250821T204250Z_S1_30_v0.1_GEN-METRIC.tif
    └── OPERA_L3_DIST-ALERT-S1_T11SLT_20250121T135246Z_20250821T204250Z_S1_30_v0.1.png

1 directory, 11 files
```

**NOTE**: The `20250821T204250Z` portion of this sample product name is the production time, and will be different for each execution of the `dist-s1` container. All other portions of the file names should match.

For this Acceptance Test, ensure the same set of expected files has been created on the local machine.

# Comparing SAS output to golden dataset

First get the output and golden product names (for ease)

    GOLDEN_PRODUCT=$(find testdata_dist_s1_calval_2.0.4/golden_dataset/ -maxdepth 1 -mindepth 1 -type d -name 'OPERA_L3_DIST-ALERT-S1_*' | rev | cut -d / -f 1 | rev | head -1)
    OUTPUT_PRODUCT=$(find output_dir/ -maxdepth 1 -mindepth 1 -type d -name 'OPERA_L3_DIST-ALERT-S1_*' | rev | cut -d / -f 1 | rev | head -1)

The comparison between DIST-S1 products is provided in the SAS Python module. Mount the products into a new, interactive container started to a python interpreter in the DIST conda environment.

    docker run --rm -i --tty --entrypoint /opt/conda/envs/dist-s1-env/bin/python \
      -v $(pwd)/testdata_dist_s1_calval_2.0.4/golden_dataset/:/home/ops/golden_product \
      -v $(pwd)/output_dir:/home/ops/test_product \
      --entrypoint /opt/conda/envs/dist-s1-env/bin/dist-s1 \
      opera/dist-s1:$tag check_equality "/home/ops/golden_product/${GOLDEN_PRODUCT}" "/home/ops/test_product/${OUTPUT_PRODUCT}"

If `Products match` is printed, the test has passed.

## Sample output

```
$ docker run --rm -i --tty --entrypoint /opt/conda/envs/dist-s1-env/bin/python \
>       -v $(pwd)/testdata_dist_s1_calval_2.0.4/golden_dataset/:/home/ops/golden_product \
>       -v $(pwd)/output_dir:/home/ops/test_product \
>       --entrypoint /opt/conda/envs/dist-s1-env/bin/dist-s1 \
>       opera/dist-s1:$tag check_equality "/home/ops/golden_product/${GOLDEN_PRODUCT}" "/home/ops/test_product/${OUTPUT_PRODUCT}"
Products are equal
```

For the current delivery, all checks are expected pass when the AT has been run on an AMD-family instance type.

# Executing the unit test suite within the DIST-S1 container

To ensure the `dist-s1` container is executing as expected, we can also run its built-in Python unit test suite from within the container:

    docker run --rm --entrypoint '/bin/bash' opera/dist-s1:$tag -c -l 'cd dist-s1 && pytest tests'

For this Acceptance Test, we're currently seeing 6 failures in critical test cases, but this seems to be traced to a) the aforementioned optimization issue or b) the test expecting Earthdata Login credentials. This will be referred to ADT.

Below is the current test output: 

````
$ docker run --rm --entrypoint '/bin/bash' opera/dist-s1:$tag -c -l 'cd dist-s1 && pytest tests'
============================= test session starts ==============================
platform linux -- Python 3.13.5, pytest-8.4.1, pluggy-1.6.0
rootdir: /home/ops/dist-s1
configfile: pyproject.toml
plugins: anyio-4.10.0, cov-6.2.1, mock-3.14.1, typeguard-4.4.4
collected 36 items

tests/test_confirmation.py .                                             [  2%]
tests/test_constants.py .                                                [  5%]
tests/test_credentials.py ...                                            [ 13%]
tests/test_lib_packaging.py .                                            [ 16%]
tests/test_main.py ......                                                [ 33%]
tests/test_output_models.py ..                                           [ 38%]
tests/test_runconfig_model.py .........                                  [ 63%]
tests/test_water_mask.py ....                                            [ 75%]
tests/test_workflows.py .........                                        [100%]

=============================== warnings summary ===============================
tests/test_main.py: 4 warnings
tests/test_runconfig_model.py: 4 warnings
tests/test_workflows.py: 8 warnings
  /opt/conda/envs/dist-s1-env/lib/python3.13/site-packages/dem_stitcher/rio_window.py:144: RuntimeWarning: Requesting extent beyond raster bounds of [-130.0, 30.0, -120.0, 40.0]. Shrinking bounds in raster crs to (-120.82893652553759, 34.20681653695985, -120.0, 35.223132916637724).
    warn(

tests/test_output_models.py::test_product_directory_data_from_product_path
  /opt/conda/envs/dist-s1-env/lib/python3.13/site-packages/dist_s1/data_models/output_models.py:313: UserWarning: Layer GEN-DIST-STATUS: nodata masks are inconsistent between compared products
    warn(f'Layer {layer}: nodata masks are inconsistent between compared products', UserWarning)

tests/test_output_models.py::test_product_directory_data_from_product_path
  /opt/conda/envs/dist-s1-env/lib/python3.13/site-packages/dist_s1/data_models/output_models.py:395: UserWarning: Layer GEN-DIST-STATUS: Max diff 2.550000e+02 > tolerance 0.000000e+00 with max diff 2.550000e+02, 0.21% pixels mismatched, 99.36% nodata mismatched
    warn(

tests/test_runconfig_model.py::test_input_data_model_from_cropped_dataset
  /home/ops/dist-s1/tests/test_runconfig_model.py:117: FutureWarning: The behavior of DatetimeProperties.to_pydatetime is deprecated, in a future version this will return a Series containing python datetime objects instead of an ndarray. To retain the old behavior, call `np.array` on the result
    pre_acq_dts = np.array(df[ind_pre & ind_burst].acq_dt.dt.to_pydatetime())

tests/test_runconfig_model.py::test_input_data_model_from_cropped_dataset
  /home/ops/dist-s1/tests/test_runconfig_model.py:118: FutureWarning: The behavior of DatetimeProperties.to_pydatetime is deprecated, in a future version this will return a Series containing python datetime objects instead of an ndarray. To retain the old behavior, call `np.array` on the result
    post_acq_dts = np.array(df[ind_post & ind_burst].acq_dt.dt.to_pydatetime())

tests/test_water_mask.py::test_antimeridian_water_mask
  /opt/conda/envs/dist-s1-env/lib/python3.13/site-packages/dem_stitcher/rio_window.py:144: RuntimeWarning: Requesting extent beyond raster bounds of [-181.2105, 61.84075, -178.48, 63.36825]. Shrinking bounds in raster crs to (-178.78238793370625, 62.08806168410328, -178.48, 63.12101618031541).
    warn(

-- Docs: https://docs.pytest.org/en/stable/how-to/capture-warnings.html
================= 36 passed, 21 warnings in 134.34s (0:02:14) ==================
````
