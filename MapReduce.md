### Overview

MapReduce is a framework for processing parallelizable problems across huge datasets using a large number of computers (nodes), collectively referred to as a cluster (if all nodes are on the same local network and use similar hardware) or a grid (if the nodes are shared across geographically and administratively distributed systems, and use more heterogenous hardware). Processing can occur on data stored either in a filesystem (unstructured) or in a database (structured). MapReduce can take advantage of the locality of data, processing it near the place it is stored in order to reduce the distance over which it must be transmitted.

* Map 
     * Combiner
* Shuffle
* Reduce

Example: With Sample Stocks Dataset, each records has symbol, date, open, close...
         Find Maximum Closing Price for each symbol.

![Sample Problem](images/sample_stock.jpg)

### Steps:
     * Map Phrase
![Sample Problem](images/map_pharse.jpg)
     * Input Split 
![Sample Problem](images/input_split.jpg)
     * Input Split boundary
![Sample Problem](images/record_split_boundary.jpg)
     * Single Reducer (Bottleneck)
![Sample Problem](images/reduce_pharse.jpgg)
     * Shuffle
![Sample Problem](images/mutiple_reducers.jpg)
     * Multiple Reducers
![Sample Problem](images/mutiple_reducers.jpg)
 
### Execute Code:

```
$ hadoop jar /home/vagrant/jars/maximumcloseprice-1.0.jar com.srisunt.MaxClosePrice /user/vagrant/stock/in /user/vagrant/stock/out
16/03/28 17:06:42 INFO client.RMProxy: Connecting to ResourceManager at vm-cluster-node1/10.211.55.100:8032
16/03/28 17:06:42 WARN mapreduce.JobResourceUploader: Hadoop command-line option parsing not performed. Implement the Tool interface and execute your application with ToolRunner to remedy this.
16/03/28 17:06:42 INFO input.FileInputFormat: Total input paths to process : 1
16/03/28 17:06:43 INFO mapreduce.JobSubmitter: number of splits:1
16/03/28 17:06:43 INFO mapreduce.JobSubmitter: Submitting tokens for job: job_1459184200180_0003
16/03/28 17:06:43 INFO impl.YarnClientImpl: Submitted application application_1459184200180_0003
16/03/28 17:06:43 INFO mapreduce.Job: The url to track the job: http://vm-cluster-node1:8088/proxy/application_1459184200180_0003/
16/03/28 17:06:43 INFO mapreduce.Job: Running job: job_1459184200180_0003
16/03/28 17:06:48 INFO mapreduce.Job: Job job_1459184200180_0003 running in uber mode : false
16/03/28 17:06:48 INFO mapreduce.Job:  map 0% reduce 0%
16/03/28 17:06:53 INFO mapreduce.Job:  map 100% reduce 0%
16/03/28 17:06:59 INFO mapreduce.Job:  map 100% reduce 67%
16/03/28 17:07:04 INFO mapreduce.Job:  map 100% reduce 100%
16/03/28 17:07:04 INFO mapreduce.Job: Job job_1459184200180_0003 completed successfully
16/03/28 17:07:04 INFO mapreduce.Job: Counters: 49
	File System Counters
		FILE: Number of bytes read=27059
		FILE: Number of bytes written=515897
		FILE: Number of read operations=0
		FILE: Number of large read operations=0
		FILE: Number of write operations=0
		HDFS: Number of bytes read=275738
		HDFS: Number of bytes written=1499
		HDFS: Number of read operations=12
		HDFS: Number of large read operations=0
		HDFS: Number of write operations=6
	Job Counters 
		Launched map tasks=1
		Launched reduce tasks=3
		Data-local map tasks=1
		Total time spent by all maps in occupied slots (ms)=3267
		Total time spent by all reduces in occupied slots (ms)=9814
		Total time spent by all map tasks (ms)=3267
		Total time spent by all reduce tasks (ms)=9814
		Total vcore-seconds taken by all map tasks=3267
		Total vcore-seconds taken by all reduce tasks=9814
		Total megabyte-seconds taken by all map tasks=3345408
		Total megabyte-seconds taken by all reduce tasks=10049536
	Map-Reduce Framework
		Map input records=5000
		Map output records=5000
		Map output bytes=39301
		Map output materialized bytes=27047
		Input split bytes=144
		Combine input records=0
		Combine output records=0
		Reduce input groups=154
		Reduce shuffle bytes=27047
		Reduce input records=5000
		Reduce output records=154
		Spilled Records=10000
		Shuffled Maps =3
		Failed Shuffles=0
		Merged Map outputs=3
		GC time elapsed (ms)=224
		CPU time spent (ms)=3330
		Physical memory (bytes) snapshot=1008640000
		Virtual memory (bytes) snapshot=6899343360
		Total committed heap usage (bytes)=688390144
	Shuffle Errors
		BAD_ID=0
		CONNECTION=0
		IO_ERROR=0
		WRONG_LENGTH=0
		WRONG_MAP=0
		WRONG_REDUCE=0
	File Input Format Counters 
		Bytes Read=275594
	File Output Format Counters 
		Bytes Written=1499

vagrant@vm-cluster-node1:~/data$ hdfs dfs -ls /user/vagrant/stock/out
```

## Combiner 
   Combiner is optional program,which is executed in Map Phrase. It helps to reduce network traffic for every key values for reducer.



