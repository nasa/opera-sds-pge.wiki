This page contains instructions for performing Acceptance Testing for the DSWx-NI Gamma delivery from the OPERA-ADT team. These instructions assume the user has access to the JPL FN-Artifactory, and Docker is installed on their local machine. Optionally, access to the opera-dev-pge AWS machine allows for significantly faster downloads from Artifactory.

# Acquiring the DSWx-NI Interface Docker Image

The image is currently hosted on JPL FN-Artifactory, which requires JPL VPN access and JPL credentials. You may also need to be added to the gov.nasa.jpl.opera.adt organization.

Once you have access, the container tarball delivery is available under `general/gov/nasa/jpl/opera/adt/dswx_ni/r3/gamma/dockerimg_dswx_ni_gamma_0.3.0.tar`.  Sample inputs and outputs are available under `general/gov/nasa/jpl/opera/adt/dswx_ni/r3/gamma/sample_product.zip`.  Useful background documentation is also available under `general/gov/nasa/jpl/opera/adt/dswx_ni/r3/gamma/documents/`.

Download both images to a location on your local machine. This location will be referred to throughout this instructions as `<DSWX-NI_DIR>`
Note that the sample data is quite large, so the download from Artifactory can take some time. 

# Loading the image into Docker

The first step in running the DSWx-NI image is to load it into Docker via the following command:

        docker load -i <DSWX-NI_DIR>/dockerimg_dswx_ni_gamma_0.3.0.tar

Use the following command to verify the Docker image with the name `opera/dswx-ni` and the tag `gamma_0.3.0` has been added to your Docker repository:
    
        docker image ls 

# Preparing the test data

Once the `sample_product.zip` file is downloaded to your local machine, unpack it to `<DSWX-NI_DIR>`:

        cd <DSWX-NI_DIR>; unzip sample_product.zip

This will create a `sample_product` directory within `<DSWX-NI_DIR>` containing the following files/directories:

```
sample_product/
├── dswx_ni.yaml
├── expected_output
│   ├── dswx_log
│   ├── OPERA_L3_DSWx-NI_T18MWD_20250921T231410Z_20251204T032922Z_LSAR_30_v0.3_B01_WTR.tif
│   ├── OPERA_L3_DSWx-NI_T18MWD_20250921T231410Z_20251204T032922Z_LSAR_30_v0.3_B02_BWTR.tif
│   ├── OPERA_L3_DSWx-NI_T18MWD_20250921T231410Z_20251204T032922Z_LSAR_30_v0.3_B03_CONF.tif
│   ├── OPERA_L3_DSWx-NI_T18MWD_20250921T231410Z_20251204T032922Z_LSAR_30_v0.3_B04_DIAG.tif
│   ├── OPERA_L3_DSWx-NI_T18MWD_20250921T231410Z_20251204T032922Z_LSAR_30_v0.3_BROWSE.png
│   ├── OPERA_L3_DSWx-NI_T18MWE_20250921T231410Z_20251204T032922Z_LSAR_30_v0.3_B01_WTR.tif
│   ├── OPERA_L3_DSWx-NI_T18MWE_20250921T231410Z_20251204T032922Z_LSAR_30_v0.3_B02_BWTR.tif
│   ├── OPERA_L3_DSWx-NI_T18MWE_20250921T231410Z_20251204T032922Z_LSAR_30_v0.3_B03_CONF.tif
│   ├── OPERA_L3_DSWx-NI_T18MWE_20250921T231410Z_20251204T032922Z_LSAR_30_v0.3_B04_DIAG.tif
│   ├── OPERA_L3_DSWx-NI_T18MWE_20250921T231410Z_20251204T032922Z_LSAR_30_v0.3_BROWSE.png
│   ├── OPERA_L3_DSWx-NI_T18MXD_20250921T231410Z_20251204T032922Z_LSAR_30_v0.3_B01_WTR.tif
│   ├── OPERA_L3_DSWx-NI_T18MXD_20250921T231410Z_20251204T032922Z_LSAR_30_v0.3_B02_BWTR.tif
│   ├── OPERA_L3_DSWx-NI_T18MXD_20250921T231410Z_20251204T032922Z_LSAR_30_v0.3_B03_CONF.tif
│   ├── OPERA_L3_DSWx-NI_T18MXD_20250921T231410Z_20251204T032922Z_LSAR_30_v0.3_B04_DIAG.tif
│   ├── OPERA_L3_DSWx-NI_T18MXD_20250921T231410Z_20251204T032922Z_LSAR_30_v0.3_BROWSE.png
│   ├── OPERA_L3_DSWx-NI_T18MXE_20250921T231410Z_20251204T032922Z_LSAR_30_v0.3_B01_WTR.tif
│   ├── OPERA_L3_DSWx-NI_T18MXE_20250921T231410Z_20251204T032922Z_LSAR_30_v0.3_B02_BWTR.tif
│   ├── OPERA_L3_DSWx-NI_T18MXE_20250921T231410Z_20251204T032922Z_LSAR_30_v0.3_B03_CONF.tif
│   ├── OPERA_L3_DSWx-NI_T18MXE_20250921T231410Z_20251204T032922Z_LSAR_30_v0.3_B04_DIAG.tif
│   ├── OPERA_L3_DSWx-NI_T18MXE_20250921T231410Z_20251204T032922Z_LSAR_30_v0.3_BROWSE.png
│   ├── OPERA_L3_DSWx-NI_T18MYD_20250921T231410Z_20251204T032922Z_LSAR_30_v0.3_B01_WTR.tif
│   ├── OPERA_L3_DSWx-NI_T18MYD_20250921T231410Z_20251204T032922Z_LSAR_30_v0.3_B02_BWTR.tif
│   ├── OPERA_L3_DSWx-NI_T18MYD_20250921T231410Z_20251204T032922Z_LSAR_30_v0.3_B03_CONF.tif
│   ├── OPERA_L3_DSWx-NI_T18MYD_20250921T231410Z_20251204T032922Z_LSAR_30_v0.3_B04_DIAG.tif
│   ├── OPERA_L3_DSWx-NI_T18MYD_20250921T231410Z_20251204T032922Z_LSAR_30_v0.3_BROWSE.png
│   ├── OPERA_L3_DSWx-NI_T18MYE_20250921T231410Z_20251204T032922Z_LSAR_30_v0.3_B01_WTR.tif
│   ├── OPERA_L3_DSWx-NI_T18MYE_20250921T231410Z_20251204T032922Z_LSAR_30_v0.3_B02_BWTR.tif
│   ├── OPERA_L3_DSWx-NI_T18MYE_20250921T231410Z_20251204T032922Z_LSAR_30_v0.3_B03_CONF.tif
│   ├── OPERA_L3_DSWx-NI_T18MYE_20250921T231410Z_20251204T032922Z_LSAR_30_v0.3_B04_DIAG.tif
│   ├── OPERA_L3_DSWx-NI_T18MYE_20250921T231410Z_20251204T032922Z_LSAR_30_v0.3_BROWSE.png
│   ├── OPERA_L3_DSWx-NI_T18MZD_20250921T231410Z_20251204T032922Z_LSAR_30_v0.3_B01_WTR.tif
│   ├── OPERA_L3_DSWx-NI_T18MZD_20250921T231410Z_20251204T032922Z_LSAR_30_v0.3_B02_BWTR.tif
│   ├── OPERA_L3_DSWx-NI_T18MZD_20250921T231410Z_20251204T032922Z_LSAR_30_v0.3_B03_CONF.tif
│   ├── OPERA_L3_DSWx-NI_T18MZD_20250921T231410Z_20251204T032922Z_LSAR_30_v0.3_B04_DIAG.tif
│   ├── OPERA_L3_DSWx-NI_T18MZD_20250921T231410Z_20251204T032922Z_LSAR_30_v0.3_BROWSE.png
│   ├── OPERA_L3_DSWx-NI_T18MZE_20250921T231410Z_20251204T032922Z_LSAR_30_v0.3_B01_WTR.tif
│   ├── OPERA_L3_DSWx-NI_T18MZE_20250921T231410Z_20251204T032922Z_LSAR_30_v0.3_B02_BWTR.tif
│   ├── OPERA_L3_DSWx-NI_T18MZE_20250921T231410Z_20251204T032922Z_LSAR_30_v0.3_B03_CONF.tif
│   ├── OPERA_L3_DSWx-NI_T18MZE_20250921T231410Z_20251204T032922Z_LSAR_30_v0.3_B04_DIAG.tif
│   └── OPERA_L3_DSWx-NI_T18MZE_20250921T231410Z_20251204T032922Z_LSAR_30_v0.3_BROWSE.png
├── input
│   ├── ancillary
│   │   ├── algorithm_parameter_ni.yaml
│   │   ├── dem.tif
│   │   ├── esa_landcover.tif
│   │   ├── glad.tif
│   │   ├── hand.tif
│   │   ├── MGRS_collection_db_DSWx-NI_v0.1.sqlite
│   │   ├── MGRS_tile.sqlite
│   │   └── reference_water.tif
│   └── gcov
│       └── gcov_eap_off_flat_range_shift_50m.h5
├── output
└── scratch
```

In order to execute the SAS, the input file directory, runconfig, scratch and output locations will be mounted into the container instance as Docker Volumes. To help streamline this process, we recommend making the following changes within the `sample_data` directory:

* Create a directory named `runconfig`, and copy the existing runconfig YAML file into it:

        `mkdir -p <DSWX-NI_DIR>/sample_product/runconfig`

        `cp <DSWX-NI_DIR>/sample_product/dswx_ni.yaml <DSWX-NI_DIR>/sample_product/runconfig/dswx_ni.yaml`

