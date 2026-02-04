This page contains instructions for performing Acceptance Testing for the DIST-S1 CalVal delivery from the OPERA-ADT team. These instructions pertain to the latest version of the CalVal release, currently SAS **v2.0.11**. These instructions assume the user has Docker installed on their local machine.

**NOTE: For the current delivery, all checks are expected pass when the AT has been run on an AMD-family instance type.**

# Acquiring the DIST-S1 CalVal Docker Image

## For testing delivered images

The image is currently hosted on JPL FN-Artifactory, which requires JPL VPN access and JPL credentials. You may also need to be added to the gov.nasa.jpl.opera.adt organization.

Once you have access, the container tarball delivery is available under
`general/gov/nasa/jpl/opera/adt/dist_s1/r4.7/calval/dockerimg_dist_s1_calval_2.0.11.tar.gz` and sample data is available under `general/gov/nasa/jpl/opera/adt/dist_s1/r4.7/calval/testdata_dist_s1_calval_2.0.11.zip`

### Loading the image into Docker

The first step in running the DIST-S1 image is to load it into Docker via the following command:

    docker load -i dockerimg_dist_s1_calval_2.0.11.tar.gz
    rm dockerimg_dist_s1_calval_2.0.11.tar.gz

Note: For the `2.0.8` delivery, the image is improperly tagged as `ghcr.io/opera-adt/dist-s1:latest`. Retag it with:

    docker tag ghcr.io/opera-adt/dist-s1:latest opera/dist-s1:calval_2.0.11
    docker rmi ghcr.io/opera-adt/dist-s1:latest

This should add the Docker image to your local repository with the name `opera/dist-s1` and the tag `calval_2.0.11`. 

    tag="calval_2.0.11"

## For testing iterated images

When errors are found, ADT will push test images to GHCR that we can then quickly evaluate for them to make a new delivery

    tag="<GHCR tag>"
    docker pull ghcr.io/opera-adt/dist-s1:$tag
    docker tag ghcr.io/opera-adt/dist-s1:$tag opera/dist-s1:$tag
    docker rmi ghcr.io/opera-adt/dist-s1:$tag

# Preparing the test data

First we must extract the provided test data:

    unzip testdata_dist_s1_calval_2.0.11.zip

**NOTE: The current test data delivery has a slight bug wherein each file exists inside a directory of the same name (eg, example.tif/example.tif). The following script should correct it**

```python
import os
import shutil

for root, dirs, files in os.walk('testdata_dist_s1_calval_2.0.11'):
    for file in files:
            src = os.path.join(root, file)
            dst = os.path.join(os.path.dirname(root), file)
            tmp = os.path.join(os.path.dirname(root), 'temp')
            shutil.move(src, tmp)
            os.rmdir(dst)
            shutil.move(tmp, dst)

```


* Create the output directory and ensure it is writable:

    `mkdir -p <DIST_S1_DIR>/output_dir`

    `chmod ga+w <DIST_S1_DIR>/output_dir`

* Create the runconfig directory:

    `mkdir -p <DIST_S1_DIR>/runconfig_dir`

* Create the scratch directory and ensure it is writable:

    `mkdir -p <DIST_S1_DIR>/scratch_dir`

    `chmod ga+w <DIST_S1_DIR>/scratch_dir`

Move the golden dataset runconfig & algorithm parameters files to the runconfig directory:

    mv <DIST_S1_DIR>/testdata_dist_s1_calval_2.0.11/runconfig.yml <DIST_S1_DIR>/runconfig_dir/runconfig.yaml
    mv <DIST_S1_DIR>/testdata_dist_s1_calval_2.0.11/algo_params.yml <DIST_S1_DIR>/runconfig_dir/algorithm_parameters.yaml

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
      -v $(pwd)/testdata_dist_s1_calval_2.0.11:/home/ops/input_dir \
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
└── OPERA_L3_DIST-ALERT-S1_T11SLT_20250121T135246Z_20251204T223854Z_S1A_30_v0.1
    ├── OPERA_L3_DIST-ALERT-S1_T11SLT_20250121T135246Z_20251204T223854Z_S1A_30_v0.1_GEN-DIST-CONF.tif
    ├── OPERA_L3_DIST-ALERT-S1_T11SLT_20250121T135246Z_20251204T223854Z_S1A_30_v0.1_GEN-DIST-COUNT.tif
    ├── OPERA_L3_DIST-ALERT-S1_T11SLT_20250121T135246Z_20251204T223854Z_S1A_30_v0.1_GEN-DIST-DATE.tif
    ├── OPERA_L3_DIST-ALERT-S1_T11SLT_20250121T135246Z_20251204T223854Z_S1A_30_v0.1_GEN-DIST-DUR.tif
    ├── OPERA_L3_DIST-ALERT-S1_T11SLT_20250121T135246Z_20251204T223854Z_S1A_30_v0.1_GEN-DIST-LAST-DATE.tif
    ├── OPERA_L3_DIST-ALERT-S1_T11SLT_20250121T135246Z_20251204T223854Z_S1A_30_v0.1_GEN-DIST-PERC.tif
    ├── OPERA_L3_DIST-ALERT-S1_T11SLT_20250121T135246Z_20251204T223854Z_S1A_30_v0.1_GEN-DIST-STATUS-ACQ.tif
    ├── OPERA_L3_DIST-ALERT-S1_T11SLT_20250121T135246Z_20251204T223854Z_S1A_30_v0.1_GEN-DIST-STATUS.tif
    ├── OPERA_L3_DIST-ALERT-S1_T11SLT_20250121T135246Z_20251204T223854Z_S1A_30_v0.1_GEN-METRIC-MAX.tif
    ├── OPERA_L3_DIST-ALERT-S1_T11SLT_20250121T135246Z_20251204T223854Z_S1A_30_v0.1_GEN-METRIC.tif
    └── OPERA_L3_DIST-ALERT-S1_T11SLT_20250121T135246Z_20251204T223854Z_S1A_30_v0.1.png

