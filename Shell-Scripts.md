This page contains descriptions of shell scripts.

## /opera_pge/.ci/scripts/util.sh

Contains utility scripts that may be used by various other shell scripts
### <dl><dd>metrics_collection_start <container_name> </dd></dl>


<dl><dd>Begins collection of Docker Statistics and other operating system statistics for an executing Docker image.</dd></dl>

### <dl><dd>metrics_collection_end <container_name>, <exit_code> </dd></dl>


<dl><dd>Completes the collection of statistics for an executing Docker image.</dd></dl>

## /opera_pge/.ci/scripts/run_metrics.sh <pge> <run config_fn> (file name only) <data_dir> (full path) <image name>

Wraps a 'docker run' command with metrics_collection_start() and metrics_collection_end() function calls


