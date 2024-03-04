This page contains instructions for performing Acceptance Testing for the DSWx-S1 CalVal delivery from the OPERA-ADT team. These instructions assume the user has access to the JPL FN-Artifactory, and Docker is installed on their local machine. Optionally, access to the opera-dev-pge AWS machine allows for significantly faster downloads from Artifactory.

# Acquiring the DSWx-S1 Interface Docker Image

The image is currently hosted on JPL FN-Artifactory, which requires JPL VPN access and JPL credentials. You may also need to be added to the gov.nasa.jpl.opera.adt organization.

Once you have access, the container tarball delivery is available under `general/gov/nasa/jpl/opera/adt/dswx_s1/r4/calval/dockerimg_dswx_s1_calval_0.4.tar`.  Sample inputs and outputs are available under `general/gov/nasa/jpl/opera/adt/dswx_s1/r4/calval/calval_sample.zip`.  Useful background documentation is also available under `general/gov/nasa/jpl/opera/adt/dswx_s1/r4/calval/documents/`.

Download both images to a location on your local machine. This location will be referred to throughout this instructions as `<DSWX-S1_DIR>`
Note that the sample data is quite large, so the download from Artifactory can take some time. 

# Loading the image into Docker

The first step in running the DSWx-S1 image is to load it into Docker via the following command:

        docker load -i <DSWX-S1_DIR>/dockerimg_dswx_s1_calval_0.4.tar

Use the following command to verify the Docker image with the name `opera/dswx-s1` and the tag `calval_0.4` has been added to your Docker repository:
    
        docker image ls 

# Preparing the test data

Once the `calval_sample.zip` file is downloaded to your local machine, unpack it to `<DSWX-S1_DIR>`:

        cd <DSWX-S1_DIR>; unzip calval_sample.zip

This will create a `sample_data_shared` directory within `<DSWX-S1_DIR>` containing the following files/directories:

        expected_output/
        input_dir/
        output_dir/
        scratch_dir/
        dswx_s1.yaml

In order to execute the SAS, the input file directory, runconfig, scratch and output locations will be mounted into the container instance as Docker Volumes. To help streamline this process, we recommend making the following changes within the `sample_data_shared` directory:

* Create a directory named `runconfig`, and copy the existing runconfig YAML file into it:

        `mkdir -p <DSWX-S1_DIR>/sample_data/runconfig`

        `cp <DSWX-S1_DIR>/sample/dswx_s1.yaml <DSWX-S1_DIR>/sample_data/runconfig/dswx_s1.yaml`

* Modify the copied version of the `dswx_s1.yaml` runconfig such that all paths within are absolute with respect to the container's file system. For example, the path `input_dir/RTC/T114-243003-IW1` should become `/home/dswx_user/input_dir/RTC/T114-243003-IW1` and so on...

* Make sure the output and scratch directories have write permissions set

        `chmod ga+w output_dir/ scratch_dir/`

# Executing the DSWx-S1 container on the sample datasets

We're now ready to execute the DSWX-S1 Interface. Run the following the command to kick off execution with the test assets:

        docker run --rm -u $(id -u):$(id -g) \
          -w /home/dswx_user/scratch_dir \
          -v <DSWX-S1_DIR>/sample_data_shared/runconfig:/home/dswx_user/runconfig:ro \
          -v <DSWX-S1_DIR>/sample_data_shared/input_dir:/home/dswx_user/input_dir:ro \
          -v <DSWX-S1_DIR>/sample_data_shared/output_dir:/home/dswx_user/output_dir \
          -v <DSWX-S1_DIR>/sample_data_shared/scratch_dir:/home/dswx_user/scratch_dir \
          -i --tty opera/dswx-s1:calval_0.4 sh -ci "dswx_s1.py /home/dswx_user/runconfig/dswx_s1.yaml \
             --log /home/dswx_user/output_dir/dswx_s1_0.4.log"

