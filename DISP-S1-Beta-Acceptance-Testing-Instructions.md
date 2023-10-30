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

In order to execute the SAS, the input file directory, runconfig, scratch and output locations will be mounted into the container instance as Docker Volumes. To help streamline this process, we recommend making the following changes within the `delivery_data_small` directory:

    Rename the 'config_files' directory 'runconfig'

    mv  <DISP_S1_DIR>/delivery_data_small/config_files/ <DISP_S1_DIR>/delivery_data_small/runconfig/ 

# Executing the DSWx-HLS container on the sample datasets

We're now ready to execute the DISP-S1 Beta. Run the following the command to kick off execution with the test assets:

    docker run --rm -u $UID:$(id -g) \
      -w /home/compass_user \
      -v <DISP_S1_DIR>/delivery_data_small/runconfig:/home/compass_user/runconfig:ro \
      -v <DISP_S1_DIR>//delivery_data_small/input_data:/home/compass_user/input_data:ro \
      -v <DISP_S1_DIR>/delivery_data_small/output_s1_cslc:/home/compass_user/output_s1_cslc \
      -v <DISP_S1_DIR>/delivery_data_small/scratch_s1_cslc:/home/compass_user/scratch_s1_cslc \
      -i --tty opera/disp_s1:02 s1_disp.py /home/compass_user/runconfig/runconfig_disp_beta.yaml




