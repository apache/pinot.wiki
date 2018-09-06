Pinot supports different kinds of storage; eg: NFS, HDFS, Azure. In order to get this working with your cluster, you will need to configure the following.

In your controller and server configs, please set the FS class you would like to support.
controller.storage.factory.class.${YOUR_URI_SCHEME} to the full path of the FS class you would like to include

For filesystem specific configs, you can pass in the following with either the "controller" prefix or the "server" prefix, depending on where they are being configured.

AzurePinotFS requires the following configs:
  azure.account,
  azure.authendpoint,
  azure.clientid,
  azure.clientsecret

HadoopPinotFS requires the following configs:
  hadoop.kerberos.principle,
  hadoop.kerberos.keytab,
  hadoop.conf.path