Execution should complete in about 25 minutes.  Once complete, you should see ~45 files in <DSWX-S1_DIR>/sample_data_shared/output_dir. Files can be categorized into sets of four GeoTIFF files sharing the same time stamps, plus a .png "browse" image (for more information see _OPERA_DSWX_S1_SAS_Design_Doc_IF.docx_ in the _'documents'_ directory, optionally downloaded from Artifactory):

          OPERA_L3_DSWx-S1_T44UNA_20231213T121200Z_20240304T191211Z_S1A_30_v0.1_B01_WTR.tif
          OPERA_L3_DSWx-S1_T44UNA_20231213T121200Z_20240304T191211Z_S1A_30_v0.1_B02_BWTR.tif
          OPERA_L3_DSWx-S1_T44UNA_20231213T121200Z_20240304T191211Z_S1A_30_v0.1_B03_CONF.tif
          OPERA_L3_DSWx-S1_T44UNA_20231213T121200Z_20240304T191211Z_S1A_30_v0.1_B04_DIAG.tif
          OPERA_L3_DSWx-S1_T44UNA_20231213T121200Z_20240304T191211Z_S1A_30_v0.1_BROWSE.png

With this version a log file (dswx_s1_0.4.log) is also written to the output_dir.  

# Running the Quality Assurance Test
There are comparison scripts available within the OPERA PGE repository. From a cloned copy of the repo, copy the following files to `<DSWX-S1_DIR>`:

    cp <REPO DIR>/opera-sds-pge/.ci/scripts/dswx_s1/diff_dswx_files.py <DSWX-S1_DIR>
    cp <REPO DIR>/opera-sds-pge/.ci/scripts/dswx_s1/dswx_comparison.py <DSWX-S1_DIR>

Where `<REPO DIR>` is the location containing the cloned copy of the OPERA PGE repository.

You can now perform the test by executing:

             $ python3 <DSWX-S1_DIR>/diff_dswx_files.py <DSWX-S1_DIR>/sample_data_shared/expected_output <DSWX-S1_DIR>/sample_data_shared/output_dir
                
Or if you want the results written to a text file called result.log:

             $ python3 <DSWX-S1_DIR>/diff_dswx_files.py <DSWX-S1_DIR>/sample_data_shared/expected_output <DSWX-S1_DIR>/sample_data_shared/output_dir 2>&1 results.log

The QA output should look similar to the following, but for each pair of output products compared:

    Comparing files:
        file 1: ./output_dir/OPERA_L3_DSWx-S1_T44UNA_20231213T121200Z_20240304T191211Z_S1A_30_v0.1_B01_WTR.tif
        file 2: ./expected_output/OPERA_L3_DSWx-S1_T44UNA_20231213T121200Z_20240301T193946Z_S1A_30_v0.1_B01_WTR.tif
    [OK]Comparing number of bands
    Comparing DSWx bands...
    [OK]     Band 1 - Water classification (WTR)"
    [OK]Comparing geotransform
    [OK]Comparing projection
    [OK]Comparing metadata
    ...

# Known Issues with this version

1. The CalVal SAS software hardcodes the current directory ('.') as the scratch directory in the following lines:

https://github.com/opera-adt/DSWX-SAR/blob/main/src/dswx_sar/refine_with_bimodality.py#L1501
https://github.com/opera-adt/DSWX-SAR/blob/main/src/dswx_sar/refine_with_bimodality.py#L1524

This can cause permission issues as the default working directory (/home/dswx_user) does not have write permissions.

2. On running the above tests on opera-dev-pge (c6i.2xlarge), the following FAILs were observed:

