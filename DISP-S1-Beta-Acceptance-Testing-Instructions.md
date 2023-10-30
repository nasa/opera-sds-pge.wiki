This page contains instructions for performing Acceptance Testing for the DISP-S1 Beta delivery from the OPERA-ADT team. These instructions assume the user has access to the JPL FN-Artifactory, and has Docker installed on their local machine.

# Acquiring the DISP-S1 Beta Docker Image

The image is currently hosted on JPL FN-Artifactory, which requires JPL VPN access and JPL credentials. You may also need to be added to the gov.nasa.jpl.opera.adt organization.

Once you have access, the container tarball delivery is available under `general/gov/nasa/jpl/opera/adt/disp_s1/r3/dockerimg_disp_s1_beta.tar`
. Sample inputs and outputs are also available under `general/gov/nasa/jpl/opera/adt/disp_s1/r3/delivery_data_small.tar`.  (Note, the delivery_data_full.tar should not be used with the AT due to long runtime). 

Documentation for the delivery is under general/gov/nasa/jpl/opera/adt/disp_s1/r3/documents/

Download both images to a location on your local machine. This location will be referred to throughout this instructions as `<DISP_S1_DIR>`
Note that the sample data is almost 4 gigabytes, so the download from AF may take some time. 


# Loading the image into Docker

The first step in running the CSLC-S1 image is to load it into Docker via the following command:

    docker load -i <DISP_S1_DIR>/dockerimg_disp_s1_beta.tar

This should add the Docker image to your local repository with the name `opera/disp_s1` and the tag `beta_0.1`. 



