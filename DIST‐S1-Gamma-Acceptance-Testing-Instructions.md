This page contains instructions for performing Acceptance Testing for the DIST-S1 Gamma delivery from the OPERA-ADT team. These instructions pertain to the latest version of the Gamma release, currently SAS **v0.0.10**. These instructions assume the user has Docker installed on their local machine.

# Acquiring the DIST-S1 Gamma Docker Image

## For testing delivered images

The image is currently hosted on JPL FN-Artifactory, which requires JPL VPN access and JPL credentials. You may also need to be added to the gov.nasa.jpl.opera.adt organization.

Once you have access, the container tarball delivery is available under
`general/gov/nasa/jpl/opera/adt/dist_s1/r3/gamma/dockerimg_dist-s1_gamma_0.0.10.tar.zip` and sample data is available under `general/gov/nasa/jpl/opera/adt/dist_s1/r3/gamma/test_data.zip`

**NOTE**: Current delivery's tarball size is very large (>5.9 GiB), so consider downloading to `/data/tmp/`

Test inputs/golden dataset are bundled with the image.

### Loading the image into Docker

The first step in running the DIST-S1 image is to load it into Docker via the following command:

    unzip dockerimg_dist-s1_gamma_0.0.10.tar.zip
    rm dockerimg_dist-s1_gamma_0.0.10.tar.zip
    docker load -i dockerimg_dist-s1_gamma_0.0.10.tar

This should add the Docker image to your local repository with the name `opera/dist-s1` and the tag `gamma_0.0.10`. 

    tag="gamma_0.0.10"

## For testing iterated images

When errors are found, ADT will push test images to GHCR that we can then quickly evaluate for them to make a new delivery

    docker pull ghcr.io/opera-adt/dist-s1:test
    docker tag ghcr.io/opera-adt/dist-s1:test opera/dist-s1:test
    docker rmi ghcr.io/opera-adt/dist-s1:test
    tag="test"

# Preparing the test data

First we must extract the provided test data:

    unzip test_data.zip

* Create the output directory and ensure it is writable:

    `mkdir -p <DIST_S1_DIR>/output_dir`
    chmod ga+w <DIST_S1_DIR>/output_dir 

* Create the runconfig directory:

    `mkdir -p <DIST_S1_DIR>/runconfig_dir`

* Create the scratch directory and ensure it is writable:

    `mkdir -p <DIST_S1_DIR>/scratch_dir`
    chmod ga+w <DIST_S1_DIR>/scratch_dir

Move the golden dataset runconfig to the runconfig directory:

    mv <DIST_S1_DIR>/test_data/cropped/sample_runconfig_10SGD_cropped.yml <DIST_S1_DIR>/runconfig_dir/runconfig.yaml

You will then need to edit `<DIST_S1_DIR>/runconfig_dir/run_config.yml`
- For all input paths (`pre_rtc_copol`, `pre_rtc_crosspol`, `post_rtc_copol`, and `post_rtc_crosspol`), replace `test_data/cropped/` with `/home/ops/input_dir/` (vim command: `:%s/test_data\/cropped\//\/home\/ops\/input_dir\//g`)
- Replace `dst_dir` path with `/home/ops/scratch_dir`
- Replace `product_dst_dir` path with `/home/ops/output_dir`
- Add the following key/value pairs into the runconfig:
  - `runconfig.device`: `cpu`
  - `runconfig.n_workers_for_despeckling`: `4`
  - `runconfig.confirmation_strategy`: `use_prev_product`

# Executing the DIST-S1 container on the sample test data

Change directory into the `<DIST_S1_DIR>` directory.  

    cd <DIST_S1_DIR>/

We're now ready to execute the DIST-S1 Gamma delivery. Run the following the command to kick off execution with the test assets and copy the output products to the mounted `output_dir` volume:

**NOTE**: Docker requires absolute paths for volume arguments, so assuming you are running from within `<DIST_S1_DIR>`, the `$(pwd)` command can be utilized as a shortcut.

    docker run --rm -i --tty -u $(id -u):$(id -g) \
      -v $(pwd)/test_data/cropped:/home/ops/input_dir \
      -v $(pwd)/runconfig_dir:/home/ops/runconfig_dir \
      -v $(pwd)/output_dir:/home/ops/output_dir \
      -v $(pwd)/scratch_dir:/home/ops/scratch_dir \
      -e DISABLE_PANDERA_IMPORT_WARNING=True \
      --entrypoint /opt/miniforge/envs/dist-s1-env/bin/dist-s1 \
      opera/dist-s1:$tag run_sas --runconfig_yml_path /home/ops/runconfig_dir/runconfig.yaml

You should see many progress bars filling your screen before the container exits.

**NOTE** There is an issue with the current delivery that causes the SAS execution to fail. This can be worked around by setting `runconfig.optimize: false` in the runconfig YAML file. Given how optimization was one of the major features of this delivery, I would suggest seeking a remedy before proceeding with integration.

An output product of ten GeoTIFFs and one PNG browse image should be created in the `output_dir`:

```
$ tree output_dir/
output_dir/
└── OPERA_L3_DIST-ALERT-S1_T10SGD_20250102T015857Z_20250602T145803Z_S1_30_v0.1
    ├── OPERA_L3_DIST-ALERT-S1_T10SGD_20250102T015857Z_20250602T145803Z_S1_30_v0.1_GEN-DIST-CONF.tif
    ├── OPERA_L3_DIST-ALERT-S1_T10SGD_20250102T015857Z_20250602T145803Z_S1_30_v0.1_GEN-DIST-COUNT.tif
    ├── OPERA_L3_DIST-ALERT-S1_T10SGD_20250102T015857Z_20250602T145803Z_S1_30_v0.1_GEN-DIST-DATE.tif
    ├── OPERA_L3_DIST-ALERT-S1_T10SGD_20250102T015857Z_20250602T145803Z_S1_30_v0.1_GEN-DIST-DUR.tif
    ├── OPERA_L3_DIST-ALERT-S1_T10SGD_20250102T015857Z_20250602T145803Z_S1_30_v0.1_GEN-DIST-LAST-DATE.tif
    ├── OPERA_L3_DIST-ALERT-S1_T10SGD_20250102T015857Z_20250602T145803Z_S1_30_v0.1_GEN-DIST-PERC.tif
    ├── OPERA_L3_DIST-ALERT-S1_T10SGD_20250102T015857Z_20250602T145803Z_S1_30_v0.1_GEN-DIST-STATUS-ACQ.tif
    ├── OPERA_L3_DIST-ALERT-S1_T10SGD_20250102T015857Z_20250602T145803Z_S1_30_v0.1_GEN-DIST-STATUS.tif
    ├── OPERA_L3_DIST-ALERT-S1_T10SGD_20250102T015857Z_20250602T145803Z_S1_30_v0.1_GEN-METRIC-MAX.tif
    ├── OPERA_L3_DIST-ALERT-S1_T10SGD_20250102T015857Z_20250602T145803Z_S1_30_v0.1_GEN-METRIC.tif
    └── OPERA_L3_DIST-ALERT-S1_T10SGD_20250102T015857Z_20250602T145803Z_S1_30_v0.1.png
```

**NOTE**: The `20250602T145803Z` portion of this sample product name is the production time, and will be different for each execution of the `dist-s1` container. All other portions of the file name should match.

# WORK IN PROGRESS BELOW THIS POINT


For this Acceptance Test, ensure the same set of expected files has been created on the local machine.

# Comparing SAS output to golden dataset

First get the output and golden product names (for ease)

    GOLDEN_PRODUCT=$(find test_data/golden_datasets/10SGD/ -maxdepth 1 -mindepth 1 -type d -name 'OPERA_L3_DIST-ALERT-S1_*' | rev | cut -d / -f 1 | rev | head -1)
    OUTPUT_PRODUCT=$(find output_dir/ -maxdepth 1 -mindepth 1 -type d -name 'OPERA_L3_DIST-ALERT-S1_*' | rev | cut -d / -f 1 | rev | head -1)

The comparison between DIST-S1 products is provided in the SAS Python module. Mount the products into a new, interactive container started to a python interpreter in the DIST conda environment.

    docker run --rm -i --tty --entrypoint /opt/miniforge/envs/dist-s1-env/bin/python \
      -v $(pwd)/test_data/golden_datasets/10SGD:/home/ops/golden_product \
      -v $(pwd)/output_dir:/home/ops/test_product \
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

