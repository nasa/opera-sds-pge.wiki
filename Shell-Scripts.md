This page contains descriptions of shell scripts.

* ## _**/opera_pge/.ci/scripts/util.sh**_

<dl><dd>Contains utility scripts that may be used by various other shell scripts</dd></dl>
### <dl><dd><dl><dd>_metrics_collection_start <container_name>_ </dd></dl></dd></dl>


<dl><dd>Begins collection of Docker Statistics and other operating system statistics for an executing Docker image.</dd></dl>

### <dl><dd>_metrics_collection_end <container_name>, <exit_code>_ </dd></dl>


<dl><dd>Completes the collection of statistics for an executing Docker image.</dd></dl>

* ## _**/opera_pge/.ci/scripts/run_metrics.sh <pge> <run config_fn> (file name only) <data_dir> (full path) <image name>**_

Wraps a 'docker run' command with metrics_collection_start() and metrics_collection_end() function calls


