This page contains instructions for performing Acceptance Testing for the DISP-S1 Beta delivery from the OPERA-ADT team. These instructions assume the user has access to the JPL FN-Artifactory, and has Docker installed on their local machine.

# Acquiring the DISP-S1 Beta Docker Image

The image is currently hosted on JPL FN-Artifactory, which requires JPL VPN access and JPL credentials. You may also need to be added to the gov.nasa.jpl.opera.adt organization.

Once you have access, the container tarball delivery is available under `general/gov/nasa/jpl/opera/adt/disp_s1/r3/dockerimg_disp_s1_beta.tar`
. Sample inputs and outputs are also available under `general/gov/nasa/jpl/opera/adt/disp_s1/r3/delivery_data_small.tar`.  (Note, the delivery_data_full.tar should not be used with the AT due to long runtime). 

Documentation for the delivery is under general/gov/nasa/jpl/opera/adt/disp_s1/r3/documents/

Download both images to a location on your local machine. This location will be referred to throughout this instructions as `<DISP_S1_DIR>`
Note that the sample data is almost 4 gigabytes, so the download from AF may take some time. 

# Loading the image into Docker

The first step in running the DISP-S1 image is to load it into Docker via the following command:

    docker load -i <DISP_S1_DIR>/dockerimg_disp_s1_beta.tar

This should add the Docker image to your local repository with the name `opera/disp_s1` and the tag `0.2`. 

# Preparing the test data

Once the `delivery_data_small.tar` file is downloaded to your local machine, unpack it to `<DISP_S1_DIR>`:

    tar -xvf delivery_data_small.tar

This will create a `delivery_data_small` directory within `<DISP_S1_DIR>` containing the following directories:

* config_files/
* dynamic_ancillary_files/
   * average_coherence/
   * ionosphere_files/
   * ps_files/
   * static_layers/
   * troposphere_files/
   * dem.tif
   * watermask.flg.aux
   * watermask.flg.rsc
* golden_output/
   * forward/
      * compressed_slcs/
   * historical/
      * compressed_slcs/
* input_slcs/
* delivery_data_small.tar

In order to execute the SAS, the input file directory, runconfig and an output location will be mounted into container instance as Docker Volumes. To help streamline this process, we recommend making the following changes to the `delivery_data_small` directory:

1. Rename the `delivery_2_beta` directory to `test_datasets`

    `mv <DSWx_DIR>/delivery_2_beta <DSWx_DIR>/test_datasets` 

2. Create a directory named `runconfig` within each dataset directory, and move the existing runconfig YAML file into them:

    `mkdir -p <DSWx_DIR>/test_datasets/{l30_greenland|s30_louisiana}/runconfig`

    `mv <DSWx_DIR>/test_datasets/{l30_greenland|s30_louisiana}/dswx_hls.yaml <DSWx_DIR>/test_datasets/{l30_greenland|s30_louisiana}/runconfig`