1 directory, 11 files
```

**NOTE**: The `20251204T223854Z` portion of this sample product name is the production time, and will be different for each execution of the `dist-s1` container. All other portions of the file names should match.

For this Acceptance Test, ensure the same set of expected files has been created on the local machine.

# Comparing SAS output to golden dataset

First get the output and golden product names (for ease)

    GOLDEN_PRODUCT=$(find testdata_dist_s1_calval_2.0.8/golden_dataset/ -maxdepth 1 -mindepth 1 -type d -name 'OPERA_L3_DIST-ALERT-S1_*' | rev | cut -d / -f 1 | rev | head -1)
    OUTPUT_PRODUCT=$(find output_dir/ -maxdepth 1 -mindepth 1 -type d -name 'OPERA_L3_DIST-ALERT-S1_*' | rev | cut -d / -f 1 | rev | head -1)

The comparison between DIST-S1 products is provided in the SAS Python module. Mount the products into a new, interactive container started to a python interpreter in the DIST conda environment.

    docker run --rm -i --tty --entrypoint /opt/conda/envs/dist-s1-env/bin/python \
      -v $(pwd)/testdata_dist_s1_calval_2.0.8/golden_dataset/:/home/ops/golden_product \
      -v $(pwd)/output_dir:/home/ops/test_product \
      --entrypoint /opt/conda/envs/dist-s1-env/bin/dist-s1 \
      opera/dist-s1:$tag check_equality "/home/ops/golden_product/${GOLDEN_PRODUCT}" "/home/ops/test_product/${OUTPUT_PRODUCT}"

If `Products are equal` is printed, the test has passed.

## Sample output

```
$ docker run --rm -i --tty --entrypoint /opt/conda/envs/dist-s1-env/bin/python \
>       -v $(pwd)/testdata_dist_s1_calval_2.0.8/golden_dataset/:/home/ops/golden_product \
>       -v $(pwd)/output_dir:/home/ops/test_product \
>       --entrypoint /opt/conda/envs/dist-s1-env/bin/dist-s1 \
>       opera/dist-s1:$tag check_equality "/home/ops/golden_product/${GOLDEN_PRODUCT}" "/home/ops/test_product/${OUTPUT_PRODUCT}"
Products are equal
```

For the current delivery, all checks are expected pass when the AT has been run on an AMD-family instance type.

# Executing the unit test suite within the DIST-S1 container

To ensure the `dist-s1` container is executing as expected, we can also run its built-in Python unit test suite from within the container:

    docker run --rm --entrypoint '/bin/bash' opera/dist-s1:$tag -c -l 'cd dist-s1 && pytest tests'

Below is the current test output: 

````
$ $ docker run --rm --entrypoint '/bin/bash' opera/dist-s1:$tag -c -l 'cd dist-s1 && pytest tests'
============================= test session starts ==============================
platform linux -- Python 3.13.10, pytest-9.0.1, pluggy-1.6.0
rootdir: /home/ops/dist-s1
configfile: pyproject.toml
plugins: anyio-4.12.0, cov-7.0.0, mock-3.15.1, typeguard-4.4.4
collected 52 items

tests/test_aws.py .                                                      [  1%]
tests/test_confirmation.py .                                             [  3%]
tests/test_constants.py .                                                [  5%]
tests/test_credentials.py ...                                            [ 11%]
tests/test_lib_packaging.py .                                            [ 13%]
tests/test_main.py ..........                                            [ 32%]
tests/test_output_models.py ..                                           [ 36%]
tests/test_runconfig_model.py ..................                         [ 71%]
tests/test_water_mask.py ....                                            [ 78%]
tests/test_workflows.py ...........                                      [100%]

=============================== warnings summary ===============================
../../../opt/conda/envs/dist-s1-env/lib/python3.13/site-packages/distmetrics/mahalanobis.py:14
  /opt/conda/envs/dist-s1-env/lib/python3.13/site-packages/distmetrics/mahalanobis.py:14: PydanticDeprecatedSince212: Using `@model_validator` with mode='after' on a classmethod is deprecated. Instead, use an instance method. See the documentation at https://docs.pydantic.dev/2.12/concepts/validators/#model-after-validator. Deprecated in Pydantic V2.12 to be removed in V3.0.
    @model_validator(mode='after')

../../../opt/conda/envs/dist-s1-env/lib/python3.13/site-packages/distmetrics/mahalanobis.py:32
  /opt/conda/envs/dist-s1-env/lib/python3.13/site-packages/distmetrics/mahalanobis.py:32: PydanticDeprecatedSince212: Using `@model_validator` with mode='after' on a classmethod is deprecated. Instead, use an instance method. See the documentation at https://docs.pydantic.dev/2.12/concepts/validators/#model-after-validator. Deprecated in Pydantic V2.12 to be removed in V3.0.
    @model_validator(mode='after')

../../../opt/conda/envs/dist-s1-env/lib/python3.13/site-packages/distmetrics/logratio.py:13
  /opt/conda/envs/dist-s1-env/lib/python3.13/site-packages/distmetrics/logratio.py:13: PydanticDeprecatedSince212: Using `@model_validator` with mode='after' on a classmethod is deprecated. Instead, use an instance method. See the documentation at https://docs.pydantic.dev/2.12/concepts/validators/#model-after-validator. Deprecated in Pydantic V2.12 to be removed in V3.0.
    @model_validator(mode='after')

../../../opt/conda/envs/dist-s1-env/lib/python3.13/site-packages/distmetrics/tf_metric.py:19
  /opt/conda/envs/dist-s1-env/lib/python3.13/site-packages/distmetrics/tf_metric.py:19: PydanticDeprecatedSince212: Using `@model_validator` with mode='after' on a classmethod is deprecated. Instead, use an instance method. See the documentation at https://docs.pydantic.dev/2.12/concepts/validators/#model-after-validator. Deprecated in Pydantic V2.12 to be removed in V3.0.
    @model_validator(mode='after')

tests/test_main.py::test_dist_s1_sas_main
tests/test_runconfig_model.py::test_validate_max_context_length
tests/test_runconfig_model.py::test_duplicated_baseline_inputs
tests/test_workflows.py::test_dist_s1_sas_workflow_no_confirmation[prior-None]
  /opt/conda/envs/dist-s1-env/lib/python3.13/site-packages/dem_stitcher/rio_window.py:144: RuntimeWarning: Requesting extent beyond raster bounds of [-130.0, 30.0, -120.0, 40.0]. Shrinking bounds in raster crs to (-120.828936525537, 34.2068165368965, -120.0, 35.2231329166311).
    warn(

tests/test_output_models.py::test_product_directory_data_from_product_path
  /opt/conda/envs/dist-s1-env/lib/python3.13/site-packages/dist_s1/data_models/output_models.py:316: UserWarning: Layer GEN-DIST-STATUS: nodata masks are inconsistent between compared products
    warn(f'Layer {layer}: nodata masks are inconsistent between compared products', UserWarning)

tests/test_output_models.py::test_product_directory_data_from_product_path
  /opt/conda/envs/dist-s1-env/lib/python3.13/site-packages/dist_s1/data_models/output_models.py:401: UserWarning: Layer GEN-DIST-STATUS: Max diff 2.550000e+02 > tolerance 0.000000e+00 with max diff 2.550000e+02, 0.21% pixels mismatched, 99.36% nodata mismatched
    warn(

tests/test_runconfig_model.py::test_input_data_model_from_cropped_dataset
  /home/ops/dist-s1/tests/test_runconfig_model.py:117: FutureWarning: The behavior of DatetimeProperties.to_pydatetime is deprecated, in a future version this will return a Series containing python datetime objects instead of an ndarray. To retain the old behavior, call `np.array` on the result
    pre_acq_dts = np.array(df[ind_pre & ind_burst].acq_dt.dt.to_pydatetime())

tests/test_runconfig_model.py::test_input_data_model_from_cropped_dataset
  /home/ops/dist-s1/tests/test_runconfig_model.py:118: FutureWarning: The behavior of DatetimeProperties.to_pydatetime is deprecated, in a future version this will return a Series containing python datetime objects instead of an ndarray. To retain the old behavior, call `np.array` on the result
    post_acq_dts = np.array(df[ind_post & ind_burst].acq_dt.dt.to_pydatetime())

-- Docs: https://docs.pytest.org/en/stable/how-to/capture-warnings.html
================= 52 passed, 12 warnings in 175.92s (0:02:55) ==================
````
