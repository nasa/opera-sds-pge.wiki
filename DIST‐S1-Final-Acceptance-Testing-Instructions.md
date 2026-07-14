This page contains instructions for performing Acceptance Testing for the DIST-S1 Final delivery from the OPERA-ADT team. These instructions pertain to the latest version of the Final release, currently SAS **v2.0.18**. These instructions assume the user has Docker installed on their local machine.

**NOTE: For the current delivery, all checks are expected pass when the AT has been run on an Intel- or AMD-family instance type.**

# Acquiring the DIST-S1 Final Docker Image

## For testing delivered images

The image is currently hosted on JPL FN-Artifactory, which requires JPL VPN access and JPL credentials. You may also need to be added to the gov.nasa.jpl.opera.adt organization.

Once you have access, the container tarball delivery is available under
`general/gov/nasa/jpl/opera/adt/dist_s1/r4.11/calval/dockerimg_dist_s1_calval_2.0.18.tar.gz` and sample data is available under `general/gov/nasa/jpl/opera/adt/dist_s1/r4.11/calval/testdata_dist_s1_calval_2.0.18.zip`

### Loading the image into Docker

The first step in running the DIST-S1 image is to load it into Docker via the following command:

    docker load -i dockerimg_dist_s1_calval_2.0.18.tar.gz
    rm dockerimg_dist_s1_calval_2.0.18.tar.gz

Note: For the `2.0.18` delivery, the image is improperly tagged as `ghcr.io/opera-adt/dist-s1:latest`. Retag it with:

    docker tag ghcr.io/opera-adt/dist-s1:latest opera/dist-s1:final_2.0.18
    docker rmi ghcr.io/opera-adt/dist-s1:latest

This should add the Docker image to your local repository with the name `opera/dist-s1` and the tag `final_2.0.18`. 

    tag="final_2.0.18"

## For testing iterated images

When errors are found, ADT will push test images to GHCR that we can then quickly evaluate for them to make a new delivery

    tag="<GHCR tag>"
    docker pull ghcr.io/opera-adt/dist-s1:$tag
    docker tag ghcr.io/opera-adt/dist-s1:$tag opera/dist-s1:$tag
    docker rmi ghcr.io/opera-adt/dist-s1:$tag

# Preparing the test data

First we must extract the provided test data:

    unzip testdata_dist_s1_calval_2.0.18.zip
    rm testdata_dist_s1_calval_2.0.18.zip

* Create the output directory and ensure it is writable:

    `mkdir -p <DIST_S1_DIR>/output_dir`

    `chmod ga+w <DIST_S1_DIR>/output_dir`

* Create the runconfig directory:

    `mkdir -p <DIST_S1_DIR>/runconfig_dir`

* Create the scratch directory and ensure it is writable:

    `mkdir -p <DIST_S1_DIR>/scratch_dir`

    `chmod ga+w <DIST_S1_DIR>/scratch_dir`

Move the golden dataset runconfig & algorithm parameters files to the runconfig directory:

    mv <DIST_S1_DIR>/testdata_dist_s1_calval_2.0.18/runconfig.yml <DIST_S1_DIR>/runconfig_dir/runconfig.yaml
    mv <DIST_S1_DIR>/testdata_dist_s1_calval_2.0.18/algo_params.yml <DIST_S1_DIR>/runconfig_dir/algorithm_parameters.yaml

You will then need to edit `<DIST_S1_DIR>/runconfig_dir/runconfig.yaml`
- For all input paths (`pre_rtc_copol`, `pre_rtc_crosspol`, `post_rtc_copol`, `post_rtc_crosspol`, `prior_dist_s1_product` and `src_water_mask_path` (if set)), prepend with `/home/ops/input_dir/` 
  - Most can be set wit:h vim command: `:%s/out_1\//\/home\/ops\/input_dir\/out_1\//g`
