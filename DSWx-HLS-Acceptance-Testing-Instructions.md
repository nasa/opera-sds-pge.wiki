This page contains instructions for performing Acceptance Testing for the DSWx-HLS interface delivery from the OPERA-ADT team. These instructions assume the user has access to the JPL FN-Artifactory, and has Docker installed on their local machine.

# Acquiring the DSWx-HLS Interface Docker Image

The image is currently hosted on FN-Artifactory, which requires JPL VPN access and JPL credentials. You may also need to be added to the gov.nasa.jpl.opera.adt organization.

Once you have access, the container tarball delivery is available under `general/gov/nasa/jpl/opera/adt/r1/interface/dockerimg_dswx_hls_interface.tar`. Sample inputs and outputs are also available under `general/gov/nasa/jpl/opera/adt/r1/interface/test_datasets.tar.gz`.

Download both images to a location on your local machine. This location will be referred to throughout this instructions as `<DSWx Dir>`

# Loading the image into Docker

The first step in running the DSWx-HLS image is to load it into Docker via the following command:

`docker load -i <DSWx Dir>/dockerimg_dswx_hls_interface.tar`