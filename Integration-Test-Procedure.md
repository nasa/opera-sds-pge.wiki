## Running _'test\_int\_\<pge\>.sh'_ scripts on _opera-pge-ci_ and _opera-dev-pge_.
## Setup

* Log on to _opera-pge-ci_ or _opera-dev-pge_.
* Use the _'docker images'_ command to see if there is an existing image you can use.
* If no images exists follow the steps in the [Building PGE Container Images](https://github.com/nasa/opera-sds-pge/wiki/Building-PGE-Container-Images) to add an image.

## Script setup of temporary directory content
* When the _test\_int\_\<pge\>.sh_ script calls the _test_int_setup_test_data()_ function, _aws s3 cp_ commands are used to setup the following test directories and files (this example happens to be for _'cslc_s1'_):

      drwxr-xr-x  3 <user> cloud-user    24 Sep 12 21:41 delivery_cslc_s1_final_0.5.1_expected_input_data
      drwxr-xr-x  4 <user> cloud-user    75 Sep 12 21:46 delivery_cslc_s1_final_0.5.1_expected_output
      drwxrwxr-x 12 <user> cloud-user  4096 Feb 27 04:06 output_cslc_s1
      drwxrwxr-x 12 <user> cloud-user  4096 Feb 27 04:59 output_cslc_s1_static
      drwxrwxr-x  2 <user> cloud-user   131 Feb 27 03:47 runconfig
      drwxrwxrwx  2 <user> cloud-user     6 Feb 27 03:47 scratch_cslc_s1
      -rw-rw-r--  1 <user> cloud-user 11814 Sep 12 21:59 validate_product.py

## Running an integration test shell script
* If it does not already exist; use the _mkdir \<temp dir name\>_ command to create a temporary directory within the directory containing the _test\_int\_\<pge\>.sh_ script
* Below are the arguments to the script, controlled by the following switches:
  * -h or --help          : (optional) for usage summary.
  * -t or --tag           : (optional) user enters docker tag to select a docker image (default is _'\<user\>-dev'_)
  * -i or --input-data    : (optional) user enters path to custom input data
  * -e or --expected-data : (optional) user enters path to custom expected data
  * --runconfig           : (optional) user enters path to custom runconfig file
  * --temp-root           : (required) path to temporary directory created by user (directory name is up to the user (see above))
  * --no-cleanup          : (optional) suspends the deletion of the temporary directory (Note: user is now responsible for cleanup)
  * --no-metrics          : (optional) suspends the generation for runtime metrics 
* Sample commands
  * bash test_int_cslc_s1.sh --temp-root tmp/ 
  * bash test_int_disp_s1.sh --temp-root temp/ --tag jehofman-dev --no-metrics --no-cleanup
  * bash test_int_dswx_hls.sh --temp-root temp_dir/ -i \<path to input data\> -e \<path expected data\> --runconfig \<path to runconfig file\>

## Running the Release Pipeline in Jenkins

The Jenkins CI/CD pipelines can be found at https://opera-pge-ci.jpl.nasa.gov. Note that accessing this page requires JPL firewall access, as well as a set of JPL credentials to log in with.

Click the **OPERA PGE Build/Integration Pipeline** from the main dashboard.

From here you should see a list of the available release branches found in the last repository scan made by Jenkins. If your branch has not shown up yet, click the **Scan Repository Now** option from the left-hand menu, and the branch should show up shortly after.

Once you've selected the pipeline for the appropriate release branch, the next step is click the **Build Now** option from the left-hand menu to initialize the pipeline.

Because a Jenkins pipeline must be run at least once to pull in the corresponding Jenkinsfile from the github repository, the first build attempt for any release pipeline is **expected to fail**. 

Also take note that the Build Now option has become **Build With Parameters**  (if not try reloading the page), this indicates that Jenkins has now initialize the pipeline according to the Jenkinsfile, so we can now kick off the full pipeline for real. 

For a typical release, the only parameters that should need modification are **DOCKER_IMAGE_SUFFIXES** and the **Publish docs** checkbox.
By default, DOCKER_IMAGE_SUFFIXES is populated with suffix identifiers for all available PGE's, meaning all PGE's would be built, released to Artifactory, and tagged with the identifier used for the branch name. This field should be modified to include only those PGE's which are part of the release in question.

The Publish docs checkbox may be unchecked to skip generation of Sphinx code documentation and upload to github pages. Typically, we only publish a new set of docs when the repository version has been incremented.

If all parameters look correct, click the Build button at the bottom of the Parameters menu to kick off the pipeline. The release build and tests usually will take some time for each configured PGE. Wait for the pipeline to complete.  If there are errors click on the build number under **Build History** in the lower left quadrant. When the page refreshes look at **Console Output** to check the errors.