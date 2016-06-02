From 4 data access interfaces, provided by ceph wally support at the moment only [rbd](http://ceph.com/docs/master/rbd/rbd/). [REST API](http://ceph.com/docs/master/radosgw/) would be supported next, than we would add [rados](http://ceph.com/docs/master/rados/api/) tests. There No plans for special [cephfs](http://ceph.com/docs/master/cephfs/) test.

To run test on rbd disk you need to mount it somewhere - follow [ceph rbd](http://ceph.com/docs/master/start/quick-rbd/). It's better to use separated test nodes to avoid having part of you requests to be served locally.

Once you mount rbd disks to test nodes - take ceph_raw_example.yaml and update it with you test nodes info.
