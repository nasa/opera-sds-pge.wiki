This page contains instructions for performing Acceptance Testing for the DSWx-NI CalVal delivery from the OPERA-ADT team. These instructions assume the user has access to the JPL FN-Artifactory, and Docker is installed on their local machine. Optionally, access to the opera-dev-pge AWS machine allows for significantly faster downloads from Artifactory.

# Acquiring the DSWx-NI CalVal Docker Image

The image is currently hosted on JPL FN-Artifactory, which requires JPL VPN access and JPL credentials. You may also need to be added to the gov.nasa.jpl.opera.adt organization.

Once you have access, the container tarball delivery is available under `general/gov/nasa/jpl/opera/adt/dswx_ni/r4.1/calval_patch/dockerimg_dswx_ni_calval_0.4.1.tar`.  Sample inputs and outputs are available under `general/gov/nasa/jpl/opera/adt/dswx_ni/r4.1/calval_patch/sample_product.zip`.  Useful background documentation is also available under `general/gov/nasa/jpl/opera/adt/dswx_ni/r4/calval/documents/`.

Download both images to a location on your local machine. This location will be referred to throughout this instructions as `<DSWX-NI_DIR>`
Note that the sample data is quite large, so the download from Artifactory can take some time. 

# Loading the image into Docker

The first step in running the DSWx-NI image is to load it into Docker via the following command:
```
docker load -i <DSWX-NI_DIR>/dockerimg_dswx_ni_calval_0.4.1.tar
```

Use the following command to verify the Docker image with the name `opera/dswx-ni` and the tag `calval_0.4.1` has been added to your Docker repository:
```
docker image ls 
```

# Preparing the test data

Once the `sample_product.zip` file is downloaded to your local machine, unpack it to `<DSWX-NI_DIR>`:
```
cd <DSWX-NI_DIR>; unzip sample_product.zip
```

