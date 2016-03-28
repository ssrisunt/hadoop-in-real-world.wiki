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
hadoop jar /home/vagrant/jars/maximumcloseprice-1.0.jar com.srisunt.MaxClosePrice /user/vagrant/stock/in /user/vagrant/stock/out
16/03/28 17:44:49 INFO client.RMProxy: Connecting to ResourceManager at vm-cluster-node1/10.211.55.100:8032
16/03/28 17:44:49 WARN mapreduce.JobResourceUploader: Hadoop command-line option parsing not performed. Implement the Tool interface and execute your application with ToolRunner to remedy this.
16/03/28 17:44:50 INFO input.FileInputFormat: Total input paths to process : 2
16/03/28 17:44:50 INFO mapreduce.JobSubmitter: number of splits:2
16/03/28 17:44:50 INFO mapreduce.JobSubmitter: Submitting tokens for job: job_1459184200180_0006
16/03/28 17:44:50 INFO impl.YarnClientImpl: Submitted application application_1459184200180_0006
16/03/28 17:44:50 INFO mapreduce.Job: The url to track the job: http://vm-cluster-node1:8088/proxy/application_1459184200180_0006/
16/03/28 17:44:50 INFO mapreduce.Job: Running job: job_1459184200180_0006
16/03/28 17:44:55 INFO mapreduce.Job: Job job_1459184200180_0006 running in uber mode : false
16/03/28 17:44:55 INFO mapreduce.Job:  map 0% reduce 0%
16/03/28 17:45:01 INFO mapreduce.Job:  map 100% reduce 0%
16/03/28 17:45:09 INFO mapreduce.Job:  map 100% reduce 67%
16/03/28 17:45:13 INFO mapreduce.Job:  map 100% reduce 100%
16/03/28 17:45:13 INFO mapreduce.Job: Job job_1459184200180_0006 completed successfully
16/03/28 17:45:13 INFO mapreduce.Job: Counters: 49
	File System Counters
		FILE: Number of bytes read=74084
		FILE: Number of bytes written=725599
		FILE: Number of read operations=0
		FILE: Number of large read operations=0
		FILE: Number of write operations=0
		HDFS: Number of bytes read=839233
		HDFS: Number of bytes written=2548
		HDFS: Number of read operations=15
		HDFS: Number of large read operations=0
		HDFS: Number of write operations=6
	Job Counters 
		Launched map tasks=2
		Launched reduce tasks=3
		Data-local map tasks=2
		Total time spent by all maps in occupied slots (ms)=7936
		Total time spent by all reduces in occupied slots (ms)=10205
		Total time spent by all map tasks (ms)=7936
		Total time spent by all reduce tasks (ms)=10205
		Total vcore-seconds taken by all map tasks=7936
		Total vcore-seconds taken by all reduce tasks=10205
		Total megabyte-seconds taken by all map tasks=8126464
		Total megabyte-seconds taken by all reduce tasks=10449920
	Map-Reduce Framework
		Map input records=15000
		Map output records=15000
		Map output bytes=129751
		Map output materialized bytes=74199
		Input split bytes=290
		Combine input records=0
		Combine output records=0
		Reduce input groups=251
		Reduce shuffle bytes=74199
		Reduce input records=15000
		Reduce output records=251
		Spilled Records=30000
		Shuffled Maps =6
		Failed Shuffles=0
		Merged Map outputs=6
		GC time elapsed (ms)=368
		CPU time spent (ms)=5360
		Physical memory (bytes) snapshot=1471639552
		Virtual memory (bytes) snapshot=8594993152
		Total committed heap usage (bytes)=1085276160
	Shuffle Errors
		BAD_ID=0
		CONNECTION=0
		IO_ERROR=0
		WRONG_LENGTH=0
		WRONG_MAP=0
		WRONG_REDUCE=0
	File Input Format Counters 
		Bytes Read=838943
	File Output Format Counters 
		Bytes Written=2548
