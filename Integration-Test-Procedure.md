# Procedure
## How to Construct a test data archive
The test data tarball should be obtained from Artifactory and used as-is if possible in the integration test. The rational for not modifying the test data archive is to avoid the risk of invalidating the test data.

For example, the current DSWX integration test uses the following test data archive:

https://artifactory-fn.jpl.nasa.gov:443/artifactory/general/gov/nasa/jpl/opera/adt/r2.1/mid_may_2022/delivery_2.1_mid_may.zip

## How to Construct test yaml files
The test yaml file should be designed to run the PGE using the test data as it exists inside the test data archive, once extracted.

The paths used in the yaml must match the paths which are mounted in the running docker container.

The current DSWX integration test uses the following run command, and so the yaml file should reference the mounted directories:

`
       docker run --rm -u $UID:$(id -g) -v $(pwd):/home/conda/runconfig:ro \
                     -v $data_dir/input_dir:/home/conda/input_dir:ro \
                     -v $output_dir:/home/conda/output_dir \
                     -v $scratch_dir:/home/conda/scratch_dir \
                     ${PGE_IMAGE}:${TAG} --file /home/conda/runconfig/$runconfig_filename
`

## How to update in S3
The test tarball and yaml file need to be uploaded to the S3 bucket.

The following commands can be used to add test data and a test yaml file to the s3 bucket:

`aws s3 cp delivery_2.1_mid_may.zip s3://operasds-dev-pge/dswx_hls/`

`aws s3 cp opera_pge_dswx_hls_delivery_2.1_mid_may_runconfig.yaml s3://operasds-dev-pge/dswx_hls/`

# Execution
The DSWX integration test can be run from the command line on opera-dev-pge by setting $DOCKER_TAG to match the tag of the opera_pge/dswx_hls image name and executing the following:
 
`.ci/scripts/test_int_dswx_hls.sh --tag $DOCKER_TAG --testdata delivery_2.1_mid_may.zip --runconfig opera_pge_dswx_hls_delivery_2.1_mid_may_runconfig.yaml`

