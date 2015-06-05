# Overview

Pinot index files can be created offline on Hadoop, then pushed onto a production cluster. Because index generation does not happen on the Pinot nodes serving traffic, this means that these nodes can continue to serve traffic without impacting performance while data is being indexed. The index files are then pushed onto the Pinot cluster, where the files are distributed and loaded by the server nodes with minimal performance impact.

![Offline Pinot workflow](Pinot - Offline-only flow.png)

To create index files in an offline fashion, a Hadoop workflow must be created to complete the following steps:

1. Pre-aggregate, clean up and prepare the data, writing it as Avro format files in a single HDFS directory
2. Create the index files
3. Upload the index files to the Pinot cluster

Step one can be done using your favorite tool (such as Pig, Hive or Spark), while Pinot provides two MapReduce jobs to do step two and three.

## Index file creation

The Pinot Hadoop module contains a job that you can incorporate into your workflow to generate Pinot indices:

**GeneratePinotData** (com.linkedin.pinot.hadoop.creators.GeneratePinotData)

Config Key | Description | Example
--- | --- | ---
path.to.output | The output path where the job will write the generated index files | path.to.output={your_home}/{job_home}/output_tars
path.to.temp.dir | The temp path used by index file generation | path.to.temp.dir={your_home}/{job_home}/temp
resource.name | The name of the table that is being generated | segment.resource.name=adsClickEvents
resource.push.type | Either the value append (append data to the table) and bootstrap (overwrite the table) | resource.push.type=append
segment.projected.columns | Comma separated list of all the columns included in the pinot segments. Columns not mentioned here will _NOT_ be included in the segment. | segment.projected.columns=campaignId,creativeId,daysSinceEpoch
segment.sorted.column.list | Comma separated list of columns on which the data is already sorted, with the primary sort column being first. If the data is not sorted in the order specified by this list, the job will fail. | segment.sorted.column.list=campaignId,daysSinceEpoch
segment.time.column.name | The name of the time column, or empty if there is no time column | segment.time.column.name=daysSinceEpoch
segment.time.column.type | The type of time column (see [TimeUnit](https://docs.oracle.com/javase/7/docs/api/java/util/concurrent/TimeUnit.html#enum_constant_summary) for valid values) or empty if there is no time column | segment.time.column.type=DAYS

## Index file push

**PushTarSegmentsJob.java** (com.linkedin.pinot.hadoop.jobs.azkaban.PushTarSegmentsJob)

This job takes generated Pinot index files from an input directory and pushes them to a Pinot controller node.

Config Key | Description
--- | ---
path.to.input | Path to the directory where the Pinot index files are located (output folder of the generate segments job)
push.to.host | Comma separated list of Pinot host names to push to
push.to.port | Port of the Pinot controller you are pushing to