vagrant@vm-cluster-node1:~/data$ hadoop jar /home/vagrant/jars/maximumclosepricecombiner-1.0.jar com.srisunt.MaxClosePrice /user/vagrant/stock/in /user/vagrant/stock/outCombiner
16/03/28 17:45:32 INFO client.RMProxy: Connecting to ResourceManager at vm-cluster-node1/10.211.55.100:8032
16/03/28 17:45:32 WARN mapreduce.JobResourceUploader: Hadoop command-line option parsing not performed. Implement the Tool interface and execute your application with ToolRunner to remedy this.
16/03/28 17:45:33 INFO input.FileInputFormat: Total input paths to process : 2
16/03/28 17:45:33 INFO mapreduce.JobSubmitter: number of splits:2
16/03/28 17:45:33 INFO mapreduce.JobSubmitter: Submitting tokens for job: job_1459184200180_0007
16/03/28 17:45:34 INFO impl.YarnClientImpl: Submitted application application_1459184200180_0007
16/03/28 17:45:34 INFO mapreduce.Job: The url to track the job: http://vm-cluster-node1:8088/proxy/application_1459184200180_0007/
16/03/28 17:45:34 INFO mapreduce.Job: Running job: job_1459184200180_0007
16/03/28 17:45:39 INFO mapreduce.Job: Job job_1459184200180_0007 running in uber mode : false
16/03/28 17:45:39 INFO mapreduce.Job:  map 0% reduce 0%
16/03/28 17:45:45 INFO mapreduce.Job:  map 100% reduce 0%
16/03/28 17:45:52 INFO mapreduce.Job:  map 100% reduce 67%
16/03/28 17:45:56 INFO mapreduce.Job:  map 100% reduce 100%
16/03/28 17:45:56 INFO mapreduce.Job: Job job_1459184200180_0007 completed successfully
16/03/28 17:45:56 INFO mapreduce.Job: Counters: 49
	File System Counters
		FILE: Number of bytes read=74084
		FILE: Number of bytes written=725639
		FILE: Number of read operations=0
		FILE: Number of large read operations=0
		FILE: Number of write operations=0
		HDFS: Number of bytes read=839233
		HDFS: Number of bytes written=2548
		HDFS: Number of read operations=15
		HDFS: Number of large read operations=0
		HDFS: Number of write operations=6
	Job Counters 
		Launched map tasks=2
		Launched reduce tasks=3
		Data-local map tasks=2
		Total time spent by all maps in occupied slots (ms)=7608
		Total time spent by all reduces in occupied slots (ms)=10252
		Total time spent by all map tasks (ms)=7608
		Total time spent by all reduce tasks (ms)=10252
		Total vcore-seconds taken by all map tasks=7608
		Total vcore-seconds taken by all reduce tasks=10252
		Total megabyte-seconds taken by all map tasks=7790592
		Total megabyte-seconds taken by all reduce tasks=10498048
	Map-Reduce Framework
		Map input records=15000
		Map output records=15000
		Map output bytes=129751
		Map output materialized bytes=74199
		Input split bytes=290
		Combine input records=0
		Combine output records=0
		Reduce input groups=251
		Reduce shuffle bytes=74199
		Reduce input records=15000
		Reduce output records=251
		Spilled Records=30000
		Shuffled Maps =6
		Failed Shuffles=0
		Merged Map outputs=6
		GC time elapsed (ms)=407
		CPU time spent (ms)=5600
		Physical memory (bytes) snapshot=1471225856
		Virtual memory (bytes) snapshot=8614387712
		Total committed heap usage (bytes)=1084751872
	Shuffle Errors
		BAD_ID=0
		CONNECTION=0
		IO_ERROR=0
		WRONG_LENGTH=0
		WRONG_MAP=0
		WRONG_REDUCE=0
	File Input Format Counters 
		Bytes Read=838943
	File Output Format Counters 
		Bytes Written=2548
