# Procedure
## How to Construct a test data archive
The test data tarball should be obtained from Artifactory and used as-is if possible in the integration test. The rational for not modifying the test data archive is to avoid the risk of invalidating the test data.

For example, the current DSWX integration test uses the following test data archive:

https://artifactory-fn.jpl.nasa.gov:443/artifactory/general/gov/nasa/jpl/opera/adt/r2.1/mid_may_2022/delivery_2.1_mid_may.zip

## How to Construct test yaml files
The test yaml file should be designed to run the PGE using the test data as it exists inside the test data archive, once extracted.

## How to update in S3
The test tarball and yaml file need to be uploaded to the S3 bucket.

`aws s3 cp <test data tarball> s3://operasds-dev-pge/dswx_hls/`

`aws s3 cp <yaml file> s3://operasds-dev-pge/dswx_hls/`

