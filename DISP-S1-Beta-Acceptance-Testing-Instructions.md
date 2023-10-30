This page contains instructions for performing Acceptance Testing for the CSLC-S1 Beta delivery from the OPERA-ADT team. These instructions assume the user has access to the JPL FN-Artifactory, and has Docker installed on their local machine.
[Acquiring the CSLC-S1 Beta Docker Image](https://github.com/nasa/opera-sds-pge/wiki/CSLC-S1-Beta-Acceptance-Testing-Instructions#acquiring-the-cslc-s1-beta-docker-image)

The image is currently hosted on JPL FN-Artifactory, which requires JPL VPN access and JPL credentials. You may also need to be added to the gov.nasa.jpl.opera.adt organization.

Once you have access, the container tarball delivery is available under general/gov/nasa/jpl/opera/adt/cslc_s1/r3/beta/dockerimg_cslc_s1_beta_0.1.tar. Sample inputs and outputs are also available under general/gov/nasa/jpl/opera/adt/cslc_s1/r3/beta/delivery_cslc_s1_beta_0.1.zip.

Download both images to a location on your local machine. This location will be referred to throughout this instructions as <CSLC_DIR> Note that the sample data is quite large, so the download from AF can take some time.
