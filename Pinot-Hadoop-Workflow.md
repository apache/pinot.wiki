### Offline Index Computation :

Hadoop is currently how Pinot compute its Indexes. These Indexes are then uploaded to the online data center for querying via http post.

In order to use pinot, you will have to set up the hadoop workflow that does the following .

*   Prepare your data in avro format.
*   Compute and compress Indexes.
*   Upload them to the online data center.

### Multiproduct Artifactory:

A jar containing all our jobs is present in the [artifactory](http://artifactory.corp.linkedin.com:8081/artifactory/simple/MNY/com/linkedin/pinot-hadoop/pinot-hadoop-opensource/). Be sure to include the <span style="color: rgb(255,0,0);">most recent version</span> of the jar in your project.

### **How to configure the jobs:**

In pinot-hadoop-common, there are two jobs you can incorporate into your workflow to generate and push Pinot data:

**GeneratePinotData.java**: _(package com.linkedin.pinot.hadoop.creators.GeneratePinotData)_

*   This job takes in avro files as input and outputs tar files ready to be pushed to a pinot (controller) node.

**<span style="color: rgb(0,51,102);">List of Config keys</span>** you **need to** define in your .job file:

<div class="table-wrap">

<table class="confluenceTable">

<tbody>

<tr>

<th class="confluenceTh">Config Key</th>

<th class="confluenceTh">Description</th>

<th class="confluenceTh">Example</th>

</tr>

<tr>

<td class="confluenceTd">**<span style="color: rgb(0,0,0);">path.to.temp.dir</span>**</td>

<td class="confluenceTd">This is the temp path where we will output the pinot indexes before we convert them to a tar file</td>

<td class="confluenceTd"><span style="color: rgb(0,0,0);"><span style="color: rgb(0,0,0);">path.to[](http://path.to)</span>.temp.dir={your_home}/{job_home}/temp</span></td>

</tr>

<tr>

<td class="confluenceTd">**<span style="color: rgb(0,0,0);">path.to.output</span>**</td>

<td class="confluenceTd">This is the output path where the job will write the tar file</td>

<td class="confluenceTd"><span style="color: rgb(0,0,0);">path.to.output={your_home}/{job_home}/output_tars</span></td>

</tr>

<tr>

<td class="confluenceTd">**<span style="color: rgb(0,0,0);">resource.name</span>**</td>

<td class="confluenceTd">This is name of the table that you would be pushing the data for.</td>

<td class="confluenceTd">segment.resource.name=adsClickEvents</td>

</tr>

<tr>

<td colspan="1" class="confluenceTd">**resource.push.type**</td>

<td colspan="1" class="confluenceTd"><span>This key has two values append and boostrap. What this tell us is that for a given resource are we adding new data to the table or replacing all of existing data for this cluster</span></td>

<td colspan="1" class="confluenceTd"><span style="color: rgb(0,0,0);">resource.push.type=append</span></td>

</tr>

<tr>

<td colspan="1" class="confluenceTd">**<span style="color: rgb(0,0,0);">segment.time.column.name</span>**</td>

<td colspan="1" class="confluenceTd">This is the name of the time column in the incoming data. Leave it empty if there is no time column</td>

<td colspan="1" class="confluenceTd"><span style="color: rgb(0,0,0);">segment.time.column.name=daysSinceEpoch</span></td>

</tr>

<tr>

<td colspan="1" class="confluenceTd">**<span style="color: rgb(0,0,0);">segment.time.column.type</span>**</td>

<td colspan="1" class="confluenceTd">This is the type of time column, please use java.util.concurrent.TimeUnit.* as time types, leave empty if no time column</td>

<td colspan="1" class="confluenceTd"><span style="color: rgb(0,0,0);">segment.time.column.type=DAYS</span></td>

</tr>

<tr>

<td colspan="1" class="confluenceTd">**<span style="color: rgb(0,0,0);">segment.sorted.column.list</span>**</td>

<td colspan="1" class="confluenceTd">

These are the columns that you have sorted the data by, column1, column2 means that the data is primary sorted by column1 and secondary sorted by column2.

If the data is not sorted based on this list, the Job will fail.

</td>

<td colspan="1" class="confluenceTd"><span style="color: rgb(0,0,0);">segment.sorted.column.list=campaignId,daysSinceEpoch</span></td>

</tr>

<tr>

<td colspan="1" class="confluenceTd">**segment.projected.columns**</td>

<td colspan="1" class="confluenceTd">

All the columns that need to be included in the pinot segments should be a part of this key. Please note that all the columns not mentioned here and are in the avro file will **NOT**

be included in the segment.

</td>

<td colspan="1" class="confluenceTd"><span>segment.projected.columns=campaignId,creativeId,daysSinceEpoch</span></td>

</tr>

</tbody>

</table>

</div>

**PushTarSegmentsJob.java**: _(package com.linkedin.pinot.hadoop.jobs.azkaban.PushTarSegmentsJob)_

*   This jobs takes tar files from specified input directory and pushes them to the pinot (controller) node.

Here are the inputs you need to define in your .job file:input.avro.file.number

<div class="table-wrap">

<table class="confluenceTable">

<tbody>

<tr>

<th class="confluenceTh">Config Key</th>

<th class="confluenceTh">Description</th>

</tr>

<tr>

<td class="confluenceTd">**path.to.input**</td>

<td class="confluenceTd">Path to the directory where the tar files are located, this is the output folder of the generate segments job</td>

</tr>

<tr>

<td class="confluenceTd">**push.to.host**</td>

<td class="confluenceTd">Name of the host you are pushing to (comma separated list)</td>

</tr>

<tr>

<td colspan="1" class="confluenceTd">**push.to.port**</td>

<td colspan="1" class="confluenceTd">Port of the host you are pushing to</td>

</tr>

</tbody>

</table>

</div>