````
$ docker run --rm -i --tty --entrypoint /opt/miniforge/envs/dist-s1-env/bin/python \
>       -v $(pwd)/test_data/golden_datasets/10SGD:/home/ops/golden_product \
>       -v $(pwd)/output_dir:/home/ops/test_product \
>       -e OUTPUT_PRODUCT=$OUTPUT_PRODUCT -e GOLDEN_PRODUCT=$GOLDEN_PRODUCT \
>       opera/dist-s1:$tag
Python 3.13.3 | packaged by conda-forge | (main, Apr 14 2025, 20:44:03) [GCC 13.3.0] on linux
Type "help", "copyright", "credits" or "license" for more information.
>>>
>>> import os
... from dist_s1.data_models.output_models import ProductDirectoryData
...
... golden_product_name = os.environ['GOLDEN_PRODUCT']
... test_product_name = os.environ['OUTPUT_PRODUCT']
...
... golden_product = ProductDirectoryData.from_product_path(f'/home/ops/golden_product/{golden_product_name}')
... test_product = ProductDirectoryData.from_product_path(f'/home/ops/test_product/{test_product_name}')
...
/opt/miniforge/envs/dist-s1-env/lib/python3.13/site-packages/pandera/_pandas_deprecated.py:146: FutureWarning: Importing pandas-specific classes and functions from the
top-level pandera module will be **removed in a future version of pandera**.
If you're using pandera to validate pandas objects, we highly recommend updating
your import:

```
# old import
import pandera as pa

# new import
import pandera.pandas as pa
```

If you're using pandera to validate objects from other compatible libraries
like pyspark or polars, see the supported libraries section of the documentation
for more information on how to import pandera:

https://pandera.readthedocs.io/en/stable/supported_libraries.html

To disable this warning, set the environment variable:

```
export DISABLE_PANDERA_IMPORT_WARNING=True
```

  warnings.warn(_future_warning, FutureWarning)
>>>
>>>
>>> if golden_product == test_product:
...     print('Products match')
... else:
...     print('Products do not match')
...
Products match
>>>
>>>
````

# Executing the unit test suite within the DIST-S1 container

To ensure the `dist-s1` container is executing as expected, we can also run its built-in Python unit test suite from within the container:

    docker run --rm --entrypoint '/bin/bash' opera/dist-s1:$tag -c -l 'cd dist-s1 && pytest tests'

For this Acceptance Test, we're currently seeing 6 failures in critical test cases, but this seems to be traced to a) the aforementioned optimization issue or b) the test expecting Earthdata Login credentials. This will be referred to ADT.

Below is the current test output: 

````
$ docker run --rm --entrypoint '/bin/bash' opera/dist-s1:$tag -c -l 'cd dist-s1 && pytest tests'
============================= test session starts ==============================
platform linux -- Python 3.13.3, pytest-8.3.5, pluggy-1.6.0
rootdir: /home/ops/dist-s1
configfile: pyproject.toml
plugins: anyio-4.9.0, cov-6.1.1, mock-3.14.1, typeguard-4.4.2
collected 36 items

tests/test_credentials.py ...                                            [  8%]
tests/test_main.py FFF                                                   [ 16%]
tests/test_output_models.py .                                            [ 19%]
tests/test_package.py .                                                  [ 22%]
tests/test_proc.py ..........                                            [ 50%]
tests/test_runconfig_model.py .                                          [ 52%]
tests/test_water_mask.py ....                                            [ 63%]
tests/test_workflows.py .F.........FF                                    [100%]

=================================== FAILURES ===================================
____________________________ test_dist_s1_sas_main _____________________________
multiprocessing.pool.RemoteTraceback:
"""
Traceback (most recent call last):
  File "/opt/miniforge/envs/dist-s1-env/lib/python3.13/multiprocessing/pool.py", line 125, in worker
    result = (True, func(*args, **kwds))
                    ~~~~^^^^^^^^^^^^^^^
  File "/opt/miniforge/envs/dist-s1-env/lib/python3.13/site-packages/dist_s1/workflows.py", line 201, in _process_normal_params
    return compute_normal_params_per_burst_and_serialize(
        path_data['copol_paths_pre'],
    ...<12 lines>...
        optimize=optimize,
    )
  File "/opt/miniforge/envs/dist-s1-env/lib/python3.13/site-packages/dist_s1/processing.py", line 81, in compute_normal_params_per_burst_and_serialize
    model = load_transformer_model(device=device, optimize=optimize, batch_size=batch_size)
  File "/opt/miniforge/envs/dist-s1-env/lib/python3.13/site-packages/distmetrics/transformer.py", line 286, in load_transformer_model
    transformer = torch.compile(transformer, mode='max-autotune-no-cudagraphs', dynamic=False)
  File "/opt/miniforge/envs/dist-s1-env/lib/python3.13/site-packages/torch/__init__.py", line 2416, in compile
    raise RuntimeError("Dynamo is not supported on Python 3.13+")
RuntimeError: Dynamo is not supported on Python 3.13+
"""

The above exception was the direct cause of the following exception:

cli_runner = <click.testing.CliRunner object at 0x7f0d7bacbb60>
test_dir = PosixPath('/home/ops/dist-s1/tests')
change_local_dir = <function change_local_dir.<locals>._change_dir at 0x7f0d7b96a840>
cropped_10SGD_dataset_runconfig = PosixPath('/home/ops/dist-s1/tests/test_data/cropped/sample_runconfig_10SGD_cropped.yml')
test_opera_golden_dummy_dataset = PosixPath('/home/ops/dist-s1/tests/test_data/golden_datasets/10SGD/OPERA_L3_DIST-ALERT-S1_T10SGD_20250102T015857Z_20250304T163015Z_S1_30_v0.1')

    def test_dist_s1_sas_main(
        cli_runner: CliRunner,
        test_dir: Path,
        change_local_dir: Callable[[Path], None],
        cropped_10SGD_dataset_runconfig: Path,
        test_opera_golden_dummy_dataset: Path,
    ) -> None:
        """Test the dist-s1 sas main function.

        This is identical to running from the test_directory:

        `dist-s1 run_sas --runconfig_yml_path test_data/cropped/sample_runconfig_10SGD_cropped.yml`

        And comparing the output product directory to the golden dummy dataset.

        Note: the hardest part is serializing the runconfig to yml and then correctly finding the generated product.
        This is because the product paths from the in-memory runconfig object are different from the ones created via yml.
        This is because the product paths have the *processing time* in them, and that is different depending on when the
        runconfig object is created.
        """
        # Store original working directory
        change_local_dir(test_dir)
        tmp_dir = test_dir / 'tmp'
        tmp_dir.mkdir(parents=True, exist_ok=True)

        product_data_golden = ProductDirectoryData.from_product_path(test_opera_golden_dummy_dataset)

        # Load and modify runconfig - not the paths are relative to the test_dir
        runconfig_data = RunConfigData.from_yaml(cropped_10SGD_dataset_runconfig)
        # Memory strategy was set to high to create the golden dataset
        runconfig_data.memory_strategy = 'high'
        # Force CPU device
        runconfig_data.device = 'cpu'
        # Limit workers for CI environment
        runconfig_data.n_workers_for_despeckling = 4
        # Use confirmation_strategy = use_prev_product for now while better tests added
        runconfig_data.confirmation_strategy = 'use_prev_product'
        # We have a different product_dst_dir than the dst_dir called `tmp2`
        product_dst_dir = (test_dir / 'tmp2').resolve()
        runconfig_data.product_dst_dir = str(product_dst_dir)

        tmp_runconfig_yml_path = tmp_dir / 'runconfig.yml'
        runconfig_data.to_yaml(tmp_runconfig_yml_path)

        # Run the command
>       result = cli_runner.invoke(
            dist_s1,
            ['run_sas', '--runconfig_yml_path', str(tmp_runconfig_yml_path)],
            catch_exceptions=False,  # Let exceptions propagate for better debugging
        )

/home/ops/dist-s1/tests/test_main.py:60:
_ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _
/opt/miniforge/envs/dist-s1-env/lib/python3.13/site-packages/click/testing.py:494: in invoke
    return_value = cli.main(args=args or (), prog_name=prog_name, **extra)
/opt/miniforge/envs/dist-s1-env/lib/python3.13/site-packages/click/core.py:1363: in main
    rv = self.invoke(ctx)
/opt/miniforge/envs/dist-s1-env/lib/python3.13/site-packages/click/core.py:1830: in invoke
    return _process_result(sub_ctx.command.invoke(sub_ctx))
/opt/miniforge/envs/dist-s1-env/lib/python3.13/site-packages/click/core.py:1226: in invoke
    return ctx.invoke(self.callback, **ctx.params)
/opt/miniforge/envs/dist-s1-env/lib/python3.13/site-packages/click/core.py:794: in invoke
    return callback(*args, **kwargs)
/opt/miniforge/envs/dist-s1-env/lib/python3.13/site-packages/dist_s1/__main__.py:327: in run_sas
    run_dist_s1_sas_workflow(run_config)