```

## Combiner 
   Combiner is optional program,which is executed in Map Phrase. It helps to reduce network traffic for every key values for reducer. Combiner works with reducer class if not impact on result (Max, Min, Sum will work but not Avg).

For example Average of Stock Price:

Correct average is 70.4 but with Combiner, wrong average 69.58.

![Sample Problem](images/combiner_avg_wrong.jpg)

```
$ hadoop jar /home/vagrant/jars/maximumclosepricecombiner-1.0.jar com.srisunt.MaxClosePriceCombiner /user/vagrant/stock/in /user/vagrant/stock/outCombiner
16/03/28 17:48:23 INFO client.RMProxy: Connecting to ResourceManager at vm-cluster-node1/10.211.55.100:8032
16/03/28 17:48:23 WARN mapreduce.JobResourceUploader: Hadoop command-line option parsing not performed. Implement the Tool interface and execute your application with ToolRunner to remedy this.
16/03/28 17:48:24 INFO input.FileInputFormat: Total input paths to process : 2
16/03/28 17:48:24 INFO mapreduce.JobSubmitter: number of splits:2
16/03/28 17:48:24 INFO mapreduce.JobSubmitter: Submitting tokens for job: job_1459184200180_0008
16/03/28 17:48:24 INFO impl.YarnClientImpl: Submitted application application_1459184200180_0008
16/03/28 17:48:24 INFO mapreduce.Job: The url to track the job: http://vm-cluster-node1:8088/proxy/application_1459184200180_0008/
16/03/28 17:48:24 INFO mapreduce.Job: Running job: job_1459184200180_0008
16/03/28 17:48:29 INFO mapreduce.Job: Job job_1459184200180_0008 running in uber mode : false
16/03/28 17:48:29 INFO mapreduce.Job:  map 0% reduce 0%
16/03/28 17:48:36 INFO mapreduce.Job:  map 100% reduce 0%
16/03/28 17:48:43 INFO mapreduce.Job:  map 100% reduce 67%
16/03/28 17:48:46 INFO mapreduce.Job:  map 100% reduce 100%
16/03/28 17:48:47 INFO mapreduce.Job: Job job_1459184200180_0008 completed successfully
16/03/28 17:48:47 INFO mapreduce.Job: Counters: 49
	File System Counters
		FILE: Number of bytes read=2169
		FILE: Number of bytes written=582587
		FILE: Number of read operations=0
		FILE: Number of large read operations=0
		FILE: Number of write operations=0
		HDFS: Number of bytes read=839233
		HDFS: Number of bytes written=2548
		HDFS: Number of read operations=15
		HDFS: Number of large read operations=0
		HDFS: Number of write operations=6
	Job Counters 
		Launched map tasks=2
		Launched reduce tasks=3
		Data-local map tasks=2
		Total time spent by all maps in occupied slots (ms)=7785
		Total time spent by all reduces in occupied slots (ms)=9687
		Total time spent by all map tasks (ms)=7785
		Total time spent by all reduce tasks (ms)=9687
		Total vcore-seconds taken by all map tasks=7785
		Total vcore-seconds taken by all reduce tasks=9687
		Total megabyte-seconds taken by all map tasks=7971840
		Total megabyte-seconds taken by all reduce tasks=9919488
	Map-Reduce Framework
		Map input records=15000
		Map output records=15000
		Map output bytes=129751
		Map output materialized bytes=2217
		Input split bytes=290
		Combine input records=15000
		Combine output records=251
		Reduce input groups=251
		Reduce shuffle bytes=2217
		Reduce input records=251
		Reduce output records=251
		Spilled Records=502
		Shuffled Maps =6
		Failed Shuffles=0
		Merged Map outputs=6
		GC time elapsed (ms)=362
		CPU time spent (ms)=5040
		Physical memory (bytes) snapshot=1489813504
		Virtual memory (bytes) snapshot=8604946432
		Total committed heap usage (bytes)=1085276160
	Shuffle Errors
		BAD_ID=0
		CONNECTION=0
		IO_ERROR=0
		WRONG_LENGTH=0
		WRONG_MAP=0
		WRONG_REDUCE=0
	File Input Format Counters 
		Bytes Read=838943
	File Output Format Counters 
		Bytes Written=2548

```

![Sample Problem](images/combiner.jpg)

Combine records : 251 but 0 for previous run with combiner.
```
        Combine input records=15000
        Combine output records=251