- Replace `dst_dir` path with `/home/ops/scratch_dir`
- Replace `product_dst_dir` path with `/home/ops/output_dir`
- Replace `input_data_dir` path with `/home/ops/input_dir/out_1`
- Replace `algo_config_path` path with `/home/ops/runconfig_dir/algorithm_parameters.yaml`
# Executing the DIST-S1 container on the sample test data

Change directory into the `<DIST_S1_DIR>` directory.  

    cd <DIST_S1_DIR>/

We're now ready to execute the DIST-S1 Final delivery. Run the following the command to kick off execution with the test assets and copy the output products to the mounted `output_dir` volume:

**NOTE**: Docker requires absolute paths for volume arguments, so assuming you are running from within `<DIST_S1_DIR>`, the `$(pwd)` command can be utilized as a shortcut.

**NOTE**: Before you run: ensure you're running on an Intel-family instance type

    docker run --rm -i --tty -u $(id -u):$(id -g) \
      -v $(pwd)/testdata_dist_s1_calval_2.0.18:/home/ops/input_dir \
      -v $(pwd)/runconfig_dir:/home/ops/runconfig_dir \
      -v $(pwd)/output_dir:/home/ops/output_dir \
      -v $(pwd)/scratch_dir:/home/ops/scratch_dir \
      --entrypoint /home/ops/dist-s1/.pixi/envs/default/bin/dist-s1 \
      opera/dist-s1:$tag run_sas --run_config_path /home/ops/runconfig_dir/runconfig.yaml

You should see many progress bars filling your screen before the container exits.

An output product of ten GeoTIFFs and one PNG browse image should be created in the `output_dir`:

```
$ tree -h output_dir/
output_dir/
└── [ 4.0K]  OPERA_L3_DIST-ALERT-S1_T11SLT_20250121T135246Z_20260713T183653Z_S1A_30_v1.0
    ├── [  35K]  OPERA_L3_DIST-ALERT-S1_T11SLT_20250121T135246Z_20260713T183653Z_S1A_30_v1.0_BROWSE.png
    ├── [ 1.9M]  OPERA_L3_DIST-ALERT-S1_T11SLT_20250121T135246Z_20260713T183653Z_S1A_30_v1.0_GEN-DIST-CONF.tif
    ├── [ 275K]  OPERA_L3_DIST-ALERT-S1_T11SLT_20250121T135246Z_20260713T183653Z_S1A_30_v1.0_GEN-DIST-COUNT.tif
    ├── [ 530K]  OPERA_L3_DIST-ALERT-S1_T11SLT_20250121T135246Z_20260713T183653Z_S1A_30_v1.0_GEN-DIST-DATE.tif
    ├── [ 370K]  OPERA_L3_DIST-ALERT-S1_T11SLT_20250121T135246Z_20260713T183653Z_S1A_30_v1.0_GEN-DIST-DUR.tif
    ├── [  57K]  OPERA_L3_DIST-ALERT-S1_T11SLT_20250121T135246Z_20260713T183653Z_S1A_30_v1.0_GEN-DIST-LAST-DATE.tif
    ├── [ 593K]  OPERA_L3_DIST-ALERT-S1_T11SLT_20250121T135246Z_20260713T183653Z_S1A_30_v1.0_GEN-DIST-PERC.tif
    ├── [ 266K]  OPERA_L3_DIST-ALERT-S1_T11SLT_20250121T135246Z_20260713T183653Z_S1A_30_v1.0_GEN-DIST-STATUS-ACQ.tif
    ├── [ 289K]  OPERA_L3_DIST-ALERT-S1_T11SLT_20250121T135246Z_20260713T183653Z_S1A_30_v1.0_GEN-DIST-STATUS.tif
    ├── [ 2.4M]  OPERA_L3_DIST-ALERT-S1_T11SLT_20250121T135246Z_20260713T183653Z_S1A_30_v1.0_GEN-METRIC-MAX.tif
    └── [  24M]  OPERA_L3_DIST-ALERT-S1_T11SLT_20250121T135246Z_20260713T183653Z_S1A_30_v1.0_GEN-METRIC.tif

1 directory, 11 files
```