/opt/miniforge/envs/dist-s1-env/lib/python3.13/site-packages/dist_s1/workflows.py:523: in run_dist_s1_sas_workflow
    _ = run_dist_s1_processing_workflow(run_config)
/opt/miniforge/envs/dist-s1-env/lib/python3.13/site-packages/dist_s1/workflows.py:420: in run_dist_s1_processing_workflow
    run_normal_param_estimation_workflow(run_config)
/opt/miniforge/envs/dist-s1-env/lib/python3.13/site-packages/dist_s1/workflows.py:284: in run_normal_param_estimation_workflow
    list(
/opt/miniforge/envs/dist-s1-env/lib/python3.13/site-packages/tqdm/std.py:1181: in __iter__
    for obj in iterable:
_ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _

self = <multiprocessing.pool.IMapIterator object at 0x7f0d7b852cf0>
timeout = None

    def next(self, timeout=None):
        with self._cond:
            try:
                item = self._items.popleft()
            except IndexError:
                if self._index == self._length:
                    self._pool = None
                    raise StopIteration from None
                self._cond.wait(timeout)
                try:
                    item = self._items.popleft()
                except IndexError:
                    if self._index == self._length:
                        self._pool = None
                        raise StopIteration from None
                    raise TimeoutError from None

        success, value = item
        if success:
            return value
>       raise value
E       RuntimeError: Dynamo is not supported on Python 3.13+

/opt/miniforge/envs/dist-s1-env/lib/python3.13/multiprocessing/pool.py:873: RuntimeError
----------------------------- Captured stderr call -----------------------------
/opt/miniforge/envs/dist-s1-env/lib/python3.13/site-packages/pandera/_pandas_deprecated.py:146: FutureWarning: Importing pandas-specific classes and functions from the
top-level pandera module will be **removed in a future version of pandera**.
If you're using pandera to validate pandas objects, we highly recommend updating
your import:

```
# old import
import pandera as pa

# new import
import pandera.pandas as pa
```

If you're using pandera to validate objects from other compatible libraries
like pyspark or polars, see the supported libraries section of the documentation
for more information on how to import pandera:

https://pandera.readthedocs.io/en/stable/supported_libraries.html

To disable this warning, set the environment variable:

```
export DISABLE_PANDERA_IMPORT_WARNING=True
```

  warnings.warn(_future_warning, FutureWarning)
/opt/miniforge/envs/dist-s1-env/lib/python3.13/site-packages/pandera/_pandas_deprecated.py:146: FutureWarning: Importing pandas-specific classes and functions from the
top-level pandera module will be **removed in a future version of pandera**.
If you're using pandera to validate pandas objects, we highly recommend updating
your import:

```
# old import
import pandera as pa

# new import
import pandera.pandas as pa
```

If you're using pandera to validate objects from other compatible libraries
like pyspark or polars, see the supported libraries section of the documentation
for more information on how to import pandera:

https://pandera.readthedocs.io/en/stable/supported_libraries.html

To disable this warning, set the environment variable:

```
export DISABLE_PANDERA_IMPORT_WARNING=True
```

  warnings.warn(_future_warning, FutureWarning)
/opt/miniforge/envs/dist-s1-env/lib/python3.13/site-packages/pandera/_pandas_deprecated.py:146: FutureWarning: Importing pandas-specific classes and functions from the
top-level pandera module will be **removed in a future version of pandera**.
If you're using pandera to validate pandas objects, we highly recommend updating
your import:

```
# old import
import pandera as pa

# new import
import pandera.pandas as pa
```

If you're using pandera to validate objects from other compatible libraries
like pyspark or polars, see the supported libraries section of the documentation
for more information on how to import pandera:

https://pandera.readthedocs.io/en/stable/supported_libraries.html

To disable this warning, set the environment variable:

```
export DISABLE_PANDERA_IMPORT_WARNING=True
```

  warnings.warn(_future_warning, FutureWarning)
/opt/miniforge/envs/dist-s1-env/lib/python3.13/site-packages/pandera/_pandas_deprecated.py:146: FutureWarning: Importing pandas-specific classes and functions from the
top-level pandera module will be **removed in a future version of pandera**.
If you're using pandera to validate pandas objects, we highly recommend updating
your import:

```
# old import
import pandera as pa

# new import
import pandera.pandas as pa
```

If you're using pandera to validate objects from other compatible libraries
like pyspark or polars, see the supported libraries section of the documentation
for more information on how to import pandera:

https://pandera.readthedocs.io/en/stable/supported_libraries.html

To disable this warning, set the environment variable:

```
export DISABLE_PANDERA_IMPORT_WARNING=True
```

  warnings.warn(_future_warning, FutureWarning)
/opt/miniforge/envs/dist-s1-env/lib/python3.13/site-packages/pandera/_pandas_deprecated.py:146: FutureWarning: Importing pandas-specific classes and functions from the
top-level pandera module will be **removed in a future version of pandera**.
If you're using pandera to validate pandas objects, we highly recommend updating
your import:

```
# old import
import pandera as pa

# new import
import pandera.pandas as pa
```

If you're using pandera to validate objects from other compatible libraries
like pyspark or polars, see the supported libraries section of the documentation
for more information on how to import pandera:

https://pandera.readthedocs.io/en/stable/supported_libraries.html

To disable this warning, set the environment variable:

```
export DISABLE_PANDERA_IMPORT_WARNING=True
```

  warnings.warn(_future_warning, FutureWarning)
/opt/miniforge/envs/dist-s1-env/lib/python3.13/site-packages/pandera/_pandas_deprecated.py:146: FutureWarning: Importing pandas-specific classes and functions from the
top-level pandera module will be **removed in a future version of pandera**.
If you're using pandera to validate pandas objects, we highly recommend updating
your import:

```
# old import
import pandera as pa

# new import
import pandera.pandas as pa
```

If you're using pandera to validate objects from other compatible libraries
like pyspark or polars, see the supported libraries section of the documentation
for more information on how to import pandera:

https://pandera.readthedocs.io/en/stable/supported_libraries.html

To disable this warning, set the environment variable:

```
export DISABLE_PANDERA_IMPORT_WARNING=True
```

  warnings.warn(_future_warning, FutureWarning)
/opt/miniforge/envs/dist-s1-env/lib/python3.13/site-packages/pandera/_pandas_deprecated.py:146: FutureWarning: Importing pandas-specific classes and functions from the
top-level pandera module will be **removed in a future version of pandera**.
If you're using pandera to validate pandas objects, we highly recommend updating
your import:

```
# old import
import pandera as pa

# new import
import pandera.pandas as pa
```

If you're using pandera to validate objects from other compatible libraries
like pyspark or polars, see the supported libraries section of the documentation
for more information on how to import pandera:

https://pandera.readthedocs.io/en/stable/supported_libraries.html

To disable this warning, set the environment variable:

```
export DISABLE_PANDERA_IMPORT_WARNING=True
```

  warnings.warn(_future_warning, FutureWarning)
/opt/miniforge/envs/dist-s1-env/lib/python3.13/site-packages/pandera/_pandas_deprecated.py:146: FutureWarning: Importing pandas-specific classes and functions from the
top-level pandera module will be **removed in a future version of pandera**.
If you're using pandera to validate pandas objects, we highly recommend updating
your import:

```
# old import
import pandera as pa

# new import
import pandera.pandas as pa
```

If you're using pandera to validate objects from other compatible libraries
like pyspark or polars, see the supported libraries section of the documentation
for more information on how to import pandera:

https://pandera.readthedocs.io/en/stable/supported_libraries.html

To disable this warning, set the environment variable:

```
export DISABLE_PANDERA_IMPORT_WARNING=True
```

  warnings.warn(_future_warning, FutureWarning)
______________________ test_dist_s1_main_interface[best] _______________________

cli_runner = <click.testing.CliRunner object at 0x7f0d7ba0bb10>
test_dir = PosixPath('/home/ops/dist-s1/tests')
test_data_dir = PosixPath('/home/ops/dist-s1/tests/test_data')
change_local_dir = <function change_local_dir.<locals>._change_dir at 0x7f0d783bfd80>
mocker = <pytest_mock.plugin.MockerFixture object at 0x7f0d7b850c20>
device = 'best'

    @pytest.mark.parametrize('device', ['best', 'cpu'])
    def test_dist_s1_main_interface(
        cli_runner: CliRunner,
        test_dir: Path,
        test_data_dir: Path,
        change_local_dir: Callable[[Path], None],
        mocker: MockerFixture,
        device: str,
    ) -> None:
        """Tests the main dist-s1 CLI interface (not the outputs)."""
        # Store original working directory
        change_local_dir(test_dir)
        tmp_dir = test_dir / 'tmp'
        tmp_dir.mkdir(parents=True, exist_ok=True)

        df_product = gpd.read_parquet(test_data_dir / 'cropped' / '10SGD__137__2024-09-04_dist_s1_inputs.parquet')
        config = RunConfigData.from_product_df(df_product, dst_dir=tmp_dir, apply_water_mask=False)

        mocker.patch('dist_s1.localize_rtc_s1.enumerate_one_dist_s1_product', return_value=df_product)
        mocker.patch('dist_s1.localize_rtc_s1.localize_rtc_s1_ts', return_value=df_product)
        mocker.patch('dist_s1.workflows.run_dist_s1_sas_workflow', return_value=config)

        # Run the command
        result = cli_runner.invoke(
            dist_s1,
            [
                'run',
                '--mgrs_tile_id',
                '10SGD',
                '--post_date',
                '2025-01-02',
                '--track_number',
                '137',
                '--dst_dir',
                str(tmp_dir),
                '--apply_water_mask',
                'false',
                '--memory_strategy',
                'high',
                '--moderate_confidence_threshold',
                '3.5',
                '--high_confidence_threshold',
                '5.5',
                '--n_lookbacks',
                '3',
                '--product_dst_dir',
                str(tmp_dir),
                '--device',
                device,
            ],
        )
>       assert result.exit_code == 0
E       AssertionError: assert 1 == 0
E        +  where 1 = <Result ValueError('Please provide valid Earthdata login credentials via /home/ops/.netrc, username and password options, or the EARTHDATA_USERNAME and EARTHDATA_PASSWORD environment variables.')>.exit_code

/home/ops/dist-s1/tests/test_main.py:135: AssertionError
_______________________ test_dist_s1_main_interface[cpu] _______________________

cli_runner = <click.testing.CliRunner object at 0x7f0d7ba0b390>
test_dir = PosixPath('/home/ops/dist-s1/tests')
test_data_dir = PosixPath('/home/ops/dist-s1/tests/test_data')
change_local_dir = <function change_local_dir.<locals>._change_dir at 0x7f0d784d7920>
mocker = <pytest_mock.plugin.MockerFixture object at 0x7f0d7859d450>
device = 'cpu'

    @pytest.mark.parametrize('device', ['best', 'cpu'])
    def test_dist_s1_main_interface(
        cli_runner: CliRunner,
        test_dir: Path,
        test_data_dir: Path,
        change_local_dir: Callable[[Path], None],
        mocker: MockerFixture,
        device: str,
    ) -> None:
        """Tests the main dist-s1 CLI interface (not the outputs)."""
        # Store original working directory
        change_local_dir(test_dir)
        tmp_dir = test_dir / 'tmp'
        tmp_dir.mkdir(parents=True, exist_ok=True)

        df_product = gpd.read_parquet(test_data_dir / 'cropped' / '10SGD__137__2024-09-04_dist_s1_inputs.parquet')
        config = RunConfigData.from_product_df(df_product, dst_dir=tmp_dir, apply_water_mask=False)

        mocker.patch('dist_s1.localize_rtc_s1.enumerate_one_dist_s1_product', return_value=df_product)
        mocker.patch('dist_s1.localize_rtc_s1.localize_rtc_s1_ts', return_value=df_product)
        mocker.patch('dist_s1.workflows.run_dist_s1_sas_workflow', return_value=config)

        # Run the command
        result = cli_runner.invoke(
            dist_s1,
            [
                'run',
                '--mgrs_tile_id',
                '10SGD',
                '--post_date',
                '2025-01-02',
                '--track_number',
                '137',
                '--dst_dir',
                str(tmp_dir),
                '--apply_water_mask',
                'false',
                '--memory_strategy',
                'high',
                '--moderate_confidence_threshold',
                '3.5',
                '--high_confidence_threshold',
                '5.5',
                '--n_lookbacks',
                '3',
                '--product_dst_dir',
                str(tmp_dir),
                '--device',
                device,
            ],
        )
>       assert result.exit_code == 0
E       AssertionError: assert 1 == 0
E        +  where 1 = <Result ValueError('Please provide valid Earthdata login credentials via /home/ops/.netrc, username and password options, or the EARTHDATA_USERNAME and EARTHDATA_PASSWORD environment variables.')>.exit_code

/home/ops/dist-s1/tests/test_main.py:135: AssertionError
_________________________ test_normal_params_workflow __________________________
multiprocessing.pool.RemoteTraceback:
"""
Traceback (most recent call last):
  File "/opt/miniforge/envs/dist-s1-env/lib/python3.13/multiprocessing/pool.py", line 125, in worker
    result = (True, func(*args, **kwds))
                    ~~~~^^^^^^^^^^^^^^^
  File "/opt/miniforge/envs/dist-s1-env/lib/python3.13/site-packages/dist_s1/workflows.py", line 201, in _process_normal_params
    return compute_normal_params_per_burst_and_serialize(
        path_data['copol_paths_pre'],
    ...<12 lines>...
        optimize=optimize,
    )
  File "/opt/miniforge/envs/dist-s1-env/lib/python3.13/site-packages/dist_s1/processing.py", line 81, in compute_normal_params_per_burst_and_serialize
    model = load_transformer_model(device=device, optimize=optimize, batch_size=batch_size)
  File "/opt/miniforge/envs/dist-s1-env/lib/python3.13/site-packages/distmetrics/transformer.py", line 286, in load_transformer_model
    transformer = torch.compile(transformer, mode='max-autotune-no-cudagraphs', dynamic=False)
  File "/opt/miniforge/envs/dist-s1-env/lib/python3.13/site-packages/torch/__init__.py", line 2416, in compile
    raise RuntimeError("Dynamo is not supported on Python 3.13+")
RuntimeError: Dynamo is not supported on Python 3.13+
"""

The above exception was the direct cause of the following exception:

test_dir = PosixPath('/home/ops/dist-s1/tests')
test_data_dir = PosixPath('/home/ops/dist-s1/tests/test_data')
change_local_dir = <function change_local_dir.<locals>._change_dir at 0x7f0d782580e0>

    def test_normal_params_workflow(test_dir: Path, test_data_dir: Path, change_local_dir: Callable) -> None:
        change_local_dir(test_dir)

        tmp_dir = test_dir / 'tmp'
        tmp_dir.mkdir(parents=True, exist_ok=True)

        src_tv_dir = test_data_dir / '10SGD_cropped_dst' / 'tv_despeckle'

        dst_tv_dir = tmp_dir / 'tv_despeckle'

        if Path(dst_tv_dir).exists():
            shutil.rmtree(dst_tv_dir)
        shutil.copytree(src_tv_dir, dst_tv_dir)

        df_product = gpd.read_parquet(test_data_dir / 'cropped' / '10SGD__137__2024-09-04_dist_s1_inputs.parquet')
        config = RunConfigData.from_product_df(df_product, dst_dir=tmp_dir, apply_water_mask=False)

>       run_normal_param_estimation_workflow(config)

/home/ops/dist-s1/tests/test_workflows.py:72:
_ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _
/opt/miniforge/envs/dist-s1-env/lib/python3.13/site-packages/dist_s1/workflows.py:284: in run_normal_param_estimation_workflow
    list(
/opt/miniforge/envs/dist-s1-env/lib/python3.13/site-packages/tqdm/std.py:1181: in __iter__
    for obj in iterable:
_ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _

self = <multiprocessing.pool.IMapIterator object at 0x7f0d7ba0b390>
timeout = None

    def next(self, timeout=None):
        with self._cond:
            try:
                item = self._items.popleft()
            except IndexError:
                if self._index == self._length:
                    self._pool = None
                    raise StopIteration from None
                self._cond.wait(timeout)
                try:
                    item = self._items.popleft()
                except IndexError:
                    if self._index == self._length:
                        self._pool = None
                        raise StopIteration from None
                    raise TimeoutError from None

        success, value = item
        if success:
            return value
>       raise value
E       RuntimeError: Dynamo is not supported on Python 3.13+

/opt/miniforge/envs/dist-s1-env/lib/python3.13/multiprocessing/pool.py:873: RuntimeError
----------------------------- Captured stderr call -----------------------------
Normal param estimation for burst/lookback pairs:   0%|          | 0/15 [00:00<?, ?it/s]/opt/miniforge/envs/dist-s1-env/lib/python3.13/site-packages/pandera/_pandas_deprecated.py:146: FutureWarning: Importing pandas-specific classes and functions from the
top-level pandera module will be **removed in a future version of pandera**.
If you're using pandera to validate pandas objects, we highly recommend updating
your import:

```
# old import
import pandera as pa

# new import
import pandera.pandas as pa
```

If you're using pandera to validate objects from other compatible libraries
like pyspark or polars, see the supported libraries section of the documentation
for more information on how to import pandera:

https://pandera.readthedocs.io/en/stable/supported_libraries.html

To disable this warning, set the environment variable:

```
export DISABLE_PANDERA_IMPORT_WARNING=True
```

  warnings.warn(_future_warning, FutureWarning)
/opt/miniforge/envs/dist-s1-env/lib/python3.13/site-packages/pandera/_pandas_deprecated.py:146: FutureWarning: Importing pandas-specific classes and functions from the
top-level pandera module will be **removed in a future version of pandera**.
If you're using pandera to validate pandas objects, we highly recommend updating
your import:

```
# old import
import pandera as pa

# new import
import pandera.pandas as pa
```

If you're using pandera to validate objects from other compatible libraries
like pyspark or polars, see the supported libraries section of the documentation
for more information on how to import pandera:

https://pandera.readthedocs.io/en/stable/supported_libraries.html

To disable this warning, set the environment variable:

```
export DISABLE_PANDERA_IMPORT_WARNING=True
```

  warnings.warn(_future_warning, FutureWarning)
/opt/miniforge/envs/dist-s1-env/lib/python3.13/site-packages/pandera/_pandas_deprecated.py:146: FutureWarning: Importing pandas-specific classes and functions from the
top-level pandera module will be **removed in a future version of pandera**.
If you're using pandera to validate pandas objects, we highly recommend updating
your import:

```
# old import
import pandera as pa

# new import
import pandera.pandas as pa
```

If you're using pandera to validate objects from other compatible libraries
like pyspark or polars, see the supported libraries section of the documentation
for more information on how to import pandera:

https://pandera.readthedocs.io/en/stable/supported_libraries.html

To disable this warning, set the environment variable:

```
export DISABLE_PANDERA_IMPORT_WARNING=True
```

  warnings.warn(_future_warning, FutureWarning)
/opt/miniforge/envs/dist-s1-env/lib/python3.13/site-packages/pandera/_pandas_deprecated.py:146: FutureWarning: Importing pandas-specific classes and functions from the
top-level pandera module will be **removed in a future version of pandera**.
If you're using pandera to validate pandas objects, we highly recommend updating
your import:

```
# old import
import pandera as pa

# new import
import pandera.pandas as pa
```

If you're using pandera to validate objects from other compatible libraries
like pyspark or polars, see the supported libraries section of the documentation
for more information on how to import pandera:

https://pandera.readthedocs.io/en/stable/supported_libraries.html

To disable this warning, set the environment variable:

```
export DISABLE_PANDERA_IMPORT_WARNING=True
```

  warnings.warn(_future_warning, FutureWarning)
/opt/miniforge/envs/dist-s1-env/lib/python3.13/site-packages/pandera/_pandas_deprecated.py:146: FutureWarning: Importing pandas-specific classes and functions from the
top-level pandera module will be **removed in a future version of pandera**.
If you're using pandera to validate pandas objects, we highly recommend updating
your import:

```
# old import
import pandera as pa

# new import
import pandera.pandas as pa
```

If you're using pandera to validate objects from other compatible libraries
like pyspark or polars, see the supported libraries section of the documentation
for more information on how to import pandera:

https://pandera.readthedocs.io/en/stable/supported_libraries.html

To disable this warning, set the environment variable:

```
export DISABLE_PANDERA_IMPORT_WARNING=True
```

  warnings.warn(_future_warning, FutureWarning)
/opt/miniforge/envs/dist-s1-env/lib/python3.13/site-packages/pandera/_pandas_deprecated.py:146: FutureWarning: Importing pandas-specific classes and functions from the
top-level pandera module will be **removed in a future version of pandera**.
If you're using pandera to validate pandas objects, we highly recommend updating
your import:

```
# old import
import pandera as pa

# new import
import pandera.pandas as pa
```

If you're using pandera to validate objects from other compatible libraries
like pyspark or polars, see the supported libraries section of the documentation
for more information on how to import pandera:

https://pandera.readthedocs.io/en/stable/supported_libraries.html

To disable this warning, set the environment variable:

```
export DISABLE_PANDERA_IMPORT_WARNING=True
```

  warnings.warn(_future_warning, FutureWarning)
/opt/miniforge/envs/dist-s1-env/lib/python3.13/site-packages/pandera/_pandas_deprecated.py:146: FutureWarning: Importing pandas-specific classes and functions from the
top-level pandera module will be **removed in a future version of pandera**.
If you're using pandera to validate pandas objects, we highly recommend updating
your import:

```
# old import
import pandera as pa

# new import
import pandera.pandas as pa
```

If you're using pandera to validate objects from other compatible libraries
like pyspark or polars, see the supported libraries section of the documentation
for more information on how to import pandera:

https://pandera.readthedocs.io/en/stable/supported_libraries.html

To disable this warning, set the environment variable:

```
export DISABLE_PANDERA_IMPORT_WARNING=True
```

  warnings.warn(_future_warning, FutureWarning)
/opt/miniforge/envs/dist-s1-env/lib/python3.13/site-packages/pandera/_pandas_deprecated.py:146: FutureWarning: Importing pandas-specific classes and functions from the
top-level pandera module will be **removed in a future version of pandera**.
If you're using pandera to validate pandas objects, we highly recommend updating
your import:

```
# old import
import pandera as pa

# new import
import pandera.pandas as pa
```

If you're using pandera to validate objects from other compatible libraries
like pyspark or polars, see the supported libraries section of the documentation
for more information on how to import pandera:

https://pandera.readthedocs.io/en/stable/supported_libraries.html

To disable this warning, set the environment variable:

```
export DISABLE_PANDERA_IMPORT_WARNING=True
```

  warnings.warn(_future_warning, FutureWarning)
Normal param estimation for burst/lookback pairs:   0%|          | 0/15 [00:05<?, ?it/s]
__________________________ test_dist_s1_sas_workflow ___________________________
multiprocessing.pool.RemoteTraceback:
"""
Traceback (most recent call last):
  File "/opt/miniforge/envs/dist-s1-env/lib/python3.13/multiprocessing/pool.py", line 125, in worker
    result = (True, func(*args, **kwds))
                    ~~~~^^^^^^^^^^^^^^^
  File "/opt/miniforge/envs/dist-s1-env/lib/python3.13/site-packages/dist_s1/workflows.py", line 201, in _process_normal_params
    return compute_normal_params_per_burst_and_serialize(
        path_data['copol_paths_pre'],
    ...<12 lines>...
        optimize=optimize,
    )
  File "/opt/miniforge/envs/dist-s1-env/lib/python3.13/site-packages/dist_s1/processing.py", line 81, in compute_normal_params_per_burst_and_serialize
    model = load_transformer_model(device=device, optimize=optimize, batch_size=batch_size)
  File "/opt/miniforge/envs/dist-s1-env/lib/python3.13/site-packages/distmetrics/transformer.py", line 286, in load_transformer_model
    transformer = torch.compile(transformer, mode='max-autotune-no-cudagraphs', dynamic=False)
  File "/opt/miniforge/envs/dist-s1-env/lib/python3.13/site-packages/torch/__init__.py", line 2416, in compile
    raise RuntimeError("Dynamo is not supported on Python 3.13+")
RuntimeError: Dynamo is not supported on Python 3.13+
"""

The above exception was the direct cause of the following exception:

test_dir = PosixPath('/home/ops/dist-s1/tests')
test_data_dir = PosixPath('/home/ops/dist-s1/tests/test_data')
change_local_dir = <function change_local_dir.<locals>._change_dir at 0x7f0d7825a480>
test_opera_golden_dummy_dataset = PosixPath('/home/ops/dist-s1/tests/test_data/golden_datasets/10SGD/OPERA_L3_DIST-ALERT-S1_T10SGD_20250102T015857Z_20250304T163015Z_S1_30_v0.1')

    def test_dist_s1_sas_workflow(
        test_dir: Path, test_data_dir: Path, change_local_dir: Callable, test_opera_golden_dummy_dataset: Path
    ) -> None:
        # Ensure that validation is relative to the test directory
        change_local_dir(test_dir)
        tmp_dir = test_dir / 'tmp'
        tmp_dir.mkdir(parents=True, exist_ok=True)

        df_product = gpd.read_parquet(test_data_dir / 'cropped' / '10SGD__137__2024-09-04_dist_s1_inputs.parquet')
        assert tmp_dir.exists() and tmp_dir.is_dir()

        config = RunConfigData.from_product_df(
            df_product,
            dst_dir=tmp_dir,
            apply_water_mask=False,
            confirmation_strategy='use_prev_product',
        )

>       run_dist_s1_sas_workflow(config)

/home/ops/dist-s1/tests/test_workflows.py:164:
_ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _
/opt/miniforge/envs/dist-s1-env/lib/python3.13/site-packages/dist_s1/workflows.py:523: in run_dist_s1_sas_workflow
    _ = run_dist_s1_processing_workflow(run_config)
/opt/miniforge/envs/dist-s1-env/lib/python3.13/site-packages/dist_s1/workflows.py:420: in run_dist_s1_processing_workflow
    run_normal_param_estimation_workflow(run_config)
/opt/miniforge/envs/dist-s1-env/lib/python3.13/site-packages/dist_s1/workflows.py:284: in run_normal_param_estimation_workflow
    list(
/opt/miniforge/envs/dist-s1-env/lib/python3.13/site-packages/tqdm/std.py:1181: in __iter__
    for obj in iterable:
_ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _

self = <multiprocessing.pool.IMapIterator object at 0x7f0d7ba0b9d0>
timeout = None

    def next(self, timeout=None):
        with self._cond:
            try:
                item = self._items.popleft()
            except IndexError:
                if self._index == self._length:
                    self._pool = None
                    raise StopIteration from None
                self._cond.wait(timeout)
                try:
                    item = self._items.popleft()
                except IndexError:
                    if self._index == self._length:
                        self._pool = None
                        raise StopIteration from None
                    raise TimeoutError from None

        success, value = item
        if success:
            return value
>       raise value
E       RuntimeError: Dynamo is not supported on Python 3.13+

/opt/miniforge/envs/dist-s1-env/lib/python3.13/multiprocessing/pool.py:873: RuntimeError
----------------------------- Captured stderr call -----------------------------
Despeckling: 100%|██████████| 25/25 [00:04<00:00,  5.43it/s]
Despeckling: 100%|██████████| 25/25 [00:04<00:00,  5.36it/s]s/it]
Despeckling: 100%|██████████| 25/25 [00:04<00:00,  5.42it/s]s/it]
Despeckling: 100%|██████████| 25/25 [00:04<00:00,  5.40it/s]s/it]
Despeckling: 100%|██████████| 25/25 [00:04<00:00,  5.47it/s]s/it]
Despeckling: 100%|██████████| 25/25 [00:04<00:00,  5.47it/s]s/it]
Despeckling: 100%|██████████| 25/25 [00:04<00:00,  5.45it/s]s/it]
Despeckling: 100%|██████████| 25/25 [00:04<00:00,  5.55it/s]s/it]
Despeckling: 100%|██████████| 25/25 [00:04<00:00,  5.40it/s]s/it]
Despeckling: 100%|██████████| 25/25 [00:04<00:00,  5.44it/s]s/it]
Despeckling: 100%|██████████| 25/25 [00:04<00:00,  5.47it/s]1s/it]
Despeckling: 100%|██████████| 25/25 [00:04<00:00,  5.46it/s]1s/it]
Despeckling: 100%|██████████| 25/25 [00:04<00:00,  5.51it/s]1s/it]
Despeckling: 100%|██████████| 5/5 [00:04<00:00,  1.18it/s].80s/it]
Despeckling batch: 100%|██████████| 14/14 [01:20<00:00,  5.77s/it]
Normal param estimation for burst/lookback pairs:   0%|          | 0/15 [00:00<?, ?it/s]/opt/miniforge/envs/dist-s1-env/lib/python3.13/site-packages/pandera/_pandas_deprecated.py:146: FutureWarning: Importing pandas-specific classes and functions from the
top-level pandera module will be **removed in a future version of pandera**.
If you're using pandera to validate pandas objects, we highly recommend updating
your import:

