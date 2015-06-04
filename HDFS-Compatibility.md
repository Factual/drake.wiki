Drake provides HDFS support by allowing you to specify inputs and outputs like `hdfs://my/big_file.txt`.

By default [Drake script](https://github.com/Factual/drake/blob/master/bin/drake) automatically detects local hadoop client version. So you should not have any problem. But if you do have problem, you need read the following.

==============================================

Drake's default jar includes a standard hadoop-core client library as a dependency. Your hadoop cluster is probably running a different version, so you can make use of our [handy drake script](https://github.com/Factual/drake/blob/master/bin/drake). It includes all hadoop classpath together with all config files automatically(by using return value from `hadoop classpath`). Just make sure you have hadoop client installed and `hadoop classpath` can output a valid classpath for your hadoop client installation.

If you want to use a different hadoop client version other than the default one installed on your local, you may also export a HADOOP_CLASSPATH variable and drake will use this classpath instead.

If you try running Drake with HDFS and your Drake build does not include a hadoop client that is compatible with your cluster, you may see something like this:

```
ERROR java.io.IOException: Call to somehost/10.0.0.30:9000 failed on local exception: java.io.EOFException
        at org.apache.hadoop.ipc.Client.wrapException(Client.java:775)
        at org.apache.hadoop.ipc.Client.call(Client.java:743)
        at org.apache.hadoop.ipc.RPC$Invoker.invoke(RPC.java:220)
        at $Proxy0.getProtocolVersion(Unknown Source)
        at org.apache.hadoop.ipc.RPC.getProxy(RPC.java:359)
        at org.apache.hadoop.hdfs.DFSClient.createRPCNamenode(DFSClient.java:106)
        at org.apache.hadoop.hdfs.DFSClient.<init>(DFSClient.java:207)
        at org.apache.hadoop.hdfs.DFSClient.<init>(DFSClient.java:170)
        at org.apache.hadoop.hdfs.DistributedFileSystem.initialize(DistributedFileSystem.java:82)
        at org.apache.hadoop.fs.FileSystem.createFileSystem(FileSystem.java:1378)
        at org.apache.hadoop.fs.FileSystem.access$200(FileSystem.java:66)
        at org.apache.hadoop.fs.FileSystem$Cache.get(FileSystem.java:1390)
        at org.apache.hadoop.fs.FileSystem.get(FileSystem.java:196)
        at org.apache.hadoop.fs.FileSystem.get(FileSystem.java:95)
        at org.apache.hadoop.fs.FileSystem.get(FileSystem.java:180)
        at drake.fs$hdfs_filesystem.invoke(fs.clj:144)
        at drake.fs.HDFS.exists_QMARK_(fs.clj:153)
```