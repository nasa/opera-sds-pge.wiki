This page contains instructions for performing Acceptance Testing for the DSWx-S1 Interface delivery from the OPERA-ADT team. These instructions assume the user has access to the JPL FN-Artifactory, and has Docker installed on their local machine. Optionally, access to the opera-pge-ci-ol8 AWS machine allows for significantly faster downloads from Artifactory.

# Acquiring the CSLC-S1 Interface Docker Image

The image is currently hosted on JPL FN-Artifactory, which requires JPL VPN access and JPL credentials. You may also need to be added to the gov.nasa.jpl.opera.adt organization.

Once you have access, the container tarball delivery is available under `general/gov/nasa/jpl/opera/adt/dswx_s1/r1/interface/dockerimg_dswx_s1_interface_0.1.tar`. Sample inputs and outputs are also available under `general/gov/nasa/jpl/opera/adt/dswx_s1/r1/interface/interface_share.zip`.

Download both images to a location on your local machine. This location will be referred to throughout this instructions as `<DSWX-S1_DIR>`
Note that the sample data is quite large, so the download from Artifactory can take some time. 

# Loading the image into Docker

The first step in running the DSWX-S1 image is to load it into Docker via the following command:

    docker load -i <DSWX-S1_DIR>/dockerimg_dswx_s1_interface_0.1.tar

Use the following command to verify the Docker image with the name `opera/dswx_s1` and the tag `interface_0.1` has been added to your Docker repository:
    
    docker image ls 

# Preparing the test data

Once the `interface_share.zip` file is downloaded to your local machine, unpack it to `<DSWX-S1_DIR>`:

    cd <DSWX-S1_DIR>; unzip interface_share.zip

This will create a `interface_share` directory within `<DSWX-S1_DIR>` containing the following files/directories:

* expected_output/
* input_data/
* output_dir/
* scratch/
* dswx_s1.yaml

In order to execute the SAS, the input file directory, runconfig, scratch and output locations will be mounted into the container instance as Docker Volumes. To help streamline this process, we recommend making the following changes within the `interface_share` directory:

* Create a directory named `runconfig`, and copy the existing runconfig YAML file into it:

    `mkdir -p <DSWX-S1_DIR>/interface_share/runconfig`

    `cp <DSWX-S1_DIR>/interface_share/dswx_s1.yaml <DSWX-S1_DIR>/interface_share/runconfig/dswx_s1.yaml`

* Make sure the output and scratch directories have write permissions set

    `chmod ga+w output_dir/ scratch/`

# Executing the DSWX-S container on the sample datasets

We're now ready to execute the DSWX-S1 Interface. Run the following the command to kick off execution with the test assets:

    docker run --rm -u $(id -u):$(id -g) \
      -v <DSWX-S1_DIR>/interface_share/runconfig:/home/conda/runconfig:ro \
      -v <DSWX-S1_DIR>/interface_share/input_data:/home/conda/input_data:ro \
      -v <DSWX-S1_DIR>/interface_share/output_dir:/home/conda/output_dir \
      -v <DSWX-S1_DIR>/interface_share/scratch:/home/conda/scratch \
      -i --tty opera/dswx-s1:interface_0.1 sh -ci "python3 dswx-s1-0.1.0/src/dswx_sar/dswx_s1.py runconfig/dswx_s1_test.yaml \
         --log output_dir/dswx_s1_test.log"




