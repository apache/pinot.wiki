Pinot supports different kinds of storage; eg: NFS, HDFS, ADL. In order to get this working with your cluster, you will need to configure the following.

In your controller and server configs, please set the FS class you would like to support.
pinot.controller.storage.factory.class.${YOUR_URI_SCHEME} to the full path of the FS class you would like to include

Also need to configure pinot.controller.local.temp.dir for the local dir on the controller machine.

For filesystem specific configs, you can pass in the following with either the pinot.controller prefix or the pinot.server prefix.

All the following configs need to be prefixed with storage.factory.
AzurePinotFS requires the following configs:
>   adl.accountId,
>   adl.authEndpoint,
>   adl.clientId,
>   adl.clientSecret
>   segment.fetcher.protocols : adl


HadoopPinotFS requires the following configs:
>   hadoop.kerberos.principle,
>   hadoop.kerberos.keytab,
>   hadoop.conf.path
>   segment.fetcher.protocols : hdfs