```
# old import
import pandera as pa

# new import
import pandera.pandas as pa
```

If you're using pandera to validate objects from other compatible libraries
like pyspark or polars, see the supported libraries section of the documentation
for more information on how to import pandera:

https://pandera.readthedocs.io/en/stable/supported_libraries.html

To disable this warning, set the environment variable:

```
export DISABLE_PANDERA_IMPORT_WARNING=True
```

  warnings.warn(_future_warning, FutureWarning)
/opt/miniforge/envs/dist-s1-env/lib/python3.13/site-packages/pandera/_pandas_deprecated.py:146: FutureWarning: Importing pandas-specific classes and functions from the
top-level pandera module will be **removed in a future version of pandera**.
If you're using pandera to validate pandas objects, we highly recommend updating
your import:

```
# old import
import pandera as pa

# new import
import pandera.pandas as pa
```

If you're using pandera to validate objects from other compatible libraries
like pyspark or polars, see the supported libraries section of the documentation
for more information on how to import pandera:

https://pandera.readthedocs.io/en/stable/supported_libraries.html

To disable this warning, set the environment variable:

```
export DISABLE_PANDERA_IMPORT_WARNING=True
```

  warnings.warn(_future_warning, FutureWarning)
/opt/miniforge/envs/dist-s1-env/lib/python3.13/site-packages/pandera/_pandas_deprecated.py:146: FutureWarning: Importing pandas-specific classes and functions from the
top-level pandera module will be **removed in a future version of pandera**.
If you're using pandera to validate pandas objects, we highly recommend updating
your import:

```
# old import
import pandera as pa

# new import
import pandera.pandas as pa
```

If you're using pandera to validate objects from other compatible libraries
like pyspark or polars, see the supported libraries section of the documentation
for more information on how to import pandera:

https://pandera.readthedocs.io/en/stable/supported_libraries.html

To disable this warning, set the environment variable:

```
export DISABLE_PANDERA_IMPORT_WARNING=True
```

  warnings.warn(_future_warning, FutureWarning)
/opt/miniforge/envs/dist-s1-env/lib/python3.13/site-packages/pandera/_pandas_deprecated.py:146: FutureWarning: Importing pandas-specific classes and functions from the
top-level pandera module will be **removed in a future version of pandera**.
If you're using pandera to validate pandas objects, we highly recommend updating
your import:

```
# old import
import pandera as pa

# new import
import pandera.pandas as pa
```

If you're using pandera to validate objects from other compatible libraries
like pyspark or polars, see the supported libraries section of the documentation
for more information on how to import pandera:

https://pandera.readthedocs.io/en/stable/supported_libraries.html

To disable this warning, set the environment variable:

```
export DISABLE_PANDERA_IMPORT_WARNING=True
```

  warnings.warn(_future_warning, FutureWarning)
/opt/miniforge/envs/dist-s1-env/lib/python3.13/site-packages/pandera/_pandas_deprecated.py:146: FutureWarning: Importing pandas-specific classes and functions from the
top-level pandera module will be **removed in a future version of pandera**.
If you're using pandera to validate pandas objects, we highly recommend updating
your import:

```
# old import
import pandera as pa

# new import
import pandera.pandas as pa
```

If you're using pandera to validate objects from other compatible libraries
like pyspark or polars, see the supported libraries section of the documentation
for more information on how to import pandera:

https://pandera.readthedocs.io/en/stable/supported_libraries.html

To disable this warning, set the environment variable:

```
export DISABLE_PANDERA_IMPORT_WARNING=True
```

  warnings.warn(_future_warning, FutureWarning)
/opt/miniforge/envs/dist-s1-env/lib/python3.13/site-packages/pandera/_pandas_deprecated.py:146: FutureWarning: Importing pandas-specific classes and functions from the
top-level pandera module will be **removed in a future version of pandera**.
If you're using pandera to validate pandas objects, we highly recommend updating
your import:

```
# old import
import pandera as pa

# new import
import pandera.pandas as pa
```

If you're using pandera to validate objects from other compatible libraries
like pyspark or polars, see the supported libraries section of the documentation
for more information on how to import pandera:

https://pandera.readthedocs.io/en/stable/supported_libraries.html

To disable this warning, set the environment variable:

```
export DISABLE_PANDERA_IMPORT_WARNING=True
```

  warnings.warn(_future_warning, FutureWarning)
/opt/miniforge/envs/dist-s1-env/lib/python3.13/site-packages/pandera/_pandas_deprecated.py:146: FutureWarning: Importing pandas-specific classes and functions from the
top-level pandera module will be **removed in a future version of pandera**.
If you're using pandera to validate pandas objects, we highly recommend updating
your import:

```
# old import
import pandera as pa

# new import
import pandera.pandas as pa
```

If you're using pandera to validate objects from other compatible libraries
like pyspark or polars, see the supported libraries section of the documentation
for more information on how to import pandera:

https://pandera.readthedocs.io/en/stable/supported_libraries.html

To disable this warning, set the environment variable:

```
export DISABLE_PANDERA_IMPORT_WARNING=True
```

  warnings.warn(_future_warning, FutureWarning)
/opt/miniforge/envs/dist-s1-env/lib/python3.13/site-packages/pandera/_pandas_deprecated.py:146: FutureWarning: Importing pandas-specific classes and functions from the
top-level pandera module will be **removed in a future version of pandera**.
If you're using pandera to validate pandas objects, we highly recommend updating
your import:

```
# old import
import pandera as pa

# new import
import pandera.pandas as pa
```