```
Comparing files:
    file 1: ./output_dir/OPERA_L3_DSWx-S1_T44UPA_20231213T121200Z_20240304T191211Z_S1A_30_v0.1_B01_WTR.tif
    file 2: ./expected_output/OPERA_L3_DSWx-S1_T44UPA_20231213T121200Z_20240301T193946Z_S1A_30_v0.1_B01_WTR.tif
Comparing DSWx bands...
[FAIL]     Band 1 - Water classification (WTR)"
            * input 1 has value "0" in position (x: 3521, y: 2990) whereas input 2 has value "1" in the same position.

Comparing files:
    file 1: ./output_dir/OPERA_L3_DSWx-S1_T44UPA_20231213T121200Z_20240304T191211Z_S1A_30_v0.1_B02_BWTR.tif
    file 2: ./expected_output/OPERA_L3_DSWx-S1_T44UPA_20231213T121200Z_20240301T193946Z_S1A_30_v0.1_B02_BWTR.tif
Comparing DSWx bands...
[FAIL]     Band 1 - Binary Water classification (BWTR)"
            * input 1 has value "0" in position (x: 3521, y: 2990) whereas input 2 has value "1" in the same position.

Comparing files:
    file 1: ./output_dir/OPERA_L3_DSWx-S1_T44UPA_20231213T121200Z_20240304T191211Z_S1A_30_v0.1_B03_CONF.tif
    file 2: ./expected_output/OPERA_L3_DSWx-S1_T44UPA_20231213T121200Z_20240301T193946Z_S1A_30_v0.1_B03_CONF.tif
Comparing DSWx bands...
[FAIL]     Band 1 - Confidence values (CONF)"
            * input 1 has value "0" in position (x: 3521, y: 2990) whereas input 2 has value "1" in the same position.

Comparing files:
    file 1: ./output_dir/OPERA_L3_DSWx-S1_T44UPA_20231213T121200Z_20240304T191211Z_S1A_30_v0.1_B04_DIAG.tif
    file 2: ./expected_output/OPERA_L3_DSWx-S1_T44UPA_20231213T121200Z_20240301T193946Z_S1A_30_v0.1_B04_DIAG.tif
Comparing DSWx bands...
[FAIL]     Band 1 - Diagnostic layer (DIAG)"
            * input 1 has value "24" in position (x: 566, y: 288) whereas input 2 has value "23" in the same position.

Comparing files:
    file 1: ./output_dir/OPERA_L3_DSWx-S1_T44UPV_20231213T121200Z_20240304T191211Z_S1A_30_v0.1_B01_WTR.tif
    file 2: ./expected_output/OPERA_L3_DSWx-S1_T44UPV_20231213T121200Z_20240301T193946Z_S1A_30_v0.1_B01_WTR.tif
Comparing DSWx bands...
[FAIL]     Band 1 - Water classification (WTR)"
            * input 1 has value "0" in position (x: 2444, y: 9) whereas input 2 has value "1" in the same position.

Comparing files:
    file 1: ./output_dir/OPERA_L3_DSWx-S1_T44UPV_20231213T121200Z_20240304T191211Z_S1A_30_v0.1_B02_BWTR.tif
    file 2: ./expected_output/OPERA_L3_DSWx-S1_T44UPV_20231213T121200Z_20240301T193946Z_S1A_30_v0.1_B02_BWTR.tif
Comparing DSWx bands...
[FAIL]     Band 1 - Binary Water classification (BWTR)"
            * input 1 has value "0" in position (x: 2444, y: 9) whereas input 2 has value "1" in the same position.

Comparing files:
    file 1: ./output_dir/OPERA_L3_DSWx-S1_T44UPV_20231213T121200Z_20240304T191211Z_S1A_30_v0.1_B03_CONF.tif
    file 2: ./expected_output/OPERA_L3_DSWx-S1_T44UPV_20231213T121200Z_20240301T193946Z_S1A_30_v0.1_B03_CONF.tif
Comparing DSWx bands...
[FAIL]     Band 1 - Confidence values (CONF)"
            * input 1 has value "0" in position (x: 2444, y: 9) whereas input 2 has value "1" in the same position.

Comparing files:
    file 1: ./output_dir/OPERA_L3_DSWx-S1_T44UPV_20231213T121200Z_20240304T191211Z_S1A_30_v0.1_B04_DIAG.tif
    file 2: ./expected_output/OPERA_L3_DSWx-S1_T44UPV_20231213T121200Z_20240301T193946Z_S1A_30_v0.1_B04_DIAG.tif
Comparing DSWx bands...
[FAIL]     Band 1 - Diagnostic layer (DIAG)"
            * input 1 has value "44" in position (x: 1560, y: 0) whereas input 2 has value "43" in the same position.

Comparing files:
    file 1: ./output_dir/OPERA_L3_DSWx-S1_T44UQA_20231213T121200Z_20240304T191211Z_S1A_30_v0.1_B01_WTR.tif
    file 2: ./expected_output/OPERA_L3_DSWx-S1_T44UQA_20231213T121200Z_20240301T193946Z_S1A_30_v0.1_B01_WTR.tif
Comparing DSWx bands...
[FAIL]     Band 1 - Water classification (WTR)"
            * input 1 has value "0" in position (x: 415, y: 2945) whereas input 2 has value "1" in the same position.

Comparing files:
    file 1: ./output_dir/OPERA_L3_DSWx-S1_T44UQA_20231213T121200Z_20240304T191211Z_S1A_30_v0.1_B02_BWTR.tif
    file 2: ./expected_output/OPERA_L3_DSWx-S1_T44UQA_20231213T121200Z_20240301T193946Z_S1A_30_v0.1_B02_BWTR.tif
Comparing DSWx bands...
[FAIL]     Band 1 - Binary Water classification (BWTR)"
            * input 1 has value "0" in position (x: 415, y: 2945) whereas input 2 has value "1" in the same position.

Comparing files:
    file 1: ./output_dir/OPERA_L3_DSWx-S1_T44UQA_20231213T121200Z_20240304T191211Z_S1A_30_v0.1_B03_CONF.tif
    file 2: ./expected_output/OPERA_L3_DSWx-S1_T44UQA_20231213T121200Z_20240301T193946Z_S1A_30_v0.1_B03_CONF.tif
Comparing DSWx bands...
[FAIL]     Band 1 - Confidence values (CONF)"
            * input 1 has value "0" in position (x: 3091, y: 174) whereas input 2 has value "6" in the same position.

Comparing files:
    file 1: ./output_dir/OPERA_L3_DSWx-S1_T44UQA_20231213T121200Z_20240304T191211Z_S1A_30_v0.1_B04_DIAG.tif
    file 2: ./expected_output/OPERA_L3_DSWx-S1_T44UQA_20231213T121200Z_20240301T193946Z_S1A_30_v0.1_B04_DIAG.tif
Comparing DSWx bands...
[FAIL]     Band 1 - Diagnostic layer (DIAG)"
            * input 1 has value "30" in position (x: 3516, y: 0) whereas input 2 has value "31" in the same position.

Comparing files:
    file 1: ./output_dir/OPERA_L3_DSWx-S1_T44UQV_20231213T121200Z_20240304T191211Z_S1A_30_v0.1_B01_WTR.tif
    file 2: ./expected_output/OPERA_L3_DSWx-S1_T44UQV_20231213T121200Z_20240301T193946Z_S1A_30_v0.1_B01_WTR.tif
Comparing DSWx bands...
[FAIL]     Band 1 - Water classification (WTR)"
            * input 1 has value "0" in position (x: 42, y: 102) whereas input 2 has value "1" in the same position.

Comparing files:
    file 1: ./output_dir/OPERA_L3_DSWx-S1_T44UQV_20231213T121200Z_20240304T191211Z_S1A_30_v0.1_B02_BWTR.tif
    file 2: ./expected_output/OPERA_L3_DSWx-S1_T44UQV_20231213T121200Z_20240301T193946Z_S1A_30_v0.1_B02_BWTR.tif
Comparing DSWx bands...
[FAIL]     Band 1 - Binary Water classification (BWTR)"
            * input 1 has value "0" in position (x: 42, y: 102) whereas input 2 has value "1" in the same position.

Comparing files:
    file 1: ./output_dir/OPERA_L3_DSWx-S1_T44UQV_20231213T121200Z_20240304T191211Z_S1A_30_v0.1_B03_CONF.tif
    file 2: ./expected_output/OPERA_L3_DSWx-S1_T44UQV_20231213T121200Z_20240301T193946Z_S1A_30_v0.1_B03_CONF.tif
Comparing DSWx bands...
[FAIL]     Band 1 - Confidence values (CONF)"
            * input 1 has value "0" in position (x: 42, y: 102) whereas input 2 has value "1" in the same position.

Comparing files:
    file 1: ./output_dir/OPERA_L3_DSWx-S1_T44UQV_20231213T121200Z_20240304T191211Z_S1A_30_v0.1_B04_DIAG.tif
    file 2: ./expected_output/OPERA_L3_DSWx-S1_T44UQV_20231213T121200Z_20240301T193946Z_S1A_30_v0.1_B04_DIAG.tif
Comparing DSWx bands...
[FAIL]     Band 1 - Diagnostic layer (DIAG)"
            * input 1 has value "42" in position (x: 67, y: 0) whereas input 2 has value "43" in the same position.

Comparing files:
    file 1: ./output_dir/OPERA_L3_DSWx-S1_T45UUQ_20231213T121200Z_20240304T191211Z_S1A_30_v0.1_B01_WTR.tif
    file 2: ./expected_output/OPERA_L3_DSWx-S1_T45UUQ_20231213T121200Z_20240301T193946Z_S1A_30_v0.1_B01_WTR.tif
Comparing DSWx bands...
[FAIL]     Band 1 - Water classification (WTR)"
            * input 1 has value "0" in position (x: 20, y: 1499) whereas input 2 has value "1" in the same position.

Comparing files:
    file 1: ./output_dir/OPERA_L3_DSWx-S1_T45UUQ_20231213T121200Z_20240304T191211Z_S1A_30_v0.1_B02_BWTR.tif
    file 2: ./expected_output/OPERA_L3_DSWx-S1_T45UUQ_20231213T121200Z_20240301T193946Z_S1A_30_v0.1_B02_BWTR.tif
Comparing DSWx bands...
[FAIL]     Band 1 - Binary Water classification (BWTR)"
            * input 1 has value "0" in position (x: 20, y: 1499) whereas input 2 has value "1" in the same position.

Comparing files:
    file 1: ./output_dir/OPERA_L3_DSWx-S1_T45UUQ_20231213T121200Z_20240304T191211Z_S1A_30_v0.1_B03_CONF.tif
    file 2: ./expected_output/OPERA_L3_DSWx-S1_T45UUQ_20231213T121200Z_20240301T193946Z_S1A_30_v0.1_B03_CONF.tif
Comparing DSWx bands...
[FAIL]     Band 1 - Confidence values (CONF)"
            * input 1 has value "0" in position (x: 72, y: 1310) whereas input 2 has value "6" in the same position.

Comparing files:
    file 1: ./output_dir/OPERA_L3_DSWx-S1_T45UUQ_20231213T121200Z_20240304T191211Z_S1A_30_v0.1_B04_DIAG.tif
    file 2: ./expected_output/OPERA_L3_DSWx-S1_T45UUQ_20231213T121200Z_20240301T193946Z_S1A_30_v0.1_B04_DIAG.tif
Comparing DSWx bands...
[FAIL]     Band 1 - Diagnostic layer (DIAG)"
            * input 1 has value "52" in position (x: 126, y: 85) whereas input 2 has value "51" in the same position.

Comparing files:
    file 1: ./output_dir/OPERA_L3_DSWx-S1_T45UUR_20231213T121200Z_20240304T191211Z_S1A_30_v0.1_B01_WTR.tif
    file 2: ./expected_output/OPERA_L3_DSWx-S1_T45UUR_20231213T121200Z_20240301T193946Z_S1A_30_v0.1_B01_WTR.tif
Comparing DSWx bands...
[FAIL]     Band 1 - Water classification (WTR)"
            * input 1 has value "0" in position (x: 2797, y: 1011) whereas input 2 has value "1" in the same position.

Comparing files:
    file 1: ./output_dir/OPERA_L3_DSWx-S1_T45UUR_20231213T121200Z_20240304T191211Z_S1A_30_v0.1_B02_BWTR.tif
    file 2: ./expected_output/OPERA_L3_DSWx-S1_T45UUR_20231213T121200Z_20240301T193946Z_S1A_30_v0.1_B02_BWTR.tif
Comparing DSWx bands...
[FAIL]     Band 1 - Binary Water classification (BWTR)"
            * input 1 has value "0" in position (x: 2797, y: 1011) whereas input 2 has value "1" in the same position.

Comparing files:
    file 1: ./output_dir/OPERA_L3_DSWx-S1_T45UUR_20231213T121200Z_20240304T191211Z_S1A_30_v0.1_B03_CONF.tif
    file 2: ./expected_output/OPERA_L3_DSWx-S1_T45UUR_20231213T121200Z_20240301T193946Z_S1A_30_v0.1_B03_CONF.tif
Comparing DSWx bands...
[FAIL]     Band 1 - Confidence values (CONF)"
            * input 1 has value "5" in position (x: 2546, y: 31) whereas input 2 has value "6" in the same position.

Comparing files:
    file 1: ./output_dir/OPERA_L3_DSWx-S1_T45UUR_20231213T121200Z_20240304T191211Z_S1A_30_v0.1_B04_DIAG.tif
    file 2: ./expected_output/OPERA_L3_DSWx-S1_T45UUR_20231213T121200Z_20240301T193946Z_S1A_30_v0.1_B04_DIAG.tif
Comparing DSWx bands...
[FAIL]     Band 1 - Diagnostic layer (DIAG)"
            * input 1 has value "61" in position (x: 2908, y: 0) whereas input 2 has value "62" in the same position.

Comparing files:
    file 1: ./output_dir/OPERA_L3_DSWx-S1_T45UVQ_20231213T121200Z_20240304T191211Z_S1A_30_v0.1_B01_WTR.tif
    file 2: ./expected_output/OPERA_L3_DSWx-S1_T45UVQ_20231213T121200Z_20240301T193946Z_S1A_30_v0.1_B01_WTR.tif
Comparing DSWx bands...
[FAIL]     Band 1 - Water classification (WTR)"
            * input 1 has value "0" in position (x: 1434, y: 94) whereas input 2 has value "1" in the same position.

Comparing files:
    file 1: ./output_dir/OPERA_L3_DSWx-S1_T45UVQ_20231213T121200Z_20240304T191211Z_S1A_30_v0.1_B02_BWTR.tif
    file 2: ./expected_output/OPERA_L3_DSWx-S1_T45UVQ_20231213T121200Z_20240301T193946Z_S1A_30_v0.1_B02_BWTR.tif
Comparing DSWx bands...
[FAIL]     Band 1 - Binary Water classification (BWTR)"
            * input 1 has value "0" in position (x: 1434, y: 94) whereas input 2 has value "1" in the same position.

Comparing files:
    file 1: ./output_dir/OPERA_L3_DSWx-S1_T45UVQ_20231213T121200Z_20240304T191211Z_S1A_30_v0.1_B03_CONF.tif
    file 2: ./expected_output/OPERA_L3_DSWx-S1_T45UVQ_20231213T121200Z_20240301T193946Z_S1A_30_v0.1_B03_CONF.tif
Comparing DSWx bands...
[FAIL]     Band 1 - Confidence values (CONF)"
            * input 1 has value "0" in position (x: 1458, y: 89) whereas input 2 has value "5" in the same position.

Comparing files:
    file 1: ./output_dir/OPERA_L3_DSWx-S1_T45UVQ_20231213T121200Z_20240304T191211Z_S1A_30_v0.1_B04_DIAG.tif
    file 2: ./expected_output/OPERA_L3_DSWx-S1_T45UVQ_20231213T121200Z_20240301T193946Z_S1A_30_v0.1_B04_DIAG.tif
Comparing DSWx bands...
[FAIL]     Band 1 - Diagnostic layer (DIAG)"
            * input 1 has value "27" in position (x: 1132, y: 0) whereas input 2 has value "28" in the same position.

Comparing files:
    file 1: ./output_dir/OPERA_L3_DSWx-S1_T45UVR_20231213T121200Z_20240304T191211Z_S1A_30_v0.1_B01_WTR.tif
    file 2: ./expected_output/OPERA_L3_DSWx-S1_T45UVR_20231213T121200Z_20240301T193946Z_S1A_30_v0.1_B01_WTR.tif
Comparing DSWx bands...
[FAIL]     Band 1 - Water classification (WTR)"
            * input 1 has value "0" in position (x: 1434, y: 3428) whereas input 2 has value "1" in the same position.

Comparing files:
    file 1: ./output_dir/OPERA_L3_DSWx-S1_T45UVR_20231213T121200Z_20240304T191211Z_S1A_30_v0.1_B02_BWTR.tif
    file 2: ./expected_output/OPERA_L3_DSWx-S1_T45UVR_20231213T121200Z_20240301T193946Z_S1A_30_v0.1_B02_BWTR.tif
Comparing DSWx bands...
[FAIL]     Band 1 - Binary Water classification (BWTR)"
            * input 1 has value "0" in position (x: 1434, y: 3428) whereas input 2 has value "1" in the same position.

Comparing files:
    file 1: ./output_dir/OPERA_L3_DSWx-S1_T45UVR_20231213T121200Z_20240304T191211Z_S1A_30_v0.1_B03_CONF.tif
    file 2: ./expected_output/OPERA_L3_DSWx-S1_T45UVR_20231213T121200Z_20240301T193946Z_S1A_30_v0.1_B03_CONF.tif
Comparing DSWx bands...
[FAIL]     Band 1 - Confidence values (CONF)"
            * input 1 has value "0" in position (x: 57, y: 1137) whereas input 2 has value "6" in the same position.

Comparing files:
    file 1: ./output_dir/OPERA_L3_DSWx-S1_T45UVR_20231213T121200Z_20240304T191211Z_S1A_30_v0.1_B04_DIAG.tif
    file 2: ./expected_output/OPERA_L3_DSWx-S1_T45UVR_20231213T121200Z_20240301T193946Z_S1A_30_v0.1_B04_DIAG.tif
Comparing DSWx bands...
[FAIL]     Band 1 - Diagnostic layer (DIAG)"
            * input 1 has value "2" in position (x: 759, y: 205) whereas input 2 has value "3" in the same position.
```
