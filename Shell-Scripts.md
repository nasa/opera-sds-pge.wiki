This page contains descriptions of shell scripts.

## _**/opera_pge/.ci/scripts/util.sh**_

Contains utility scripts that may be used by various other shell scripts
### <dl><dd>_metrics_collection_start <container_name>_ </dd></dl>


<dl><dd>Begins collection of Docker Statistics and other operating system statistics for an executing Docker image.</dd></dl>

### <dl><dd>_metrics_collection_end <container_name>, <exit_code>_ </dd></dl>


<dl><dd>Completes the collection of statistics for an executing Docker image.</dd></dl>

## _**/run_metrics.sh 
            Arguments:
            <pge_name> 
            <run config_fn> (file name only) 
            <data_dir> (full path) 
            <image name>**_

example:
<pre> 
run_metrics  DSWX_HLS_PGE   dswx_hls.yaml   /Users/..../l30_greenland   opera/proteus:mid_may_2022
</pre>
Wraps a 'docker run' command with metrics_collection_start() and metrics_collection_end() function calls.
This script begin collection of statistics, then runs the docker file as statistics are gathering.  
When the docker file completes the collection of statistics is stopped, and CSV files remain with the results.




