Wally is a performance test tool for block storage(s).

Wally has next features:

* Has a set of crafted and polished test suites to get reliable performance report for hdd/ceph in short time (~ 2h). Build-in suites produces html reports with plots
* Test performance of block devices or files
* Run test on set of nodes simultaneously
* Test preexisting nodes or spawn new using Openstack
* Integration with Ceph, Openstack and [Fuel](https://wiki.openstack.org/wiki/Fuel)
* Collect load data from you environment nodes to find a bottlenecks and to calculate how many work needs to be done to provide test node with data
* Allow to describe a load with fio configuration files, powered with simple cycles and variables substitution

Wally don't creates a load itself, it uses [fio](http://git.kernel.dk/?p=fio.git;a=summary) instead.