Drake provides HDFS support by allowing you to specify inputs and outputs like `hdfs://my/big_file.txt`.

As of Drake 0.1.3, Drake prefers that you specify the base path to your Hadoop configuration file in the HADOOP_HOME environment variable, in which case Drake will look for `[HADOOP_HOME]/conf/core-site.xml`. If there is no HADOOP_HOME environment variable, Drake will look for `/etc/hadoop/conf/core-site.xml`. If Drake is not able to find `core-site.xml`, an error will be thrown at runtime. 

Drake's default build includes a standard hadoop-core client library as a dependency. If you are going to use HDFS and your cluster runs a substantially different version of Hadoop, such as a Cloudera release, you may need to modify your Drake build to use the corresponding Hadoop client library jar.

See `project.clj` in the project root for details.

If you try running Drake with HDFS and your Drake build does not include a Hadoop client that is compatible with your cluster, you may see something like this:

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