This will create a `sample_product` directory within `<DSWX-NI_DIR>` containing the following files/directories:
```
sample_product/
├── [ 2.0K]  dswx_ni.yaml
├── [ 8.0K]  expected_output
│   ├── [ 246K]  OPERA_L3_DSWx-NI_T15RWQ_20260329T111909Z_20260717T132054Z_LSAR_30_v0.4.1_B01_WTR.tif
│   ├── [ 221K]  OPERA_L3_DSWx-NI_T15RWQ_20260329T111909Z_20260717T132054Z_LSAR_30_v0.4.1_B02_BWTR.tif
│   ├── [ 404K]  OPERA_L3_DSWx-NI_T15RWQ_20260329T111909Z_20260717T132054Z_LSAR_30_v0.4.1_B03_CONF.tif
│   ├── [ 907K]  OPERA_L3_DSWx-NI_T15RWQ_20260329T111909Z_20260717T132054Z_LSAR_30_v0.4.1_B04_DIAG.tif
│   ├── [  20K]  OPERA_L3_DSWx-NI_T15RWQ_20260329T111909Z_20260717T132054Z_LSAR_30_v0.4.1_BROWSE.png
│   ├── [ 702K]  OPERA_L3_DSWx-NI_T15RXQ_20260329T111909Z_20260717T132054Z_LSAR_30_v0.4.1_B01_WTR.tif
│   ├── [ 603K]  OPERA_L3_DSWx-NI_T15RXQ_20260329T111909Z_20260717T132054Z_LSAR_30_v0.4.1_B02_BWTR.tif
│   ├── [ 1.4M]  OPERA_L3_DSWx-NI_T15RXQ_20260329T111909Z_20260717T132054Z_LSAR_30_v0.4.1_B03_CONF.tif
│   ├── [ 7.7M]  OPERA_L3_DSWx-NI_T15RXQ_20260329T111909Z_20260717T132054Z_LSAR_30_v0.4.1_B04_DIAG.tif
│   ├── [  60K]  OPERA_L3_DSWx-NI_T15RXQ_20260329T111909Z_20260717T132054Z_LSAR_30_v0.4.1_BROWSE.png
│   ├── [ 482K]  OPERA_L3_DSWx-NI_T15RYQ_20260329T111909Z_20260717T132054Z_LSAR_30_v0.4.1_B01_WTR.tif
│   ├── [ 382K]  OPERA_L3_DSWx-NI_T15RYQ_20260329T111909Z_20260717T132054Z_LSAR_30_v0.4.1_B02_BWTR.tif
│   ├── [ 1.4M]  OPERA_L3_DSWx-NI_T15RYQ_20260329T111909Z_20260717T132054Z_LSAR_30_v0.4.1_B03_CONF.tif
│   ├── [ 7.8M]  OPERA_L3_DSWx-NI_T15RYQ_20260329T111909Z_20260717T132054Z_LSAR_30_v0.4.1_B04_DIAG.tif
│   ├── [  41K]  OPERA_L3_DSWx-NI_T15RYQ_20260329T111909Z_20260717T132054Z_LSAR_30_v0.4.1_BROWSE.png
│   ├── [ 440K]  OPERA_L3_DSWx-NI_T15SWR_20260329T111909Z_20260717T132054Z_LSAR_30_v0.4.1_B01_WTR.tif
│   ├── [ 389K]  OPERA_L3_DSWx-NI_T15SWR_20260329T111909Z_20260717T132054Z_LSAR_30_v0.4.1_B02_BWTR.tif
│   ├── [ 822K]  OPERA_L3_DSWx-NI_T15SWR_20260329T111909Z_20260717T132054Z_LSAR_30_v0.4.1_B03_CONF.tif
│   ├── [ 2.8M]  OPERA_L3_DSWx-NI_T15SWR_20260329T111909Z_20260717T132054Z_LSAR_30_v0.4.1_B04_DIAG.tif
│   ├── [  40K]  OPERA_L3_DSWx-NI_T15SWR_20260329T111909Z_20260717T132054Z_LSAR_30_v0.4.1_BROWSE.png
│   ├── [ 1.0M]  OPERA_L3_DSWx-NI_T15SXR_20260329T111909Z_20260717T132054Z_LSAR_30_v0.4.1_B01_WTR.tif
│   ├── [ 940K]  OPERA_L3_DSWx-NI_T15SXR_20260329T111909Z_20260717T132054Z_LSAR_30_v0.4.1_B02_BWTR.tif
│   ├── [ 2.2M]  OPERA_L3_DSWx-NI_T15SXR_20260329T111909Z_20260717T132054Z_LSAR_30_v0.4.1_B03_CONF.tif
│   ├── [ 7.5M]  OPERA_L3_DSWx-NI_T15SXR_20260329T111909Z_20260717T132054Z_LSAR_30_v0.4.1_B04_DIAG.tif
│   ├── [  86K]  OPERA_L3_DSWx-NI_T15SXR_20260329T111909Z_20260717T132054Z_LSAR_30_v0.4.1_BROWSE.png
│   ├── [ 372K]  OPERA_L3_DSWx-NI_T15SYR_20260329T111909Z_20260717T132054Z_LSAR_30_v0.4.1_B01_WTR.tif
│   ├── [ 308K]  OPERA_L3_DSWx-NI_T15SYR_20260329T111909Z_20260717T132054Z_LSAR_30_v0.4.1_B02_BWTR.tif
│   ├── [ 1.0M]  OPERA_L3_DSWx-NI_T15SYR_20260329T111909Z_20260717T132054Z_LSAR_30_v0.4.1_B03_CONF.tif
│   ├── [ 8.0M]  OPERA_L3_DSWx-NI_T15SYR_20260329T111909Z_20260717T132054Z_LSAR_30_v0.4.1_B04_DIAG.tif
│   ├── [  33K]  OPERA_L3_DSWx-NI_T15SYR_20260329T111909Z_20260717T132054Z_LSAR_30_v0.4.1_BROWSE.png
│   ├── [ 388K]  OPERA_L3_DSWx-NI_T16RBV_20260329T111909Z_20260717T132054Z_LSAR_30_v0.4.1_B01_WTR.tif
│   ├── [ 310K]  OPERA_L3_DSWx-NI_T16RBV_20260329T111909Z_20260717T132054Z_LSAR_30_v0.4.1_B02_BWTR.tif
│   ├── [ 1.2M]  OPERA_L3_DSWx-NI_T16RBV_20260329T111909Z_20260717T132054Z_LSAR_30_v0.4.1_B03_CONF.tif
│   ├── [ 5.9M]  OPERA_L3_DSWx-NI_T16RBV_20260329T111909Z_20260717T132054Z_LSAR_30_v0.4.1_B04_DIAG.tif
│   ├── [  38K]  OPERA_L3_DSWx-NI_T16RBV_20260329T111909Z_20260717T132054Z_LSAR_30_v0.4.1_BROWSE.png
│   ├── [ 216K]  OPERA_L3_DSWx-NI_T16SBA_20260329T111909Z_20260717T132054Z_LSAR_30_v0.4.1_B01_WTR.tif
│   ├── [ 184K]  OPERA_L3_DSWx-NI_T16SBA_20260329T111909Z_20260717T132054Z_LSAR_30_v0.4.1_B02_BWTR.tif
│   ├── [ 692K]  OPERA_L3_DSWx-NI_T16SBA_20260329T111909Z_20260717T132054Z_LSAR_30_v0.4.1_B03_CONF.tif
│   ├── [ 4.1M]  OPERA_L3_DSWx-NI_T16SBA_20260329T111909Z_20260717T132054Z_LSAR_30_v0.4.1_B04_DIAG.tif
│   └── [  22K]  OPERA_L3_DSWx-NI_T16SBA_20260329T111909Z_20260717T132054Z_LSAR_30_v0.4.1_BROWSE.png
├── [   35]  input
│   ├── [ 4.0K]  ancillary
│   │   ├── [  12K]  algorithm_parameter_ni.yaml
│   │   ├── [ 1.5G]  dem.tif
│   │   ├── [  23M]  DSWx-NI_MGRS_collection_DB_0.5.sqlite
│   │   ├── [ 488M]  glad.tif
│   │   ├── [ 772M]  hand.tif
│   │   ├── [ 4.3G]  landcover.tif
│   │   ├── [ 9.4M]  MGRS_tile.sqlite
│   │   └── [ 488M]  pekel.tif
│   └── [ 4.0K]  gcov
│       ├── [ 6.1G]  NISAR_L2_PR_GCOV_016_105_A_017_4005_DHDH_A_20260329T111909_20260329T111944_X05013_N_F_J_001.h5
│       └── [ 6.4G]  NISAR_L2_PR_GCOV_016_105_A_018_4005_DHDH_A_20260329T111943_20260329T112018_X05013_N_F_J_001.h5
├── [ 120K]  None
└── [    6]  scratch

5 directories, 52 files
```