* Modify the copied version of the `dswx_ni.yaml` runconfig such that all paths within are absolute with respect to the container's file system. For example, the path `input_dir/gcov/gcov_eap_off_flat_range_shift_50m.h5` should become `/home/dswx_user/input_dir/gcov/gcov_eap_off_flat_range_shift_50m.h5` and so on...

* Update directory names to follow convention

        `mv <DSWX-NI_DIR>/sample_product/scratch <DSWX-NI_DIR>/sample_product/scratch_dir`

        `mv <DSWX-NI_DIR>/sample_product/output <DSWX-NI_DIR>/sample_product/output_dir`

        `mv <DSWX-NI_DIR>/sample_product/input <DSWX-NI_DIR>/sample_product/input_dir`


* Make sure the output and scratch directories have write permissions set

        `chmod ga+w <DSWX-NI_DIR>/sample_product/output_dir/ <DSWX-NI_DIR>/sample_product/scratch_dir/`

# Executing the DSWx-NI container on the sample datasets

We're now ready to execute the DSWx-NI container. Run the following the command to kick off execution with the test assets:

        cd <DSWX-NI_DIR>

        docker run --rm -u $(id -u):$(id -g) \
          -w /home/dswx_user \
          -v $(pwd)/sample_product/runconfig:/home/dswx_user/runconfig:ro \
          -v $(pwd)/sample_product/input_dir:/home/dswx_user/input_dir:ro \
          -v $(pwd)/sample_product/output_dir:/home/dswx_user/output_dir \
          -v $(pwd)/sample_product/scratch_dir:/home/dswx_user/scratch_dir \
          -i --tty opera/dswx-ni:gamma_0.3.0 sh -ci "dswx_ni.py /home/dswx_user/runconfig/dswx_ni.yaml \
             --log /home/dswx_user/output_dir/dswx_ni_0.3.0.log"

Execution should complete in about 45 minutes.  Once complete, you should see ~40 files in `<DSWX-NI_DIR>/sample_data/output_dir`. Files can be categorized into sets of four GeoTIFF files sharing the same time stamps, plus a .png "browse" image (for more information see _OPERA_DSWX_NI_SAS_Design_Interface.docx_ in the _'documents'_ directory, optionally downloaded from Artifactory):

        OPERA_L3_DSWx-NI_T18MWD_20250921T231410Z_20251209T185605Z_LSAR_30_v0.3_B01_WTR.tif
        OPERA_L3_DSWx-NI_T18MWD_20250921T231410Z_20251209T185605Z_LSAR_30_v0.3_B02_BWTR.tif
        OPERA_L3_DSWx-NI_T18MWD_20250921T231410Z_20251209T185605Z_LSAR_30_v0.3_B03_CONF.tif
        OPERA_L3_DSWx-NI_T18MWD_20250921T231410Z_20251209T185605Z_LSAR_30_v0.3_B04_DIAG.tif
        OPERA_L3_DSWx-NI_T18MWD_20250921T231410Z_20251209T185605Z_LSAR_30_v0.3_BROWSE.png

With this version a log file (dswx_ni_0.3.0.log) is also written to the output_dir.  

# Running the Quality Assurance Test
There are comparison scripts available within the OPERA PGE repository. From a cloned copy of the repo, copy the following files to `<DSWX-NI_DIR>`:

    cp <REPO DIR>/opera-sds-pge/.ci/scripts/dswx_s1/diff_dswx_files.py <DSWX-NI_DIR>
    cp <REPO DIR>/opera-sds-pge/.ci/scripts/dswx_s1/dswx_comparison.py <DSWX-NI_DIR>

Where `<REPO DIR>` is the location containing the cloned copy of the OPERA PGE repository.

You can now perform the test by executing:

    $ python3 <DSWX-NI_DIR>/diff_dswx_files.py <DSWX-NI_DIR>/sample_data/expected_output <DSWX-S1_DIR>/sample_data/output_dir
                
Or if you want the results written to a text file called dswx_ni_comparison.log:

    $ python3 <DSWX-NI_DIR>/diff_dswx_files.py <DSWX-NI_DIR>/sample_data/expected_output <DSWX-S1_DIR>/sample_data/output_dir 2>&1 | tee dswx_ni_comparison.log

The QA output should look similar to the following, but for each pair of output products compared:

    Comparing files:
        file 1: ./sample_product/expected_output/OPERA_L3_DSWx-NI_T18MWD_20250921T231410Z_20251204T032922Z_LSAR_30_v0.3_B01_WTR.tif
        file 2: ./sample_product/output_dir/OPERA_L3_DSWx-NI_T18MWD_20250921T231410Z_20251209T185605Z_LSAR_30_v0.3_B01_WTR.tif
    [OK]Comparing number of bands
    Comparing DSWx bands...
    [OK]     Band 1 - Water classification (WTR)"
    [OK]Comparing geotransform
    [OK]Comparing projection
    [OK]Comparing metadata
    ...

# Known Issues with this version

1. You should ensure you're running on AMD hardware/instance type. Otherwise, you might see failures in the QA script output.