If you're using pandera to validate objects from other compatible libraries
like pyspark or polars, see the supported libraries section of the documentation
for more information on how to import pandera:

https://pandera.readthedocs.io/en/stable/supported_libraries.html

To disable this warning, set the environment variable:

```
export DISABLE_PANDERA_IMPORT_WARNING=True
```

  warnings.warn(_future_warning, FutureWarning)
Normal param estimation for burst/lookback pairs:   0%|          | 0/15 [00:05<?, ?it/s]
_______________________ test_dist_s1_workflow_interface ________________________

username = None, password = None, host = 'urs.earthdata.nasa.gov'

    def ensure_earthdata_credentials(
        username: str | None = None,
        password: str | None = None,
        host: str = 'urs.earthdata.nasa.gov',
    ) -> None:
        """Ensure Earthdata credentials are provided in ~/.netrc.

        Earthdata username and password may be provided by, in order of preference, one of:
           * `netrc_file`
           * `username` and `password`
           * `EARTHDATA_USERNAME` and `EARTHDATA_PASSWORD` environment variables
        and will be written to the ~/.netrc file if it doesn't already exist.
        """
        if username is None:
            username = os.getenv('EARTHDATA_USERNAME')

        if password is None:
            password = os.getenv('EARTHDATA_PASSWORD')

        netrc_file = Path.home() / '.netrc'
        if not netrc_file.exists() and username and password:
            netrc_file.write_text(f'machine {host} login {username} password {password}')
            netrc_file.chmod(0o000600)

        try:
>           dot_netrc = netrc.netrc(netrc_file)

/opt/miniforge/envs/dist-s1-env/lib/python3.13/site-packages/dist_s1/credentials.py:31:
_ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _

self = , file = PosixPath('/home/ops/.netrc')

    def __init__(self, file=None):
        default_netrc = file is None
        if file is None:
            file = os.path.join(os.path.expanduser("~"), ".netrc")
        self.hosts = {}
        self.macros = {}
        try:
>           with open(file, encoding="utf-8") as fp:
E           FileNotFoundError: [Errno 2] No such file or directory: '/home/ops/.netrc'

/opt/miniforge/envs/dist-s1-env/lib/python3.13/netrc.py:74: FileNotFoundError

During handling of the above exception, another exception occurred:

test_dir = PosixPath('/home/ops/dist-s1/tests')
test_data_dir = PosixPath('/home/ops/dist-s1/tests/test_data')
change_local_dir = <function change_local_dir.<locals>._change_dir at 0x7f0d7825b6a0>
mocker = <pytest_mock.plugin.MockerFixture object at 0x7f0d7859da90>
test_opera_golden_dummy_dataset = PosixPath('/home/ops/dist-s1/tests/test_data/golden_datasets/10SGD/OPERA_L3_DIST-ALERT-S1_T10SGD_20250102T015857Z_20250304T163015Z_S1_30_v0.1')

    def test_dist_s1_workflow_interface(
        test_dir: Path,
        test_data_dir: Path,
        change_local_dir: Callable,
        mocker: MockerFixture,
        test_opera_golden_dummy_dataset: Path,
    ) -> None:
        """Tests the s1 workflow interface, not the outputs."""
        change_local_dir(test_dir)
        tmp_dir = test_dir / 'tmp'
        tmp_dir.mkdir(parents=True, exist_ok=True)

        df_product = gpd.read_parquet(test_data_dir / 'cropped' / '10SGD__137__2024-09-04_dist_s1_inputs.parquet')
        config = RunConfigData.from_product_df(df_product, dst_dir=tmp_dir, apply_water_mask=False)

        mocker.patch('dist_s1.localize_rtc_s1.enumerate_one_dist_s1_product', return_value=df_product)
        mocker.patch('dist_s1.localize_rtc_s1.localize_rtc_s1_ts', return_value=df_product)
        mocker.patch('dist_s1.workflows.run_dist_s1_sas_workflow', return_value=config)

>       run_dist_s1_workflow(
            mgrs_tile_id='10SGD', post_date='2025-01-02', track_number=137, dst_dir=tmp_dir, apply_water_mask=False
        )

