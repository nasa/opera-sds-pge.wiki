This page contains instructions for performing Acceptance Testing for the CSLC-S1 Final delivery from the OPERA-ADT team. These instructions pertain to the latest version of the Final release, currently **v6.6**. These instructions assume the user has access to the JPL FN-Artifactory, and has Docker installed on their local machine. Optionally, access to the opera-dev-pge AWS machine allows for significantly faster downloads from Artifactory.

# Acquiring the CSLC-S1 Final Docker Image

The image is currently hosted on JPL FN-Artifactory, which requires JPL VPN access and JPL credentials. You may also need to be added to the gov.nasa.jpl.opera.adt organization.

Once you have access, the container tarball delivery is available under `general/gov/nasa/jpl/opera/adt/cslc_s1/r6.6/final/dockerimg_cslc_s1_final_0.5.7.tar`. Sample inputs are available under `general/gov/nasa/jpl/opera/adt/cslc_s1/r6.6/final/delivery_cslc_s1_final_0.5.7.zip`. Useful background documentation is also available under `general/gov/nasa/jpl/opera/adt/cslc_s1/r6/final/documents/`.

Download all archives to a location on your local machine. This location will be referred to throughout this instructions as `<CSLC_DIR>`
Note that the sample data is quite large, so the download from AF can take some time. 

# Loading the image into Docker

The first step in running the CSLC-S1 image is to load it into Docker via the following command:

    docker load -i <CSLC_DIR>/dockerimg_cslc_s1_final_0.5.7.tar

This should add the Docker image to your local repository with the name `opera/cslc_s1` and the tag `final_0.5.7`. 

# Preparing the test data

Once the `delivery_cslc_s1_final_0.5.7.zip` file is downloaded to your local machine, unpack it to `<CSLC_DIR>`:

    cd <CSLC_DIR>; unzip delivery_cslc_s1_final_0.5.7.zip

This will create a `delivery_cslc_s1_final_0.5.7` directory within `<CSLC_DIR>` containing the following files/directories:

```
delivery_cslc_s1_final_0.5.7/
├── [ 4.0K]  input_data
│   ├── [  50M]  burst_db_0.2.0_230831-bbox-only.sqlite
│   ├── [ 1.3G]  dem_4326.tiff
│   ├── [ 840K]  IGS0OPSRAP_20261910000_01D_02H_GIM.INX
│   ├── [ 845K]  JPL0OPSFIN_20261910000_01D_02H_GIM.INX
│   ├── [ 4.1G]  S1D_IW_SLC__1SDV_20260710T014944_20260710T015011_003605_0066A5_ABDE.zip
│   └── [ 616K]  S1D_OPER_AUX_RESORB_OPOD_20260710T035544_V20260710T000148_20260710T033318.EOF
├── [ 4.0K]  output_s1_cslc
│   ├── [   86]  browse
│   │   ├── [ 1.5M]  s1_cslc_amplitude.png
│   │   ├── [ 3.8G]  s1_cslc_mosaic.tif
│   │   └── [ 3.3M]  s1_cslc_phase.png
│   ├── [   22]  t064_135518_iw2
│   │   └── [   77]  20260710
│   │       ├── [ 268M]  t064_135518_iw2_20260710.h5
│   │       └── [ 295K]  t064_135518_iw2_20260710.png
│   ├── <Additional per-burst directories with similar structure>
├── [ 4.0K]  output_s1_cslc_static
│   ├── [   22]  t064_135518_iw2
│   │   └── [   46]  20260710
│   │       └── [ 178M]  static_layers_t064_135518_iw2.h5
│   ├── <Additional per-burst directories with similar structure>
├── [ 1.3K]  runconfig_cslc_s1_static.yaml
├── [ 1.3K]  runconfig_cslc_s1.yaml
└── [  835]  run_s1d_new.sh

112 directories, 93 files
```

In order to execute the SAS, the input file directory, runconfig, scratch and output locations will be mounted into the container instance as Docker Volumes. To help streamline this process, we recommend making the following changes within the `delivery_cslc_s1_final_0.5.6` directory:

* Rename expected output directories:

    `mv <CSLC_DIR>/delivery_cslc_s1_final_0.5.7/output_s1_cslc <CSLC_DIR>/delivery_cslc_s1_final_0.5.7/expected_output_s1_cslc` <br>
    `mv <CSLC_DIR>/delivery_cslc_s1_final_0.5.7/output_s1_cslc_static <CSLC_DIR>/delivery_cslc_s1_final_0.5.7/expected_output_s1_cslc_static`