In order to execute the SAS, the input file directory, runconfig, scratch and output locations will be mounted into the container instance as Docker Volumes. To help streamline this process, we recommend making the following changes within the `calval_release` directory:

* Create a directory named `runconfig`, and copy the existing runconfig YAML file into it:
    ```
    mkdir -p <DSWX-NI_DIR>/sample_product/runconfig

    cp <DSWX-NI_DIR>/sample_product/dswx_ni.yaml <DSWX-NI_DIR>/sample_product/runconfig/dswx_ni.yaml
    ```
* Modify the copied version of the `dswx_ni.yaml` runconfig such that all paths within are absolute with respect to the container's file system. For example, the path `input/gcov/NISAR_L2_PR_GCOV_016_105_A_017_4005_DHDH_A_20260329T111909_20260329T111944_X05013_N_F_J_001.h5` should become `/home/dswx_user/input/gcov/NISAR_L2_PR_GCOV_016_105_A_017_4005_DHDH_A_20260329T111909_20260329T111944_X05013_N_F_J_001.h5` and so on...

* Create & update directory names to follow convention
    ```
    mv <DSWX-NI_DIR>/sample_product/scratch <DSWX-NI_DIR>/calval_release/scratch_dir

    mkdir -p <DSWX-NI_DIR>/calval_release/output_dir

    mv <DSWX-NI_DIR>/sample_product/input <DSWX-NI_DIR>/calval_release/input_dir
    ```

* Make sure the output and scratch directories have write permissions set
    ```
    chmod ga+w <DSWX-NI_DIR>/sample_product/output_dir/ <DSWX-NI_DIR>/sample_product/scratch_dir/
    ```

# Executing the DSWx-NI container on the sample datasets

We're now ready to execute the DSWx-NI container. Run the following the command to kick off execution with the test assets:
```
cd <DSWX-NI_DIR>

docker run --rm -u $(id -u):$(id -g) \
        -w /home/dswx_user \
        -v $(pwd)/sample_product/runconfig:/home/dswx_user/runconfig:ro \
        -v $(pwd)/sample_product/input_dir:/home/dswx_user/input:ro \
        -v $(pwd)/sample_product/output_dir:/home/dswx_user/output \
        -v $(pwd)/sample_product/scratch_dir:/home/dswx_user/scratch \
        -i --tty opera/dswx-ni:calval_0.4.1 sh -ci "dswx_ni.py /home/dswx_user/runconfig/dswx_ni.yaml \
        --log /home/dswx_user/scratch/dswx_ni_0.4.1.log"
```