/home/ops/dist-s1/tests/test_workflows.py:194:
_ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _
/opt/miniforge/envs/dist-s1-env/lib/python3.13/site-packages/dist_s1/workflows.py:564: in run_dist_s1_workflow
    run_config = run_dist_s1_sas_prep_workflow(
/opt/miniforge/envs/dist-s1-env/lib/python3.13/site-packages/dist_s1/workflows.py:484: in run_dist_s1_sas_prep_workflow
    run_config = run_dist_s1_localization_workflow(
/opt/miniforge/envs/dist-s1-env/lib/python3.13/site-packages/dist_s1/workflows.py:137: in run_dist_s1_localization_workflow
    run_config = localize_rtc_s1(
/opt/miniforge/envs/dist-s1-env/lib/python3.13/site-packages/dist_s1/localize_rtc_s1.py:37: in localize_rtc_s1
    ensure_earthdata_credentials()
_ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _

username = None, password = None, host = 'urs.earthdata.nasa.gov'

    def ensure_earthdata_credentials(
        username: str | None = None,
        password: str | None = None,
        host: str = 'urs.earthdata.nasa.gov',
    ) -> None:
        """Ensure Earthdata credentials are provided in ~/.netrc.

        Earthdata username and password may be provided by, in order of preference, one of:
           * `netrc_file`
           * `username` and `password`
           * `EARTHDATA_USERNAME` and `EARTHDATA_PASSWORD` environment variables
        and will be written to the ~/.netrc file if it doesn't already exist.
        """
        if username is None:
            username = os.getenv('EARTHDATA_USERNAME')

        if password is None:
            password = os.getenv('EARTHDATA_PASSWORD')

        netrc_file = Path.home() / '.netrc'
        if not netrc_file.exists() and username and password:
            netrc_file.write_text(f'machine {host} login {username} password {password}')
            netrc_file.chmod(0o000600)

        try:
            dot_netrc = netrc.netrc(netrc_file)
            username, _, password = dot_netrc.authenticators(host)
        except (FileNotFoundError, netrc.NetrcParseError, TypeError):
>           raise ValueError(
                f'Please provide valid Earthdata login credentials via {netrc_file}, '
                f'username and password options, or '
                f'the EARTHDATA_USERNAME and EARTHDATA_PASSWORD environment variables.'
            )
E           ValueError: Please provide valid Earthdata login credentials via /home/ops/.netrc, username and password options, or the EARTHDATA_USERNAME and EARTHDATA_PASSWORD environment variables.

/opt/miniforge/envs/dist-s1-env/lib/python3.13/site-packages/dist_s1/credentials.py:34: ValueError
=============================== warnings summary ===============================
../../../opt/miniforge/envs/dist-s1-env/lib/python3.13/site-packages/geopandas/_compat.py:7
  /opt/miniforge/envs/dist-s1-env/lib/python3.13/site-packages/geopandas/_compat.py:7: DeprecationWarning: The 'shapely.geos' module is deprecated, and will be removed in a future version. All attributes of 'shapely.geos' are available directly from the top-level 'shapely' namespace (since shapely 2.0.0).
    import shapely.geos

../../../opt/miniforge/envs/dist-s1-env/lib/python3.13/site-packages/pandera/_pandas_deprecated.py:146
  /opt/miniforge/envs/dist-s1-env/lib/python3.13/site-packages/pandera/_pandas_deprecated.py:146: FutureWarning: Importing pandas-specific classes and functions from the
  top-level pandera module will be **removed in a future version of pandera**.
  If you're using pandera to validate pandas objects, we highly recommend updating
  your import:

  ```
  # old import
  import pandera as pa

  # new import
  import pandera.pandas as pa
  ```

  If you're using pandera to validate objects from other compatible libraries
  like pyspark or polars, see the supported libraries section of the documentation
  for more information on how to import pandera:

  https://pandera.readthedocs.io/en/stable/supported_libraries.html

  To disable this warning, set the environment variable:

  ```
  export DISABLE_PANDERA_IMPORT_WARNING=True
  ```

    warnings.warn(_future_warning, FutureWarning)

../../../opt/miniforge/envs/dist-s1-env/lib/python3.13/site-packages/botocore/utils.py:670
  /opt/miniforge/envs/dist-s1-env/lib/python3.13/site-packages/botocore/utils.py:670: DeprecationWarning: datetime.datetime.utcnow() is deprecated and scheduled for removal in a future version. Use timezone-aware objects to represent datetimes in UTC: datetime.datetime.now(datetime.UTC).
    current_time = datetime.datetime.utcnow()

tests/test_main.py::test_dist_s1_main_interface[best]
tests/test_main.py::test_dist_s1_main_interface[cpu]
  /opt/miniforge/envs/dist-s1-env/lib/python3.13/site-packages/click/core.py:1193: UserWarning: The parameter --apply_water_mask is used more than once. Remove its duplicate as parameters should be unique.
    parser = self.make_parser(ctx)

tests/test_main.py::test_dist_s1_main_interface[best]
tests/test_main.py::test_dist_s1_main_interface[cpu]
  /opt/miniforge/envs/dist-s1-env/lib/python3.13/site-packages/click/core.py:1186: UserWarning: The parameter --apply_water_mask is used more than once. Remove its duplicate as parameters should be unique.
    self.parse_args(ctx, args)

tests/test_output_models.py::test_product_directory_data_from_product_path
  /opt/miniforge/envs/dist-s1-env/lib/python3.13/site-packages/dist_s1/data_models/output_models.py:321: UserWarning: Layer GEN-DIST-STATUS arrays do not match
    warn(f'Layer {layer} arrays do not match', UserWarning)

tests/test_runconfig_model.py::test_input_data_model_from_cropped_dataset
  /home/ops/dist-s1/tests/test_runconfig_model.py:101: FutureWarning: The behavior of DatetimeProperties.to_pydatetime is deprecated, in a future version this will return a Series containing python datetime objects instead of an ndarray. To retain the old behavior, call `np.array` on the result
    pre_acq_dts = np.array(df[ind_pre & ind_burst].acq_dt.dt.to_pydatetime())

tests/test_runconfig_model.py::test_input_data_model_from_cropped_dataset
  /home/ops/dist-s1/tests/test_runconfig_model.py:102: FutureWarning: The behavior of DatetimeProperties.to_pydatetime is deprecated, in a future version this will return a Series containing python datetime objects instead of an ndarray. To retain the old behavior, call `np.array` on the result
    post_acq_dts = np.array(df[ind_post & ind_burst].acq_dt.dt.to_pydatetime())

tests/test_water_mask.py::test_antimeridian_water_mask
  /opt/miniforge/envs/dist-s1-env/lib/python3.13/site-packages/dem_stitcher/rio_window.py:144: RuntimeWarning: Requesting extent beyond raster bounds of [-181.2105, 61.84075, -178.48, 63.36825]. Shrinking bounds in raster crs to (-178.78238793370625, 62.08806168410328, -178.48, 63.12101618031541).
    warn(

-- Docs: https://docs.pytest.org/en/stable/how-to/capture-warnings.html
=========================== short test summary info ============================
FAILED tests/test_main.py::test_dist_s1_sas_main - RuntimeError: Dynamo is no...
FAILED tests/test_main.py::test_dist_s1_main_interface[best] - AssertionError...
FAILED tests/test_main.py::test_dist_s1_main_interface[cpu] - AssertionError:...
FAILED tests/test_workflows.py::test_normal_params_workflow - RuntimeError: D...
FAILED tests/test_workflows.py::test_dist_s1_sas_workflow - RuntimeError: Dyn...
FAILED tests/test_workflows.py::test_dist_s1_workflow_interface - ValueError:...
============ 6 failed, 30 passed, 11 warnings in 264.02s (0:04:24) =============
````

# Optimization Error

```
Despeckling: 100%|███████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████| 25/25 [00:04<00:00,  5.20it/s]
Despeckling: 100%|███████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████| 25/25 [00:04<00:00,  5.18it/s]
Despeckling: 100%|███████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████| 25/25 [00:04<00:00,  5.19it/s]
Despeckling: 100%|███████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████| 25/25 [00:04<00:00,  5.17it/s]
Despeckling: 100%|███████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████| 25/25 [00:04<00:00,  5.17it/s]
Despeckling: 100%|███████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████| 25/25 [00:04<00:00,  5.20it/s]
Despeckling: 100%|███████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████| 25/25 [00:04<00:00,  5.16it/s]
Despeckling: 100%|███████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████| 25/25 [00:04<00:00,  5.19it/s]
Despeckling: 100%|███████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████| 25/25 [00:04<00:00,  5.16it/s]
Despeckling: 100%|███████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████| 25/25 [00:04<00:00,  5.17it/s]
Despeckling: 100%|███████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████| 25/25 [00:04<00:00,  5.18it/s]
Despeckling: 100%|███████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████| 25/25 [00:04<00:00,  5.16it/s]
Despeckling: 100%|███████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████| 25/25 [00:04<00:00,  5.13it/s]
Despeckling: 100%|█████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████| 5/5 [00:04<00:00,  1.04it/s]
Despeckling batch: 100%|█████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████| 14/14 [01:23<00:00,  6.00s/it]
Normal param estimation for burst/lookback pairs:   0%|                                                                                                                                               | 0/45 [00:05<?, ?it/s]
multiprocessing.pool.RemoteTraceback:
"""
Traceback (most recent call last):
  File "/opt/miniforge/envs/dist-s1-env/lib/python3.13/multiprocessing/pool.py", line 125, in worker
    result = (True, func(*args, **kwds))
                    ~~~~^^^^^^^^^^^^^^^
  File "/opt/miniforge/envs/dist-s1-env/lib/python3.13/site-packages/dist_s1/workflows.py", line 201, in _process_normal_params
    return compute_normal_params_per_burst_and_serialize(
        path_data['copol_paths_pre'],
    ...<12 lines>...
        optimize=optimize,
    )
  File "/opt/miniforge/envs/dist-s1-env/lib/python3.13/site-packages/dist_s1/processing.py", line 81, in compute_normal_params_per_burst_and_serialize
    model = load_transformer_model(device=device, optimize=optimize, batch_size=batch_size)
  File "/opt/miniforge/envs/dist-s1-env/lib/python3.13/site-packages/distmetrics/transformer.py", line 286, in load_transformer_model
    transformer = torch.compile(transformer, mode='max-autotune-no-cudagraphs', dynamic=False)
  File "/opt/miniforge/envs/dist-s1-env/lib/python3.13/site-packages/torch/__init__.py", line 2416, in compile
    raise RuntimeError("Dynamo is not supported on Python 3.13+")
RuntimeError: Dynamo is not supported on Python 3.13+
"""

The above exception was the direct cause of the following exception:

Traceback (most recent call last):
  File "/opt/miniforge/envs/dist-s1-env/bin/dist-s1", line 8, in <module>
    sys.exit(cli())
             ~~~^^
  File "/opt/miniforge/envs/dist-s1-env/lib/python3.13/site-packages/click/core.py", line 1442, in __call__
    return self.main(*args, **kwargs)
           ~~~~~~~~~^^^^^^^^^^^^^^^^^
  File "/opt/miniforge/envs/dist-s1-env/lib/python3.13/site-packages/click/core.py", line 1363, in main
    rv = self.invoke(ctx)
  File "/opt/miniforge/envs/dist-s1-env/lib/python3.13/site-packages/click/core.py", line 1830, in invoke
    return _process_result(sub_ctx.command.invoke(sub_ctx))
                           ~~~~~~~~~~~~~~~~~~~~~~^^^^^^^^^
  File "/opt/miniforge/envs/dist-s1-env/lib/python3.13/site-packages/click/core.py", line 1226, in invoke
    return ctx.invoke(self.callback, **ctx.params)
           ~~~~~~~~~~^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/opt/miniforge/envs/dist-s1-env/lib/python3.13/site-packages/click/core.py", line 794, in invoke
    return callback(*args, **kwargs)
  File "/opt/miniforge/envs/dist-s1-env/lib/python3.13/site-packages/dist_s1/__main__.py", line 327, in run_sas
    run_dist_s1_sas_workflow(run_config)
    ~~~~~~~~~~~~~~~~~~~~~~~~^^^^^^^^^^^^
  File "/opt/miniforge/envs/dist-s1-env/lib/python3.13/site-packages/dist_s1/workflows.py", line 523, in run_dist_s1_sas_workflow
    _ = run_dist_s1_processing_workflow(run_config)
  File "/opt/miniforge/envs/dist-s1-env/lib/python3.13/site-packages/dist_s1/workflows.py", line 420, in run_dist_s1_processing_workflow
    run_normal_param_estimation_workflow(run_config)
    ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~^^^^^^^^^^^^
  File "/opt/miniforge/envs/dist-s1-env/lib/python3.13/site-packages/dist_s1/workflows.py", line 284, in run_normal_param_estimation_workflow
    list(
    ~~~~^
        tqdm(
        ^^^^^
    ...<4 lines>...
        )
        ^
    )
    ^
  File "/opt/miniforge/envs/dist-s1-env/lib/python3.13/site-packages/tqdm/std.py", line 1181, in __iter__
    for obj in iterable:
               ^^^^^^^^
  File "/opt/miniforge/envs/dist-s1-env/lib/python3.13/multiprocessing/pool.py", line 873, in next
    raise value
RuntimeError: Dynamo is not supported on Python 3.13+
```

