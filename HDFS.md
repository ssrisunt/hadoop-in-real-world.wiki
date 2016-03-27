### HDFS(Hadoop Distributed File System)
***

Working With HDFS

* **Local File System**
    * ls
    * mkdir
    * cp
    * mv 
    * rm

* **Create Directory**
    * hadoop fs -mkdir /user/vagrant/test1

* **Copy file**
    * Copy from local
         * # hadoop fs -copyFromLocal test.txt /user/vagrant/test1
    * Copy to local 
         * # hadoop fs -copyToLocal /user/vagrant/test1/test.txt test2.txt

* **Move file**
    * # hadoop fs -mv /user/vagrant/test1/test.txt /user/vagrant/test1/test2.txt

* **Change Replication Factor**
    * # hdfs dfs -Ddfs.replication=3 -cp /user/vagrant/test1/test2.txt /user/vagrant/test1/test4.txt

* **File System Check**
    * # sudo -u hdfs hdfs fsck /user/vagrant/test1/test4.txt -files -blocks -locations

    ```
    Connecting to namenode via http://vm-cluster-node1:50070
    FSCK started by hdfs (auth:SIMPLE) from /10.211.55.100 for path /user/vagrant/test1/test4.txt at Sun Mar 27    13:16:40 UTC 2016
    /user/vagrant/test1/test4.txt 15 bytes, 1 block(s):  OK
    0. BP-97888193-10.211.55.100-1459082283031:blk_1073742446_1628 len=15 Live_repl=3     [DatanodeInfoWithStorage[10.211.55.102:50010,DS-a864c901-c7ce-43a7-a89f-a0ab326f84f1,DISK],   DatanodeInfoWithStorage[10.211.55.103:50010,DS-f1b0a54d-c4d5-432d-a875-98f46289e007,DISK],  DatanodeInfoWithStorage[10.211.55.101:50010,DS-1a85ec93-c371-4ccf-858e-f843346d3db0,DISK]]

    Status: HEALTHY
      Total size:	15 B
      Total dirs:	0
      Total files:	1
      Total symlinks:		0
      Total blocks (validated):	1 (avg. block size 15 B)
      Minimally replicated blocks:	1 (100.0 %)
      Over-replicated blocks:	0 (0.0 %)
      Under-replicated blocks:	0 (0.0 %)
      Mis-replicated blocks:		0 (0.0 %)
      Default replication factor:	3
      Average block replication:	3.0
      Corrupt blocks:		0
      Missing replicas:		0 (0.0 %)
      Number of data-nodes:		3
      Number of racks:		1
     FSCK ended at Sun Mar 27 13:16:40 UTC 2016 in 1 milliseconds


    ```

* **HDFS Java Client**
    * Write to HDFS
    
    ```
    public static void main(final String[] args) throws Exception {

        UserGroupInformation ugi = UserGroupInformation.createRemoteUser("vagrant");

        ugi.doAs(new PrivilegedExceptionAction<Void>() {

            public Void run() throws Exception {

                Configuration conf = new Configuration();
                //fs.default.name should match the corresponding value
                // in your core-site.xml in hadoop cluster
                conf.set("fs.default.name", "hdfs://vm-cluster-node1:8020");
                conf.set("hadoop.job.ugi", "vagrant");
                // in case you are running mapreduce job , need to set
                // 'mapred.job.tracker' as you did
                //conf.set("mapred.job.tracker", "hostname:port");

                String localSrc = args[0];
                String dst = args[1];
                //String uri = args[2];

                InputStream in = new BufferedInputStream(new FileInputStream(localSrc));

                FileSystem fs = FileSystem.get(URI.create(dst), conf);
                OutputStream out = fs.create(new Path(dst));

                IOUtils.copyBytes(in, out, 4096, true);

                System.out.println("Connecting to ---" + conf.get("fs.defaultFS"));

                return null;
            }
        });

    }
    ```
    
    * Read from HDFS
    
    ```
     public static void main(final String[] args) throws Exception {

        UserGroupInformation ugi = UserGroupInformation.createRemoteUser("vagrant");

        ugi.doAs(new PrivilegedExceptionAction<Void>() {

            public Void run() throws Exception {

                Configuration conf = new Configuration();
                //fs.default.name should match the corresponding value
                // in your core-site.xml in hadoop cluster
                conf.set("fs.default.name", "hdfs://vm-cluster-node1:8020");
                conf.set("hadoop.job.ugi", "vagrant");
                // in case you are running mapreduce job , need to set
                // 'mapred.job.tracker' as you did
                //conf.set("mapred.job.tracker", "hostname:port");

                //String localSrc = args[0];
                String dst = args[0];
                //String uri = args[2];

                System.out.println("Connecting to ---" + conf.get("fs.defaultFS"));

                FileSystem fs = FileSystem.get(URI.create(dst), conf);
                FSDataInputStream in = null;

                try {
                    in = fs.open(new Path(dst));
                    IOUtils.copyBytes(in, System.out, 4096, true);
                } finally {
                    IOUtils.closeStream(in);
                }

                return null;
            }
        });

    }
    ```

  



 