**NOTE**: The `20260713T183653Z` portion of this sample product name is the production time, and will be different for each execution of the `dist-s1` container. All other portions of the file names should match.

For this Acceptance Test, ensure the same set of expected files has been created on the local machine.

# Comparing SAS output to golden dataset

First get the output and golden product names (for ease)

    GOLDEN_PRODUCT=$(find testdata_dist_s1_calval_2.0.18/golden_dataset/ -maxdepth 1 -mindepth 1 -type d -name 'OPERA_L3_DIST-ALERT-S1_*' | rev | cut -d / -f 1 | rev | head -1)
    OUTPUT_PRODUCT=$(find output_dir/ -maxdepth 1 -mindepth 1 -type d -name 'OPERA_L3_DIST-ALERT-S1_*' | rev | cut -d / -f 1 | rev | head -1)

The comparison between DIST-S1 products is provided in the SAS Python module. Mount the products into a new, interactive container started to a python interpreter in the DIST conda environment.

    docker run --rm -i --tty --entrypoint /opt/conda/envs/dist-s1-env/bin/python \
      -v $(pwd)/testdata_dist_s1_calval_2.0.18/golden_dataset/:/home/ops/golden_product \
      -v $(pwd)/output_dir:/home/ops/test_product \
      --entrypoint /home/ops/dist-s1/.pixi/envs/default/bin/dist-s1 \
      opera/dist-s1:$tag check_equality "/home/ops/golden_product/${GOLDEN_PRODUCT}" "/home/ops/test_product/${OUTPUT_PRODUCT}"

If `Products are equal` is printed, the test has passed.

## Sample output

```
$ docker run --rm -i --tty --entrypoint /opt/conda/envs/dist-s1-env/bin/python \
>       -v $(pwd)/testdata_dist_s1_calval_2.0.18/golden_dataset/:/home/ops/golden_product \
>       -v $(pwd)/output_dir:/home/ops/test_product \
>       --entrypoint /home/ops/dist-s1/.pixi/envs/default/bin/dist-s1 \
>       opera/dist-s1:$tag check_equality "/home/ops/golden_product/${GOLDEN_PRODUCT}" "/home/ops/test_product/${OUTPUT_PRODUCT}"

Products are equal
```

For the current delivery, all checks are expected pass when the AT has been run on an Intel- or AMD-family instance type.

# Executing the unit test suite within the DIST-S1 container

To ensure the `dist-s1` container is executing as expected, we can also run its built-in Python unit test suite from within the container:

    docker run --rm --entrypoint '/bin/bash' opera/dist-s1:$tag -c -l 'cd dist-s1 && pytest tests'

Below is the current test output: 

````
$ docker run --rm --entrypoint '/bin/bash' opera/dist-s1:$tag -c -l 'cd dist-s1 && pytest tests'
============================= test session starts ==============================
platform linux -- Python 3.13.14, pytest-9.1.1, pluggy-1.6.0
rootdir: /home/ops/dist-s1
configfile: pyproject.toml
plugins: anyio-4.14.1, cov-7.1.0, mock-3.15.1, typeguard-4.5.2
collected 59 items

tests/test_aws.py ......                                                 [ 10%]
tests/test_confirmation.py .                                             [ 11%]
tests/test_constants.py .                                                [ 13%]
tests/test_credentials.py ...                                            [ 18%]
tests/test_lib_packaging.py .                                            [ 20%]
tests/test_main.py ...........                                           [ 38%]
tests/test_output_models.py .F                                           [ 42%]
tests/test_runconfig_model.py ..................                         [ 72%]
tests/test_water_mask.py ....                                            [ 79%]
tests/test_workflows.py ............                                     [100%]

=================================== FAILURES ===================================
__________________________ test_from_product_path_s3 ___________________________

test_dir = PosixPath('/home/ops/dist-s1/tests')

    def test_from_product_path_s3(test_dir: Path) -> None:
        """Test loading product from public S3 bucket."""
        s3_uri = 's3://dist-s1-golden-datasets/2.0.9/golden_dataset/OPERA_L3_DIST-ALERT-S1_T11SLT_20250121T135246Z_20251215T221221Z_S1A_30_v0.1/'