* Create directories for the SAS to write output products to:

    `mkdir -p <CSLC_DIR>/delivery_cslc_s1_final_0.5.7/{output_s1_cslc,output_s1_cslc_static}`

* Create directories for the SAS to write intermediate products to:

    `mkdir -p <CSLC_DIR>/delivery_cslc_s1_final_0.5.7/{scratch_s1_cslc,scratch_s1_cslc_static}`

* Create a directory named `runconfig`, and copy and rename the existing runconfig YAML files into it:

    `mkdir -p <CSLC_DIR>/delivery_cslc_s1_final_0.5.7/runconfig`

    `cp <CSLC_DIR>/delivery_cslc_s1_final_0.5.7/runconfig_cslc_s1_*.yaml <CSLC_DIR>/delivery_cslc_s1_final_0.5.7/runconfig/`

* In the copied versions of both runconfigs, modify the following sections to change relative paths for `input_data` to the absolute path:

```yaml
      input_file_group:
          safe_file_path:
          - /home/compass_user/input_data/S1D_IW_SLC__1SDV_20260710T014944_20260710T015011_003605_0066A5_ABDE.zip
          orbit_file_path:
          - /home/compass_user/input_data/S1D_OPER_AUX_RESORB_OPOD_20260710T035544_V20260710T000148_20260710T033318.EOF
          burst_id:

      dynamic_ancillary_file_group:
          dem_file: /home/compass_user/input_data/dem_4326.tiff
          tec_file: /home/compass_user/input_data/JPL0OPSFIN_20261910000_01D_02H_GIM.INX

      static_ancillary_file_group:
          burst_database_file: /home/compass_user/input_data/burst_db_0.2.0_230831-bbox-only.sqlite

      product_path_group:
          product_path: /home/compass_user/output_s1_cslc
          scratch_path: /home/compass_user/scratch_s1_cslc
          sas_output_file: /home/compass_user/output_s1_cslc
          product_version:
          product_specification_version: 0.1.7
```

* Make sure the output and scratch directories have write permissions set

    `chmod ga+w <CSLC_DIR>/delivery_cslc_s1_final_0.5.7/{output_s1_cslc,output_s1_cslc_static,scratch_s1_cslc,scratch_s1_cslc_static}`

# Executing the CSLC-S1 container on the sample datasets

Change directory into the `<CSLC_DIR>` directory:

    cd <CSLC_DIR>

We're now ready to execute the CSLC-S1 Final delivery. Run the following the command to kick off execution with the test assets:

```shell
    docker run --rm -u $(id -u):$(id -g) \
      -w /home/compass_user \
      -v $(pwd)/delivery_cslc_s1_final_0.5.7/runconfig:/home/compass_user/runconfig:ro \
      -v $(pwd)/delivery_cslc_s1_final_0.5.7/input_data:/home/compass_user/input_data:ro \
      -v $(pwd)/delivery_cslc_s1_final_0.5.7/output_s1_cslc:/home/compass_user/output_s1_cslc \
      -v $(pwd)/delivery_cslc_s1_final_0.5.7/scratch_s1_cslc:/home/compass_user/scratch_s1_cslc \
      -i --tty opera/cslc_s1:final_0.5.7 s1_cslc.py /home/compass_user/runconfig/runconfig_cslc_s1.yaml
```

On a r6a.4xlarge instance, execution should take about 32 minutes.

To run the container in static layer generation mode:

```shell
    docker run --rm -u $(id -u):$(id -g) \
      -w /home/compass_user \
      -v $(pwd)/delivery_cslc_s1_final_0.5.7/runconfig:/home/compass_user/runconfig:ro \
      -v $(pwd)/delivery_cslc_s1_final_0.5.7/input_data:/home/compass_user/input_data:ro \
      -v $(pwd)/delivery_cslc_s1_final_0.5.7/output_s1_cslc_static:/home/compass_user/output_s1_cslc_static \
      -v $(pwd)/delivery_cslc_s1_final_0.5.7/scratch_s1_cslc_static:/home/compass_user/scratch_s1_cslc_static \
      -i --tty opera/cslc_s1:final_0.5.7 s1_cslc.py /home/compass_user/runconfig/runconfig_cslc_s1_static.yaml
```

