## <style type="text/css">/*<![CDATA[*/ div.rbtoc1433368090479 {padding: 0px;} div.rbtoc1433368090479 ul {list-style: disc;margin-left: 0px;} div.rbtoc1433368090479 li {margin-left: 0px;padding-left: 0px;} /*]]>*/</style>

<div class="toc-macro rbtoc1433368090479">

*   [Prerequisites](#SetupandOnboardingnewusecase-Prerequisites)
*   [Cluster Setup](#SetupandOnboardingnewusecase-ClusterSetup)
*   [Cluster Management](#SetupandOnboardingnewusecase-ClusterManagement)
    *   [Create New Data Resource & Broker Resource](#SetupandOnboardingnewusecase-CreateNewDataResource&BrokerResource)
    *   [Update Data Resource & Broker Resource](#SetupandOnboardingnewusecase-UpdateDataResource&BrokerResource)
        *   [Add a table to data resource](#SetupandOnboardingnewusecase-Addatabletodataresource)
        *   [Remove a table to data resource](#SetupandOnboardingnewusecase-Removeatabletodataresource)
        *   [Update data resource](#SetupandOnboardingnewusecase-Updatedataresource)
        *   [Update data resource config](#SetupandOnboardingnewusecase-Updatedataresourceconfig)
        *   [Update Broker Resource](#SetupandOnboardingnewusecase-UpdateBrokerResource)
    *   [Delete Data Resource & Broker Resource](#SetupandOnboardingnewusecase-DeleteDataResource&BrokerResource)
*   [Segment Management](#SetupandOnboardingnewusecase-SegmentManagement)
    *   [Upload segment](#SetupandOnboardingnewusecase-Uploadsegment)
    *   [Delete segment](#SetupandOnboardingnewusecase-Deletesegment)

</div>

## Prerequisites

Pinot 2.0 is set up as three different multiproducts: pinot-controller, pinot-broker and pinot-server. A locally running instance of Zookeeper is required.

You must checkout all three different multiproducts, then build and deploy them.

<div class="code panel pdl" style="border-width: 1px;">

<div class="codeHeader panelHeader pdl" style="border-bottom-width: 1px;">**Multiproduct checkout**</div>

<div class="codeContent panelContent pdl"><script type="syntaxhighlighter" class="theme: Confluence; brush: bash; gutter: false"><![CDATA[mint checkout pinot-controller mint checkout pinot-broker mint checkout pinot-server]]></script></div>

</div>

Once all three are checked out, edit the configuration for each multiproduct, ensuring that they all point to the local zookeeper instance and all have the same cluster instance. Note that the broker has two zookeeper connection strings to change.

<div class="code panel pdl" style="border-width: 1px;">

<div class="codeHeader panelHeader pdl" style="border-bottom-width: 1px;">**Multiproduct config editing**</div>

<div class="codeContent panelContent pdl"><script type="syntaxhighlighter" class="theme: Confluence; brush: bash; gutter: false"><![CDATA[vi config/app/pinot-broker-war/dev/fabric.src]]></script></div>

</div>

For each multiproduct, build and deploy. If deployment fails shortly after deploying, check the logs in /export/content/lid/logs/pinot-<component>/i001/pinot-<component>.out to determine what's going wrong.

<div class="code panel pdl" style="border-width: 1px;">

<div class="codeHeader panelHeader pdl" style="border-bottom-width: 1px;">**Multiproduct build and deploy**</div>

<div class="codeContent panelContent pdl"><script type="syntaxhighlighter" class="theme: Confluence; brush: bash; gutter: false"><![CDATA[mint build &amp;&amp; mint build-cfg mint deploy]]></script></div>

</div>

You should be good to go!

## Cluster Setup

<div class="aui-message hint shadowed information-macro"><span class="aui-icon icon-hint">Icon</span>

<div class="message-content">

This is the setup for first deploy Pinot 2.0.

If cluster is already setup, please check [Cluster management](https://iwww.corp.linkedin.com/wiki/cf/display/PRT/How+to+Deploy+Pinot+2.0#HowtoDeployPinot2.0-ClusterManagement).

</div>

</div>

1.  Ensure that zookeeper has the appropriate paths for deployment (ie. if your zookeeper URL is something like zk-ela4-pinot.prod.linkedin.com:12913/pinot-cluster, that you create pinot-cluster). Check pinot-controller/config/app/pinot-controller-war/PROD-ELA4/fabric.src to know the zookeeper URL.

2.  Start Pinot-Controller with configurations.

    <div class="code panel pdl" style="border-width: 1px;">

    <div class="codeHeader panelHeader pdl hide-border-bottom" style="border-bottom-width: 1px;">**sample pinot-controller config** <span class="collapse-source expand-control"><span class="expand-control-icon icon"> </span><span class="expand-control-text">Expand source</span></span></div>

    <div class="codeContent panelContent pdl hide-toolbar"><script type="syntaxhighlighter" class="theme: Confluence; brush: xml; collapse: true; gutter: true"><![CDATA[&lt;?xml version=&quot;1.0&quot; encoding=&quot;UTF-8&quot;?&gt; &lt;application xmlns=&quot;urn:com:linkedin:ns:configuration:source:1.0&quot; xmlns:w=&quot;urn:com:linkedin:ns:configuration:wildcard:1.0&quot;&gt; &lt;configuration-source&gt; &lt;property name=&quot;pinot.controller.host&quot; value=&quot;${com.linkedin.app.localhost}&quot;/&gt; &lt;property name=&quot;pinot.controller.vipHost&quot; value=&quot;${pinot.controller.host}&quot;/&gt; &lt;property name=&quot;pinot.controller.port&quot; value=&quot;8862&quot;/&gt; &lt;property name=&quot;pinot.controller.dataDir&quot; value=&quot;/tmp/linkedin/PinotController&quot;/&gt; &lt;property name=&quot;pinot.controller.zkStr&quot; value=&quot;localhost:2181&quot;/&gt; &lt;property name=&quot;pinot.controller.helixClusterName&quot; value=&quot;pinotDemoCluster&quot;/&gt; &lt;/configuration-source&gt; &lt;/application&gt;]]></script></div>

    </div>

3.  Start Pinot-Broker instances with same zookeeper path and helixClusterName. Those instances should join the cluster automatically with tag: broker_untagged.

    <div class="code panel pdl" style="border-width: 1px;">

    <div class="codeHeader panelHeader pdl hide-border-bottom" style="border-bottom-width: 1px;">**sample pinot-broker config** <span class="collapse-source expand-control"><span class="expand-control-icon icon"> </span><span class="expand-control-text">Expand source</span></span></div>

    <div class="codeContent panelContent pdl hide-toolbar"><script type="syntaxhighlighter" class="theme: Confluence; brush: xml; collapse: true; gutter: true"><![CDATA[&lt;?xml version=&quot;1.0&quot; encoding=&quot;UTF-8&quot;?&gt; &lt;application xmlns=&quot;urn:com:linkedin:ns:configuration:source:1.0&quot; xmlns:w=&quot;urn:com:linkedin:ns:configuration:wildcard:1.0&quot;&gt; &lt;configuration-source&gt; &lt;property name=&quot;pinot.broker.zkStr&quot; value=&quot;localhost:2181&quot;/&gt; &lt;property name=&quot;pinot.broker.helixClusterName&quot; value=&quot;pinotDemoCluster&quot;/&gt; &lt;property name=&quot;pinot.broker.host&quot; value=&quot;${com.linkedin.app.localhost}&quot; /&gt; &lt;property name=&quot;pinot.broker.port&quot; value=&quot;6508&quot; /&gt; &lt;property name=&quot;pinot.broker.clientPort&quot; value=&quot;${pinot.broker.port}&quot; /&gt; &lt;property name=&quot;pinot.broker.instanceId&quot; value=&quot;Broker_${pinot.broker.host}_${pinot.broker.port}&quot; /&gt; &lt;/configuration-source&gt; &lt;/application&gt;]]></script></div>

    </div>

4.  Start Pinot-Server instances with same zookeeper path and helixClusterName. Those instances should join the cluster automatically with tag: server_untagged.

    <div class="code panel pdl" style="border-width: 1px;">

    <div class="codeHeader panelHeader pdl hide-border-bottom" style="border-bottom-width: 1px;">**sample pinot-server config** <span class="collapse-source expand-control"><span class="expand-control-icon icon"> </span><span class="expand-control-text">Expand source</span></span></div>

    <div class="codeContent panelContent pdl hide-toolbar"><script type="syntaxhighlighter" class="theme: Confluence; brush: xml; collapse: true; gutter: true"><![CDATA[&lt;?xml version=&quot;1.0&quot; encoding=&quot;UTF-8&quot;?&gt; &lt;application xmlns=&quot;urn:com:linkedin:ns:configuration:source:1.0&quot; xmlns:w=&quot;urn:com:linkedin:ns:configuration:wildcard:1.0&quot;&gt; &lt;configuration-source&gt; &lt;property name=&quot;pinot.server.dataDir&quot; value=&quot;/tmp/linkedin/data/pinotServer/dataDir&quot; /&gt; &lt;property name=&quot;pinot.server.segmentTarDir&quot; value=&quot;/tmp/linkedin/data/pinotServer/segmentTarDir&quot; /&gt; &lt;property name=&quot;pinot.server.indexReadMode&quot; value=&quot;heap&quot; /&gt; &lt;property name=&quot;pinot.server.host&quot; value=&quot;${com.linkedin.app.localhost}&quot; /&gt; &lt;property name=&quot;pinot.server.port&quot; value=&quot;3800&quot; /&gt; &lt;property name=&quot;pinot.server.zkStr&quot; value=&quot;localhost:2181&quot;/&gt; &lt;property name=&quot;pinot.server.helixClusterName&quot; value=&quot;pinotDemoCluster&quot;/&gt; &lt;property name=&quot;pinot.server.instanceId&quot; value=&quot;Server_${pinot.server.host}_${pinot.server.port}&quot; /&gt; &lt;/configuration-source&gt; &lt;/application&gt;]]></script></div>

    </div>

## Cluster Management

### Create New Data Resource & Broker Resource

Creating new resources require to do the following

*   Create a new tenant (if needed). Tenants are created and managed using tags in Helix.

Below is a sample curl command to create a broker tenant.

<div class="code panel pdl" style="border-width: 1px;">

<div class="codeHeader panelHeader pdl" style="border-bottom-width: 1px;">**create broker tenant**</div>

<div class="codeContent panelContent pdl"><script type="syntaxhighlighter" class="theme: Confluence; brush: bash; gutter: false"><![CDATA[curl -i -X POST -H &#39;Content-Type: application/json&#39; -d &#39;{ &quot;tenantType&quot; : &quot;broker&quot;, &quot;numberOfInstances : &quot;5&quot;, &quot;tenantName&quot; : &quot;brokerOne&quot; }&#39; http://lva1-pinot-controller-vip-1.corp.linkedin.com:11984/tenants ]]></script></div>

</div>

Below is a sample curl command to create a server tenant.

<div class="code panel pdl" style="border-width: 1px;">

<div class="codeHeader panelHeader pdl" style="border-bottom-width: 1px;">**create server tenant**</div>

<div class="codeContent panelContent pdl"><script type="syntaxhighlighter" class="theme: Confluence; brush: bash; gutter: false"><![CDATA[curl -i -X POST -H &#39;Content-Type: application/json&#39; -d &#39;{ &quot;tenantType&quot; : &quot;server&quot;, &quot;numberOfInstances : &quot;5&quot;, &quot;tenantName&quot; : &quot;serverOne&quot;, &quot;offlineInstances&quot; : &quot;3&quot;, &quot;realtimeInstances&quot; : &quot;2&quot; }&#39; http://lva1-pinot-controller-vip-1.corp.linkedin.com:11984/tenants]]></script></div>

</div>

*   Add the schema for the new table

Sample request for adding a new schema

<div class="code panel pdl" style="border-width: 1px;">

<div class="codeHeader panelHeader pdl" style="border-bottom-width: 1px;">**add schema**</div>

<div class="codeContent panelContent pdl"><script type="syntaxhighlighter" class="theme: Confluence; brush: bash; gutter: false"><![CDATA[curl -F xlntBetaEventSchema=@xlntBetaEventSchema.schema http://lva1-pinot-controller-vip-1.corp.linkedin.com:11984/schema]]></script></div>

</div>

Here is a sample schema file

<div class="code panel pdl" style="border-width: 1px;">

<div class="codeHeader panelHeader pdl" style="border-bottom-width: 1px;">**pinot schema file**</div>

<div class="codeContent panelContent pdl"><script type="syntaxhighlighter" class="theme: Confluence; brush: js; gutter: false"><![CDATA[{ &quot;name&quot;: &quot;SamplePinotSchema&quot;, &quot;version&quot;: &quot;1.0&quot;, // should be incrementing number, will be rejected if there is a schema present with a number greater than or equal to this &quot;fieldSpecs&quot;: [ { &quot;name&quot;: &quot;column1&quot;, &quot;fieldType&quot;:&quot;dimension&quot;, // dimension, metric and time are the three types, you can only have one column as type time, other time columns should be treated as dimension &quot;dataType&quot;:&quot;INT&quot;, &quot;isSingleValueField&quot; : &quot;true&quot;, &quot;delimiter&quot; : &quot;&quot; // only applicable for multi value columns, &quot;defaultNullValue&quot; : &quot;0&quot; // number columns will default to 0 and string columns will default to &quot;null&quot; values unless overridden. }, { &quot;name&quot;: &quot;column2&quot;, &quot;fieldType&quot;:&quot;dimension&quot;, &quot;dataType&quot;:&quot;STRING&quot;, &quot;isSingleValueField&quot; : &quot;false&quot;, &quot;delimiter&quot; : &quot;,&quot; &quot;defaultNullValue&quot; : &quot;null&quot; }, { &quot;name&quot;: &quot;column3&quot;, &quot;fieldType&quot;:&quot;dimension&quot;, &quot;dataType&quot;:&quot;LONG&quot;, &quot;isSingleValueField&quot; : &quot;false&quot;, &quot;delimiter&quot; : &quot;&quot; &quot;defaultNullValue&quot; : &quot;-1&quot; }, { &quot;name&quot;: &quot;column2&quot;, &quot;fieldType&quot;:&quot;dimension&quot;, &quot;dataType&quot;:&quot;FLOAT&quot;, &quot;isSingleValueField&quot; : &quot;false&quot;, &quot;delimiter&quot; : &quot;&quot; &quot;defaultNullValue&quot; : &quot;0.0&quot; }, { &quot;name&quot;: &quot;column2&quot;, &quot;fieldType&quot;:&quot;dimension&quot;, &quot;dataType&quot;:&quot;DOUBLE&quot;, &quot;isSingleValueField&quot; : &quot;false&quot;, &quot;delimiter&quot; : &quot;&quot; &quot;defaultNullValue&quot; : &quot;0.0&quot; } ] }]]></script></div>

</div>

*   Create a new table in the cluster.

Below is a sample command to create

<div class="code panel pdl" style="border-width: 1px;">

<div class="codeHeader panelHeader pdl" style="border-bottom-width: 1px;">**create table**</div>

<div class="codeContent panelContent pdl"><script type="syntaxhighlighter" class="theme: Confluence; brush: bash; gutter: false"><![CDATA[curl -i -X POST -H &#39;Content-Type: application/json&#39; -d &#39;{ &quot;tableName&quot;:&quot;xlntBeta&quot;, &quot;tableConfig&quot; : { &quot;retention.TimeUnit&quot;:&quot;DAYS&quot;, &quot;retention.TimeValue&quot;:&quot;700&quot;, &quot;segment.pushFrequency&quot;:&quot;daily&quot;, &quot;segment.pushType&quot;:&quot;APPEND&quot;, &quot;replication&quot; : &quot;3&quot;, &quot;schemaName&quot; : &quot;tableSchema&quot; }, &quot;tableIndexConfig&quot; : { &quot;invertedIndexColumns&quot; : &quot;column1,column2&quot;, &quot;loadMode&quot; : &quot;MMAP || HEAP&quot; &quot;lazyLoad&quot; : &quot;true || false&quot; }, &quot;tenants&quot; : { &quot;broker&quot;:&quot;brokerOne&quot;, &quot;server&quot;:&quot;serverOne&quot;, }, &quot;tableType&quot;:&quot;OFFLINE&quot;, &quot;metadata&quot;: { &quot;d2.name&quot;:&quot;xlntBetaPinot&quot; } }&#39; http://lva1-pinot-controller-vip-1.corp.linkedin.com:11984/tables]]></script></div>

</div>

### Update Data Resource & Broker Resource

All the update requests are PUT requests:

#### Add a table to data resource

<div class="aui-message hint shadowed information-macro">

Sample Curl request

<span class="aui-icon icon-hint">Icon</span>

<div class="message-content">

curl -i -X PUT -H 'Content-Type: application/json' -d '{"requestType":"addTableToResource","resourceName":"xlntBeta","tableName":"default", <span>"resourceType":"OFFLINE",</span> "metadata":{}}' <span class="nolink">http://lva1-pinot-controller-vip-1.corp.linkedin.com:11984/dataresources</span>

</div>

</div>

#### Remove a table to data resource

<div class="aui-message hint shadowed information-macro">

Sample Curl request

<span class="aui-icon icon-hint">Icon</span>

<div class="message-content">

curl -i -X PUT -H 'Content-Type: application/json' -d '{"requestType":"removeTableFromResource","resourceName":"xlntBeta","tableName":"default","metadata":{}}' <span class="nolink">http://lva1-pinot-controller-vip-1.corp.linkedin.com:11984/dataresources</span>

</div>

</div>

#### Update data resource

This request is used to resize hardware resources for a given data resource.

<div class="aui-message hint shadowed information-macro">

Sample Curl request

<span class="aui-icon icon-hint">Icon</span>

<div class="message-content">

curl -i -X PUT -H 'Content-Type: application/json' -d '{"requestType":"updateDataResource","resourceName":"xlntBeta","numberOfDataInstances":6,"numberOfCopies":3,"metadata":{}}' <span class="nolink">http://lva1-pinot-controller-vip-1.corp.linkedin.com:11984/dataresources</span>

</div>

</div>

#### Update data resource config

This request is used to set config for a given data resource.

<div class="aui-message hint shadowed information-macro">

Sample Curl request

<span class="aui-icon icon-hint">Icon</span>

<div class="message-content">

curl -i -X PUT -H 'Content-Type: application/json' -d '{"requestType":"updateDataResourceConfig","resourceName":"xlntBeta","retentionTimeValue":"2000","pushFrequency":"hourly", "metadata":{"d2.name":"xlntBetaPinot"}}' <span class="nolink">http://lva1-pinot-controller-vip-1.corp.linkedin.com:11984/dataresources</span>

</div>

</div>

#### Update Broker Resource

This request is used to resize hardware resources for a given broker resource.

<div class="aui-message hint shadowed information-macro">

Sample Curl request

<span class="aui-icon icon-hint">Icon</span>

<div class="message-content">

curl -i -X PUT -H 'Content-Type: application/json' -d '{"requestType":"updateBrokerResource","resourceName":"xlntBeta","brokerTagName":"xlntBeta", "numberOfBrokerInstances":2,"metadata":{}}' <span class="nolink">http://lva1-pinot-controller-vip-1.corp.linkedin.com:11984/dataresources</span>

</div>

</div>

### Delete Data Resource & Broker Resource

This request is used to delete a data resource and return the tagged instance to machine pool.

[ControllerHost:ControllerPort]/datafiles/[DataResource]

<div class="aui-message hint shadowed information-macro">

Sample Curl request

<span class="aui-icon icon-hint">Icon</span>

<div class="message-content">

curl -i -X DELETE <span>http://lva1-app0086.corp.linkedin.com:11984/dataresources/xlntBeta</span>

</div>

</div>

## Segment Management

### Upload segment

Send post request to:

[ControllerHost:ControllerPort]/datafiles

<div class="aui-message hint shadowed information-macro">

Sample Curl request

<span class="aui-icon icon-hint">Icon</span>

<div class="message-content">

curl -F xlntBeta_default_116=@xlntBeta_default_116 <span class="nolink">http://lva1-pinot-controller-vip-1.corp.linkedin.com:11984/datafiles</span>

</div>

</div>

### Delete segment

Send delete request to:

[ControllerHost:ControllerPort]/datafiles/[DataResource]/[SegmentName]

<div class="aui-message hint shadowed information-macro">

Sample Curl request

<span class="aui-icon icon-hint">Icon</span>

<div class="message-content">

curl -i -X DELETE <span class="nolink">http://<span class="nolink">lva1-pinot-controller-vip-1.corp.linkedin.com</span>:11984/datafiles/xlntBeta/xlntBeta_product_email_38</span>

</div>

</div>