>       product = DistS1ProductDirectory.from_product_path(s3_uri)
                  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

tests/test_output_models.py:69:
_ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _
src/dist_s1/data_models/output_models.py:480: in from_product_path
    return cls._from_s3_product_path(str(product_dir_path))
           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
_ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _

cls = <class 'dist_s1.data_models.output_models.DistS1ProductDirectory'>
s3_uri = 's3://dist-s1-golden-datasets/2.0.9/golden_dataset/OPERA_L3_DIST-ALERT-S1_T11SLT_20250121T135246Z_20251215T221221Z_S1A_30_v0.1/'

    @classmethod
    def _from_s3_product_path(cls, s3_uri: str) -> 'DistS1ProductDirectory':
        """Load from S3 location."""
        bucket, key_prefix = parse_s3_uri(s3_uri)

        if not check_s3_prefix_exists(bucket, key_prefix):
>           raise ValueError(f'S3 product directory does not exist: {s3_uri}')
E           ValueError: S3 product directory does not exist: s3://dist-s1-golden-datasets/2.0.9/golden_dataset/OPERA_L3_DIST-ALERT-S1_T11SLT_20250121T135246Z_20251215T221221Z_S1A_30_v0.1/

src/dist_s1/data_models/output_models.py:508: ValueError
=============================== warnings summary ===============================
.pixi/envs/default/lib/python3.13/site-packages/distmetrics/logratio.py:13
  /home/ops/dist-s1/.pixi/envs/default/lib/python3.13/site-packages/distmetrics/logratio.py:13: PydanticDeprecatedSince212: Using `@model_validator` with mode='after' on a classmethod is deprecated. Instead, use an instance method. See the documentation at https://docs.pydantic.dev/2.13/concepts/validators/#model-after-validator. Deprecated in Pydantic V2.12 to be removed in V3.0.
    @model_validator(mode='after')

.pixi/envs/default/lib/python3.13/site-packages/distmetrics/tf_metric.py:19
  /home/ops/dist-s1/.pixi/envs/default/lib/python3.13/site-packages/distmetrics/tf_metric.py:19: PydanticDeprecatedSince212: Using `@model_validator` with mode='after' on a classmethod is deprecated. Instead, use an instance method. See the documentation at https://docs.pydantic.dev/2.13/concepts/validators/#model-after-validator. Deprecated in Pydantic V2.12 to be removed in V3.0.
    @model_validator(mode='after')

tests/test_main.py: 283 warnings
tests/test_workflows.py: 419 warnings
  /home/ops/dist-s1/src/dist_s1/rio_tools.py:34: DeprecationWarning: Setting the shape on a NumPy array has been deprecated in NumPy 2.5.
  As an alternative, you can create a new view using np.reshape (with copy=False if needed).
    X = ds.read(1)

tests/test_main.py: 22 warnings
tests/test_workflows.py: 26 warnings
  /home/ops/dist-s1/src/dist_s1/packaging.py:48: DeprecationWarning: Setting the shape on a NumPy array has been deprecated in NumPy 2.5.
  As an alternative, you can create a new view using np.reshape (with copy=False if needed).
    band = ds.read(1)

tests/test_main.py: 22 warnings
tests/test_workflows.py: 26 warnings
  /home/ops/dist-s1/src/dist_s1/packaging.py:57: DeprecationWarning: Setting the shape on a NumPy array has been deprecated in NumPy 2.5.
  As an alternative, you can create a new view using np.reshape (with copy=False if needed).
    band = ds.read(1, out_shape=(output_height, output_width), resampling=Resampling.nearest)