On a r6a.4xlarge instance, execution should take about 1 hour 9 minutes.

Once execution is complete, you should see 27 sub-directories within the `output_s1_cslc` and `output_s1_cslc_static` directories, one for each burst processed. Each burst subdir should contain a `20260710` directory which itself contains the products.

# Running the Quality Assurance test
Now that we've successfully executed the SAS container and generated outputs, the last step is to perform a QA check against the expected outputs.

The following shell script can be used to automated the comparisons across all burst-based products:

```bash
#!/bin/bash

declare -a burst_ids=(  "t064_135518_iw2"
                        "t064_135518_iw3"
                        "t064_135519_iw1"
                        "t064_135519_iw2"
                        "t064_135519_iw3"
                        "t064_135520_iw1"
                        "t064_135520_iw2"
                        "t064_135520_iw3"
                        "t064_135521_iw1"
                        "t064_135521_iw2"
                        "t064_135521_iw3"
                        "t064_135522_iw1"
                        "t064_135522_iw2"
                        "t064_135522_iw3"
                        "t064_135523_iw1"
                        "t064_135523_iw2"
                        "t064_135523_iw3"
                        "t064_135524_iw1"
                        "t064_135524_iw2"
                        "t064_135524_iw3"
                        "t064_135525_iw1"
                        "t064_135525_iw2"
                        "t064_135525_iw3"
                        "t064_135526_iw1"
                        "t064_135526_iw2"
                        "t064_135526_iw3"
                        "t064_135527_iw1")

for burst_id in "${burst_ids[@]}"; do
  echo "-------------------------------------"
  echo "Comparing results for ${burst_id}"

  docker run --rm -u $(id -u):$(id -g) -it \
    -v $(pwd)/delivery_cslc_s1_final_0.5.7/expected_output_s1_cslc:/home/compass_user/expected_output_s1_cslc:ro \
    -v $(pwd)/delivery_cslc_s1_final_0.5.7/output_s1_cslc:/home/compass_user/output_s1_cslc:ro \
    opera/cslc_s1:final_0.5.7 python /home/compass_user/OPERA/COMPASS/src/compass/utils/validate_product.py \
    -r /home/compass_user/expected_output_s1_cslc/${burst_id}/20260710/${burst_id}_20260710.h5 \
    -s /home/compass_user/output_s1_cslc/${burst_id}/20260710/${burst_id}_20260710.h5 \
    -p CSLC

  docker run --rm -u $(id -u):$(id -g) -it \
    -v $(pwd)/delivery_cslc_s1_final_0.5.7/expected_output_s1_cslc_static:/home/compass_user/expected_output_s1_cslc_static:ro \
    -v $(pwd)/delivery_cslc_s1_final_0.5.7/output_s1_cslc_static:/home/compass_user/output_s1_cslc_static:ro \
    opera/cslc_s1:final_0.5.7 python /home/compass_user/OPERA/COMPASS/src/compass/utils/validate_product.py \
    -r /home/compass_user/expected_output_s1_cslc_static/${burst_id}/20260710/static_layers_${burst_id}.h5 \
    -s /home/compass_user/output_s1_cslc_static/${burst_id}/20260710/static_layers_${burst_id}.h5 \
    -p static_layers
done
```

After giving the script a name, such as `cslc_compare_products_final_0.5.7.sh` and making it executable, you can compare all expected/actual products with the following command. The script must also be stored within `<CSLC_DIR>`. 

    <CSLC_DIR>/cslc_compare_products_final_0.5.7.sh 

A similar console output should be returned for each of the burst products:

```
-------------------------------------
Comparing results for t064_135518_iw2
Comparing CSLC projection ...
Comparing geo transform arrays ...
Comparing raster arrays...
All CSLC product checks have passed
All CSLC metadata checks have passed
Comparing static_layers projection ...
Comparing geo transform arrays ...
Comparing raster arrays...
All CSLC product checks have passed
All CSLC metadata checks have passed
    ...
```

The expected results for this Acceptance Test are to see the `All CSLC product checks have passed` and `All CSLC metadata checks have passed` messages returned from the validation script for each burst product and for each static layers product. If any actual results differ, the output products from the Acceptance Test, as well as the results of the comparison script should be provided to ADT for diagnostics.

