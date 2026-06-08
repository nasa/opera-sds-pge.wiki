This page contains instructions for performing Acceptance Testing for the CAL-DISP Beta delivery from the OPERA-ADT team. These instructions pertain to the latest version of the Interface release, currently **v0.2**. These instructions assume the user has access to the JPL FN-Artifactory, and has Docker installed on their local machine.

**For the current delivery, this procedure was only tested with AMD hardware. Intel may still be usable.**

# Acquiring the CAL-DISP Beta Docker Image

The image is currently hosted on JPL FN-Artifactory, which requires JPL VPN access and JPL credentials. You may also need to be added to the gov.nasa.jpl.opera.adt organization.

Once you have access, the container tarball delivery is available under `general/gov/nasa/jpl/opera/adt/cal-disp/r2/beta/dockerimg_cal-disp_beta_0.2.tar`
. Sample inputs and outputs are also available under `general/gov/nasa/jpl/opera/adt/cal-disp/r2/beta/delivery_data_cal-disp_beta_0.2.tar`.

Documentation for the delivery is under `general/gov/nasa/jpl/opera/adt/cal-disp/r2/beta/documents/`

Download both images to a location on your local machine. This location will be referred to throughout this instructions as `<CAL-DISP_DIR>`

# Loading the image into Docker

The first step in running the CAL-DISP image is to load it into Docker via the following command:

    docker load -i <CAL-DISP_DIR>/dockerimg_cal-disp_beta_0.2.tar

This should add the Docker image to your local repository with the name `opera-adt/cal-disp` and the tag `beta_0.2`. 

# Preparing the test data

Once the `delivery_data_cal-disp_beta_0.2.tar` file is downloaded to your local machine, unpack it to `<CAL-DISP_DIR>`:

    tar -xvf delivery_data_cal-disp_beta_0.2.tar

This will create a `delivery_data_cal_disp` directory within `<CAL-DISP_DIR>` containing the following directories:

* configs/
* input_data/
   * disp/
   * static_input/
   * tropo/
   * unr/
* golden_output/
* output/

