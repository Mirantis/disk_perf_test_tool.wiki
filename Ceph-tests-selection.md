Next tests are included into default ceph suite.

Common parameters:

* size=30G
* ramp_time=5
* runtime=30

Tests:
* randwrite, 4KiB, sync, th_count={1, 5, 10, 15, 40}
* randwrite, 4KiB, direct, th_count=1
* randread, 4KiB, direct, th_count={1, 5, 10, 15, 40}
* randwrite, 16MiB, direct, th_count={1, 2, 3, 10}
* randread, 16MiB, direct, th_count={1, 2, 3, 10}

### Selection reasoning
To be written
####

