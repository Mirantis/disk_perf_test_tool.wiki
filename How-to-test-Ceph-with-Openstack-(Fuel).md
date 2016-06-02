From 4 data access interfaces, provided by ceph wally support at the moment only [rbd](http://ceph.com/docs/master/rbd/rbd/). [REST API](http://ceph.com/docs/master/radosgw/) would be supported next, than we would add [rados](http://ceph.com/docs/master/rados/api/) tests. There No plans for special [cephfs](http://ceph.com/docs/master/cephfs/) test.

In order to test ceph with Openstack you need to spawn VM with disk, connected via rbd. Cinder volumes on Ceph better serve this purpose, as they have no FS overhead. But root disk can be used as well.
In order to check, that you testing rbd and not other disk type - during the test go to compute node, where test vm was spawned and check with `virsh dumpxml libvirt_VM_ID`. Or check performance counters.

Use ceph_raw_example.yaml from configs folder and update it, accordingly to you setup.

