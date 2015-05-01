Wally is a performance test tool for block storage(s).

Wally has next features:

* A set of crafted and polished test suites to get reliable performance report for hdd/ceph in short time (~ 2h). Build-in suites produces html reports with plots
* Test performance of block devices or files
* Run test on set of nodes simultaneously
* Test preexisting nodes or spawn new using Openstack
* Integration with Ceph, Openstack and [Fuel](https://wiki.openstack.org/wiki/Fuel)
* Bottleneck hunter(c)(r) and resource usage calculator
* Easy to use load configuration files

Wally don't creates a load itself, it uses [fio](http://git.kernel.dk/?p=fio.git;a=summary) instead
and process it results. 

Read more about:

* [[How to run wally]]
* [[How to test HDD]]
* [[How to test Ceph with Openstack (Fuel)]]
* [[How to test Ceph without Openstack]]
* [[What tests wally run for HDD and why|HDD tests selection]]
* [[What tests wally run for Ceph and why|Ceph tests selection]]