tests/test_main.py::test_dist_s1_sas_main
tests/test_workflows.py::test_dist_s1_sas_workflow_no_confirmation[prior-None]
tests/test_workflows.py::test_dist_s1_sas_workflow_no_confirmation[current-None]
tests/test_workflows.py::test_dist_s1_sas_workflow_with_confirmation
  /home/ops/dist-s1/.pixi/envs/default/lib/python3.13/site-packages/dem_stitcher/rio_window.py:144: RuntimeWarning: Requesting extent beyond raster bounds of [-130.0, 30.0, -120.0, 40.0]. Shrinking bounds in raster crs to (-120.828936525537, 34.2068165368965, -120.0, 35.2231329166311).
    warn(

tests/test_main.py: 10 warnings
tests/test_output_models.py: 20 warnings
tests/test_runconfig_model.py: 10 warnings
tests/test_workflows.py: 250 warnings
  /home/ops/dist-s1/src/dist_s1/data_models/output_models.py:176: DeprecationWarning: Setting the shape on a NumPy array has been deprecated in NumPy 2.5.
  As an alternative, you can create a new view using np.reshape (with copy=False if needed).
    data1 = src1.read(1)

tests/test_main.py: 10 warnings
tests/test_output_models.py: 20 warnings
tests/test_runconfig_model.py: 10 warnings
tests/test_workflows.py: 250 warnings
  /home/ops/dist-s1/src/dist_s1/data_models/output_models.py:177: DeprecationWarning: Setting the shape on a NumPy array has been deprecated in NumPy 2.5.
  As an alternative, you can create a new view using np.reshape (with copy=False if needed).
    data2 = src2.read(1)

tests/test_main.py: 10 warnings
tests/test_output_models.py: 20 warnings
tests/test_runconfig_model.py: 10 warnings
tests/test_workflows.py: 250 warnings
  /home/ops/dist-s1/src/dist_s1/data_models/output_models.py:220: DeprecationWarning: Setting the shape on a NumPy array has been deprecated in NumPy 2.5.
  As an alternative, you can create a new view using np.reshape (with copy=False if needed).
    data1 = src1.read(1)

tests/test_main.py: 10 warnings
tests/test_output_models.py: 20 warnings
tests/test_runconfig_model.py: 10 warnings
tests/test_workflows.py: 250 warnings
  /home/ops/dist-s1/src/dist_s1/data_models/output_models.py:221: DeprecationWarning: Setting the shape on a NumPy array has been deprecated in NumPy 2.5.
  As an alternative, you can create a new view using np.reshape (with copy=False if needed).
    data2 = src2.read(1)

tests/test_main.py: 180 warnings
tests/test_workflows.py: 180 warnings
  /home/ops/dist-s1/src/dist_s1/data_models/output_models.py:563: DeprecationWarning: Setting the shape on a NumPy array has been deprecated in NumPy 2.5.
  As an alternative, you can create a new view using np.reshape (with copy=False if needed).
    X = src.read(1)

tests/test_output_models.py::test_product_directory_data_from_product_path
  /home/ops/dist-s1/src/dist_s1/data_models/output_models.py:461: UserWarning: Layer GEN-DIST-STATUS: valid areas do not match, 99.36% nodata mismatch
    warn(

tests/test_output_models.py::test_product_directory_data_from_product_path
  /home/ops/dist-s1/src/dist_s1/data_models/output_models.py:468: UserWarning: Layer GEN-DIST-STATUS: values do not match, max diff 2.550000e+02 > tolerance 0.000000e+00, 99.10% valid pixels mismatched
    warn(

tests/test_water_mask.py::test_antimeridian_water_mask
  /home/ops/dist-s1/tests/test_water_mask.py:80: DeprecationWarning: Setting the shape on a NumPy array has been deprecated in NumPy 2.5.
  As an alternative, you can create a new view using np.reshape (with copy=False if needed).
    water_mask = src.read(1)

-- Docs: https://docs.pytest.org/en/stable/how-to/capture-warnings.html
=========================== short test summary info ============================
FAILED tests/test_output_models.py::test_from_product_path_s3 - ValueError: S...
=========== 1 failed, 58 passed, 2327 warnings in 223.81s (0:03:43) ============
````

The current test failure seems to be unreleated to SDS SAS execution and can be ignored.
