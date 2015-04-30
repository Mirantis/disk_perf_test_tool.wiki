#### The next test parameters are selected:

Common parameters:
* vm_count = 1 (no VM, only local host)
* number retries = 7 (**under disscussion**)
* size = 10G
* ramp_time = 5
* runtime = 30

Tests:
* 4k, randwrite, sync, th_count={1, 5, 10, 15, 20, 30, 40, 80}
* 4k, randread, direct, th_count={1, 5, 10, 15, 20, 30, 40, 80}
* 4k, randwrite, direct, th_count=1
* 1m, read, direct, th_count=1
* 1m, write, direct, th_count=1

#### Selection reasoning

##### Absence of async mode

In async mode all requests are goes to RAM buffer first, and then, eventually, hit the disk.
Write performance consists of two main stages - buffers filling, when write performance
depends only on CPU and RAM performance and second stage, when buffers are filled and no new 
data can be written into buffer until some old data gets written to disk from buffer.
There two processes are happened with write requests before they goes from buffer to driver write queue:

* Reordering
* Merging

First of requests are reordered to avoid large HDD heads movements, also if there two requests, for consequence parts of disk - they would be merged into one single request. Possibility to merge two blocks are BUFFER_SIZE / TEST_FILE_SIZE in case of even distribution and larger in case of any real random generator. There also OS buffer manager involved to decide which block should be written first.

As results:

* We need to skip first buffer-fill stage, better using large enough ramp_time value (~1min)
* When buffer was filled - performance would be equals to direct write, as direct allows to reorder requests
as optimal, as async due to large driver reorder queue. The only real difference is in requests merging,
which isn't relay on disk performance, but only on you disk cache size, file size and random distribution in load tool.

That's mean that we can estimate async performance from direct performance quite reliable.

ASYNC_IOPS_4k = DIRECT_IOPS_4k * (1 + BUFFER_SIZE / TEST_FILE_SIZE), 
if (BUFFER_SIZE / TEST_FILE_SIZE) << 1 (<< means much smaller)

ASYNC_BW_1M = DIRECT_BW_1M, as this is maximum write performance and merging has no effects on linear operations.

*NEED TO ATTACH DIRECT VS ASYNC PERFORMANCE COMPARISON PLOT*


##### Absence of block other sizes, than 4k and 1M
https://mirantis.jira.com/wiki/display/MOL/Procedure+and+tests+selection

##### Only one thread for direct write

##### Thread limitation for read/sync write modes

##### Only one thread for sequential operations

##### File size

##### Test run and rumpup times

##### Number of retries

##### Results distribution