```
## Counter

Use Counter to debug data.

Example - Print Count HIGH or LOW volume and total should match to total records.

Code -
```
public class MaxClosePriceMapper extends
        Mapper<LongWritable, Text, Text, FloatWritable> {

    public enum Volume {
        HIGH_VOLUME,
        LOW_VOLUME
    }

    @Override
    public void map(LongWritable key, Text value, Context context)
            throws IOException, InterruptedException {

        String line = value.toString();
        String[] items = line.split(",");

        String stock = items[1];
        Float closePrice = Float.parseFloat(items[6]);


        int volumne = Integer.parseInt(items[7]);

        if(volumne>=500000)
            context.getCounter(Volume.HIGH_VOLUME).increment(1);
        else
            context.getCounter(Volume.LOW_VOLUME).increment(1);

        context.write(new Text(stock), new FloatWritable(closePrice));

    }

}
```

Run -
```
$ hadoop jar /home/vagrant/jars/maximumclosepricecounter-1.0.jar com.srisunt.MaxClosePriceCounter /user/vagrant/stock/in /user/vagrant/stock/outCounter 
16/03/28 18:12:01 INFO client.RMProxy: Connecting to ResourceManager at vm-cluster-node1/10.211.55.100:8032
16/03/28 18:12:01 WARN mapreduce.JobResourceUploader: Hadoop command-line option parsing not performed. Implement the Tool interface and execute your application with ToolRunner to remedy this.
16/03/28 18:12:02 INFO input.FileInputFormat: Total input paths to process : 2
16/03/28 18:12:02 INFO mapreduce.JobSubmitter: number of splits:2
16/03/28 18:12:02 INFO mapreduce.JobSubmitter: Submitting tokens for job: job_1459184200180_0009
16/03/28 18:12:03 INFO impl.YarnClientImpl: Submitted application application_1459184200180_0009
16/03/28 18:12:03 INFO mapreduce.Job: The url to track the job: http://vm-cluster-node1:8088/proxy/application_1459184200180_0009/
16/03/28 18:12:03 INFO mapreduce.Job: Running job: job_1459184200180_0009
16/03/28 18:12:08 INFO mapreduce.Job: Job job_1459184200180_0009 running in uber mode : false
16/03/28 18:12:08 INFO mapreduce.Job:  map 0% reduce 0%
16/03/28 18:12:14 INFO mapreduce.Job:  map 100% reduce 0%
16/03/28 18:12:21 INFO mapreduce.Job:  map 100% reduce 67%
16/03/28 18:12:25 INFO mapreduce.Job:  map 100% reduce 100%
16/03/28 18:12:26 INFO mapreduce.Job: Job job_1459184200180_0009 completed successfully
16/03/28 18:12:26 INFO mapreduce.Job: Counters: 51
	File System Counters
		FILE: Number of bytes read=74084
		FILE: Number of bytes written=725634
		FILE: Number of read operations=0
		FILE: Number of large read operations=0
		FILE: Number of write operations=0
		HDFS: Number of bytes read=839233
		HDFS: Number of bytes written=2548
		HDFS: Number of read operations=15
		HDFS: Number of large read operations=0
		HDFS: Number of write operations=6
	Job Counters 
		Launched map tasks=2
		Launched reduce tasks=3
		Data-local map tasks=2
		Total time spent by all maps in occupied slots (ms)=8310
		Total time spent by all reduces in occupied slots (ms)=10822
		Total time spent by all map tasks (ms)=8310
		Total time spent by all reduce tasks (ms)=10822
		Total vcore-seconds taken by all map tasks=8310
		Total vcore-seconds taken by all reduce tasks=10822
		Total megabyte-seconds taken by all map tasks=8509440
		Total megabyte-seconds taken by all reduce tasks=11081728
	Map-Reduce Framework
		Map input records=15000
		Map output records=15000
		Map output bytes=129751
		Map output materialized bytes=74199
		Input split bytes=290
		Combine input records=0
		Combine output records=0
		Reduce input groups=251
		Reduce shuffle bytes=74199
		Reduce input records=15000
		Reduce output records=251
		Spilled Records=30000
		Shuffled Maps =6
		Failed Shuffles=0
		Merged Map outputs=6
		GC time elapsed (ms)=378
		CPU time spent (ms)=5850
		Physical memory (bytes) snapshot=1496944640
		Virtual memory (bytes) snapshot=8618254336
		Total committed heap usage (bytes)=1084227584
	Shuffle Errors
		BAD_ID=0
		CONNECTION=0
		IO_ERROR=0
		WRONG_LENGTH=0
		WRONG_MAP=0
		WRONG_REDUCE=0
	com.srisunt.MaxClosePriceMapper$Volume
		HIGH_VOLUME=2339
		LOW_VOLUME=12661
	File Input Format Counters 
		Bytes Read=838943
	File Output Format Counters 
		Bytes Written=2548

```