There's extraneous data in `output` so delete it with

    rm output/*

The current delivery is structured so all that needs to be mounted in is `<CAL-DISP_DIR>` itself without needing to make any extra directories or modifications.

# Executing the CAL-DISP container on the sample datasets

We're ready to execute the SAS right away:

    docker run --rm --user $(id -u):$(id -g) \
        --volume $(pwd):/home/work \
        --workdir /home/work \
        opera-adt/cal-disp:beta_0.2 cal-disp run delivery_data_cal_disp/configs/runconfig.yaml

Execution should take about xx minutes running on an `r6a.4xlarge` instance with the following output:

```
2026-06-08 19:55:49,231 - cal_disp.workflow - INFO - Loading DISP product: OPERA_L3_DISP-S1_IW_F08882_VV_20220111T002651Z_20220722T002657Z_v1.0_20251027T005420Z.nc
2026-06-08 19:55:50,450 - cal_disp.workflow - INFO - Setting up GNSS reference...
2026-06-08 19:55:50,849 - cal_disp.workflow - INFO - GNSS setup complete: 106 stations available
2026-06-08 19:55:50,849 - cal_disp.workflow - INFO - Loading LOS unit vectors: OPERA_L3_DISP-S1-STATIC_F08882_20140403_S1A_v1.0_line_of_sight_enu.tif
RBF interpolation:   0%|          | 0/304 [00:00<?, ?it/s]Calibration Workflow Configuration
======================================================================

Directories:
  Work directory:   /home/work/delivery_data_cal_disp/output/_work
  Output directory: /home/work/delivery_data_cal_disp/output
  Log file:         /home/work/delivery_data_cal_disp/output/cal_disp.log
  Keep relative:    False

Input Files:
  DISP file:        delivery_data_cal_disp/input_data/disp/OPERA_L3_DISP-S1_IW_F08882_VV_20220111T002651Z_20220722T002657Z_v1.0_20251027T005420Z.nc
  Frame ID:         8882
  UNR lookup:       delivery_data_cal_disp/input_data/gnss/grid_latlon_lookup_v0.3.txt
  UNR grid dir:     delivery_data_cal_disp/input_data/gnss

  UNR version:         0.3
  UNR type:         constant
Worker Settings:
  Workers:          4
  Threads/worker:   1
  Total threads:    4
  Block shape:      (512, 512)

Dynamic Ancillary Files:
  algorithm_parameters_file: delivery_data_cal_disp/configs/algorithm_parameters.yaml
  los_file: delivery_data_cal_disp/input_data/static_input/OPERA_L3_DISP-S1-STATIC_F08882_20140403_S1A_v1.0_line_of_sight_enu.tif
  dem_file: delivery_data_cal_disp/input_data/static_input/OPERA_L3_DISP-S1-STATIC_F08882_20140403_S1A_v1.0_dem.tif
  reference_tropo_files[0]: delivery_data_cal_disp/input_data/tropo/OPERA_L4_TROPO-ZENITH_20220111T000000Z_20250923T224940Z_HRES_v1.0.nc
  secondary_tropo_files[0]: delivery_data_cal_disp/input_data/tropo/OPERA_L4_TROPO-ZENITH_20220722T000000Z_20250923T233421Z_HRES_v1.0.nc

Workflow Status: READY
======================================================================
RBF interpolation: 100%|██████████| 304/304 [02:20<00:00,  2.16it/s]
2026-06-08 19:58:19,179 - cal_disp.workflow - INFO - Applying unwrap-error correction (wavelength=0.05547 m)...
2026-06-08 20:00:19,523 - cal_disp.workflow - INFO - Fitting calibration surface (window=20000×20000 px, overlap=50%, smoothing=gaussian)...
/home/conda/micromamba/envs/cal-disp/lib/python3.14/site-packages/osgeo/gdal.py:606: FutureWarning: Neither gdal.UseExceptions() nor gdal.DontUseExceptions() has been explicitly called. In GDAL 4.0, exceptions will be enabled by default.
  warnings.warn(
2026-06-08 20:06:04,634 - cal_disp.workflow - INFO - Preparing tropospheric correction (ref + sec)...
2026-06-08 20:06:33,978 - cal_disp.workflow - INFO - Tropospheric correction applied to calibration surface.
2026-06-08 20:06:33,994 - cal_disp.workflow - INFO - Writing CalProduct to /home/work/delivery_data_cal_disp/output/...
2026-06-08 20:06:37,245 - cal_disp.workflow - INFO - Calibration complete: /home/work/delivery_data_cal_disp/output/OPERA_L4_DISP-CAL-S1_IW_F08882_VV_20220111T002651Z_20220722T002657Z_v0.1_20260608T200633Z.nc
2026-06-08 20:06:37,253 - cal_disp - INFO - Output product: /home/work/delivery_data_cal_disp/output/OPERA_L4_DISP-CAL-S1_IW_F08882_VV_20220111T002651Z_20220722T002657Z_v0.1_20260608T200633Z.nc
2026-06-08 20:06:38,857 - cal_disp - INFO - Browse image: /home/work/delivery_data_cal_disp/output/OPERA_L4_DISP-CAL-S1_IW_F08882_VV_20220111T002651Z_20220722T002657Z_v0.1_20260608T200633Z.png
2026-06-08 20:06:38,857 - cal_disp - INFO - cal_disp version: 1.0.0
2026-06-08 20:06:38,857 - cal_disp - INFO - Maximum memory usage: 19.29 GB
```

When execution is finished, a directory `output/` should be created in `delivery_data_cal_disp/` containing a single pair of `.nc` and `.png` files as well as the log file and the scratch directory:

```
$ ll delivery_data_cal_disp/
total 8
drwxr-xr-x 2 rileykk cloud-user   61 Jun  8 19:54 configs
drwxr-xr-x 2 rileykk cloud-user 4096 Jun  5 16:40 golden_output
drwxr-xr-x 6 rileykk cloud-user   63 Jun  3 21:20 input_data
drwxr-xr-x 3 rileykk cloud-user 4096 Jun  8 20:19 output

$ ll delivery_data_cal_disp/output/
total 572700
-rw-r--r-- 1 rileykk cloud-user      1817 Jun  8 20:19 cal_disp.log
-rw-r--r-- 1 rileykk cloud-user 585740810 Jun  8 20:19 OPERA_L4_DISP-CAL-S1_IW_F08882_VV_20220111T002651Z_20220722T002657Z_v0.1_20260608T201938Z.nc
-rw-r--r-- 1 rileykk cloud-user    694858 Jun  8 20:19 OPERA_L4_DISP-CAL-S1_IW_F08882_VV_20220111T002651Z_20220722T002657Z_v0.1_20260608T201938Z.png
drwxr-xr-x 4 rileykk cloud-user        37 Jun  8 20:19 _work
```

# Running the Quality Assurance test
Now that we've successfully executed the SAS container and generated outputs, the last step is to perform a QA check against the expected outputs.

A Python program to compare CAL-DISP products generated by CAL-DISP-SAS with the expected “golden dataset” output is included in the Docker image. The cal-disp application can run a "validate" workflow that accepts two input files: the golden dataset and the test dataset.

The docker command to run this is:

    docker run --rm --user $(id -u):$(id -g) \
        --volume $(pwd):/home/work \
        --workdir /home/work \
        opera-adt/cal-disp:beta_0.2 cal-disp validate \
        delivery_data_cal_disp/golden_output/<CAL-DISP filename> delivery_data_cal_disp/output/<CAL-DISP filename> 

For example, if the SAS was run using the example command above and the result is in the output/ directory, the validation program can be run as as follows:

    docker run --rm --user $(id -u):$(id -g) \
        --volume $(pwd):/home/work \
        --workdir /home/work \
        opera-adt/cal-disp:beta_0.2 cal-disp validate \
        delivery_data_cal_disp/golden_output/OPERA_L4_CAL-DISP-S1_IW_F08882_VV_20220111T002651Z_20220722T002657Z_v0.1_20260121T010950Z.nc \
        delivery_data_cal_disp/output/OPERA_L4_CAL-DISP-S1_IW_F08882_VV_20220111T002651Z_20220722T002657Z_v0.1_20260122T174924Z.nc

This test is currently passing on an AMD EC2 instance (r6a.4xlarge).

Small-size test case sample validation output:

```
2026-06-08 20:21:02 - cal_disp.validate - INFO - Comparing OPERA_L4_DISP-CAL-S1_IW_F08882_VV_20220111T002651Z_20220722T002657Z_v0.1_20260608T201938Z.nc against OPERA_L4_DISP-CAL-S1_IW_F08882_VV_20220111T002651Z_20220722T002657Z_v0.1_20260605T154224Z.nc
2026-06-08 20:21:02 - cal_disp.validate - INFO - Validating product structure...
2026-06-08 20:21:02 - cal_disp.validate - INFO -   calibration dimensions
2026-06-08 20:21:02 - cal_disp.validate - INFO -   source_calibration_file_list is scalar string
2026-06-08 20:21:02 - cal_disp.validate - INFO -   source_data_file_list is scalar string
2026-06-08 20:21:02 - cal_disp.validate - INFO -   source_data_satellite_names is scalar string
2026-06-08 20:21:02 - cal_disp.validate - INFO - Validating main group...
2026-06-08 20:21:02 - cal_disp.validate - INFO -   calibration
2026-06-08 20:21:02 - cal_disp.validate - INFO -   calibration_std
2026-06-08 20:21:03 - cal_disp.validate - INFO - Validating auxiliary group...
2026-06-08 20:21:03 - cal_disp.validate - INFO -   up_down
2026-06-08 20:21:03 - cal_disp.validate - INFO -   north_south
2026-06-08 20:21:03 - cal_disp.validate - INFO -   east_west
2026-06-08 20:21:03 - cal_disp.validate - INFO - Validation passed
```