Execution should complete in about xx minutes on an r6i.4xlarge instance.  Once complete, you should see ~40 files in `<DSWX-NI_DIR>/sample_product/output_dir`. Files can be categorized into sets of four GeoTIFF files sharing the same time stamps, plus a .png "browse" image (for more information see _OPERA_DSWX_NI_SAS_Design_Interface.docx_ in the _'documents'_ directory, optionally downloaded from Artifactory):
```
OPERA_L3_DSWx-NI_T15RWQ_20260329T111909Z_20260608T184301Z_LSAR_30_v0.4_B01_WTR.tif
OPERA_L3_DSWx-NI_T15RWQ_20260329T111909Z_20260608T184301Z_LSAR_30_v0.4_B02_BWTR.tif
OPERA_L3_DSWx-NI_T15RWQ_20260329T111909Z_20260608T184301Z_LSAR_30_v0.4_B03_CONF.tif
OPERA_L3_DSWx-NI_T15RWQ_20260329T111909Z_20260608T184301Z_LSAR_30_v0.4_B04_DIAG.tif
OPERA_L3_DSWx-NI_T15RWQ_20260329T111909Z_20260608T184301Z_LSAR_30_v0.4_BROWSE.png
```

With this version a log file (`dswx_ni_0.4.1.log`) is also written to the scratch_dir.  

# Running the Quality Assurance Test
There are comparison scripts available within the OPERA PGE repository. From a cloned copy of the repo, copy the following files to `<DSWX-NI_DIR>`:
```
cp <REPO DIR>/opera-sds-pge/.ci/scripts/dswx_s1/diff_dswx_files.py <DSWX-NI_DIR>
cp <REPO DIR>/opera-sds-pge/.ci/scripts/dswx_ni/dswx_comparison.py <DSWX-NI_DIR>
```
Where `<REPO DIR>` is the location containing the cloned copy of the OPERA PGE repository.

You can now perform the test by executing:
```
$ python3 <DSWX-NI_DIR>/diff_dswx_files.py <DSWX-NI_DIR>/sample_product/expected_product <DSWX-N1_DIR>/sample_product/output_dir
```             
Or if you want the results written to a text file called dswx_ni_comparison.log:
```
$ python3 <DSWX-NI_DIR>/diff_dswx_files.py <DSWX-NI_DIR>/sample_product/expected_product <DSWX-N1_DIR>/sample_product/output_dir 2>&1 | tee dswx_ni_comparison.log
```
The QA output should look similar to the following, but for each pair of output products compared:
```
Comparing files:
    file 1: sample_product/expected_output/OPERA_L3_DSWx-NI_T15RWQ_20260329T111909Z_20260717T132054Z_LSAR_30_v0.4.1_B01_WTR.tif
    file 2: sample_product/output_dir/OPERA_L3_DSWx-NI_T15RWQ_20260329T111909Z_20260722T154754Z_LSAR_30_v0.4_B01_WTR.tif
[OK]Comparing number of bands
Comparing DSWx bands...
[OK]     Band 1 - "
[OK]Comparing geotransform
[OK]Comparing projection
[OK]Comparing metadata
Comparing files:
    file 1: sample_product/expected_output/OPERA_L3_DSWx-NI_T15RWQ_20260329T111909Z_20260717T132054Z_LSAR_30_v0.4.1_B02_BWTR.tif
    file 2: sample_product/output_dir/OPERA_L3_DSWx-NI_T15RWQ_20260329T111909Z_20260722T154754Z_LSAR_30_v0.4_B02_BWTR.tif
[OK]Comparing number of bands
Comparing DSWx bands...
[OK]     Band 1 - Binary Water classification (BWTR)"
[OK]Comparing geotransform
[OK]Comparing projection
[OK]Comparing metadata
Comparing files:
    file 1: sample_product/expected_output/OPERA_L3_DSWx-NI_T15RWQ_20260329T111909Z_20260717T132054Z_LSAR_30_v0.4.1_B03_CONF.tif
    file 2: sample_product/output_dir/OPERA_L3_DSWx-NI_T15RWQ_20260329T111909Z_20260722T154754Z_LSAR_30_v0.4_B03_CONF.tif
[OK]Comparing number of bands
Comparing DSWx bands...
[OK]     Band 1 - Confidence values (CONF)"
[OK]Comparing geotransform
[OK]Comparing projection
[OK]Comparing metadata
Comparing files:
    file 1: sample_product/expected_output/OPERA_L3_DSWx-NI_T15RWQ_20260329T111909Z_20260717T132054Z_LSAR_30_v0.4.1_B04_DIAG.tif
    file 2: sample_product/output_dir/OPERA_L3_DSWx-NI_T15RWQ_20260329T111909Z_20260722T154754Z_LSAR_30_v0.4_B04_DIAG.tif
[OK]Comparing number of bands
Comparing DSWx bands...
[OK]     Band 1 - Diagnostic layer (DIAG)"
[OK]Comparing geotransform
[OK]Comparing projection
[OK]Comparing metadata
```

# Known Issues with this version

1. You should ensure you're running on AMD hardware/instance type. Otherwise, you might see failures in the QA script output.
