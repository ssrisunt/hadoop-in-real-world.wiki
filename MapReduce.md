### Overview

MapReduce is a framework for processing parallelizable problems across huge datasets using a large number of computers (nodes), collectively referred to as a cluster (if all nodes are on the same local network and use similar hardware) or a grid (if the nodes are shared across geographically and administratively distributed systems, and use more heterogenous hardware). Processing can occur on data stored either in a filesystem (unstructured) or in a database (structured). MapReduce can take advantage of the locality of data, processing it near the place it is stored in order to reduce the distance over which it must be transmitted.

* Map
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
 