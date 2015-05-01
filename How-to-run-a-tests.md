Wally requires two files to run a test - configuration file and load template(s).

Configuration file is a [yaml](http://yaml.org/) file describes test options: cluster for tests, sensors configuration, vm spawning configuration, data storage, etc.

Load file is a fio configuration file, extended with simple cycles and variable substitution. No template engine is used, because it parser should be stand-alone. 

Wally reads config file, setup environment, than takes load file, compile it into set of fio task files and run fio simultaneously across all selected nodes. After that store all data into yaml files and
creates some reports. Read more about stages here - [Wally workscheme](https://mirantis.jira.com/wiki/display/MOL/Workscheme), 

There a set of configuration files in configs folder, use them as examples.

Configuration file consists of next sections (all of them are obligatory):

### Clouds
Describes clusters/clouds to be discovered for installing sensors/spawning VM's
Possible clusters is:

    fuel:
        url: http://FUEL_WEB_UI_URL/
        creds: USER:PASSWD@TENANT
        ssh_creds: FUEL_MASTER_SSH_USER:PASSWORD
        openstack_env: OPENSTACK_ENV_NAME

url and creds is a mandatory parameted, rest - aren't.

    openstack:
        OS_TENANT_NAME: TENANT_NAME
        OS_USERNAME: USER_NAME
        OS_PASSWORD: PASSWD
        OS_AUTH_URL: AUTH_URL

just an ordinal Openstack [credentials](http://docs.openstack.org/api/quick-start/content/index.html#Compute_API_Quick_Start). In case if you using Openstack cluster, deployed with already
described Fuel you don't need to provide auth data explicitly, just pass openstack cluster name
as openstack_env parameter in fuel section.

    ceph: SSH_CREDENTIALS_FOR_CEPH_NODE

SSH_CREDENTIALS_FOR_CEPH_NODE - is either 'local' if you computer is connected to ceph cluster (you can check this by executing `ceph -s`) or complete ssh credentials in one of next formats:

* ssh://user:passwd@ip_host:port
* ssh://user:passwd@ip_host
* ssh://user@ip_host:port
* ssh://user@ip_host
* ssh://ip_host:port
* ssh://ip_host
* ssh://user@ip_host:port:path_to_key_file
* ssh://user@ip_host::path_to_key_file
* ssh://ip_host:port:path_to_key_file
* ssh://ip_host::path_to_key_file

Current user would be used, if one not provided explicitly, ~/.ssh/id_rsa would be used as a
keyfile if neither keyfile nor password is provided.

### discover
Coma separated list of clusters to be discovered. Allowed items are:

* fuel+openstack
* ceph
* openstack
* fuel_openrc_only - means "just grab openstack credentials from Fuel"

During discovery Wally would found nodes and assign roles to them. This data is used to collect and process load data selectively and to run tests as well.


### explicit_nodes
List of already existing nodes with they roles.

    explicit_nodes:
        "SSH_CREDENTIALS1": ROLES
        "SSH_CREDENTIALS2": ROLES
        ....

where ROLES is a coma separated list of next roles(same roles would be assigned to nodes during discovery):

* testnode - tests would be executed on this node
* compute - this node runs VM's
* cinder - openstack storage node
* ceph-osd - at least one ceph OSD daemon is running on this node
* ceph-mon - ceph MON is running on this node

### internal

    internal:
        var_dir_root: /tmp/perf_tests << Set directory to store all data

### logging

    logging:
        extra_logs: 1 << Set DEBUG level for logs

### sensors

Load sensors settings. The main part is roles_mapping section, where you select which sensors
to collect from what type of nodes. Here is a typical configuration

sensors:
    roles_mapping:
        testnode: system-cpu, block-io
        compute: system-cpu
        ceph-osd: system-cpu, block-io

Allowed types of sensor are:

* block-io << block devices
* net-io << network
* system-cpu << CPU
* system-ram << RAM
* perprocess-cpu << per-process CPU
* perprocess-ram << per-process RAM

### node_configs
Contains configurations for nodes to be spawned. Contains set of blocks, each contains set of VM settins.
Use openstack documentation for meaning of particular option.

    node_configs:
        wally_1024:
            image:
                name: wally_ubuntu
                url: https://cloud-images.ubuntu.com/trusty/current/trusty-server-cloudimg-amd64-disk1.img
                creds: "ssh://ubuntu@{ip}::{private_key_path}" # should always has {ip} and
                                                               # {private_key_path} sections
            flavor:
                name: wally_1024
                hdd_size: 50
                ram_size: 1024
                cpu_count: 1

            vol_sz: 30
            keypair_name: wally_vm_key # will create this keypair, if not exists
            name_templ: wally-{group}-{id}  # should always has {group} and {id}
            aa_group_name: wally-aa-{0} # should always has {0}
            security_group: wally_ssh_to_everyone # will create this group, if not exists

### tests

VM spawning type and count.

tests:
    - start_test_nodes:
        openstack:
            creds: ENV # take openstack credentials from environment - on case if you run 'source openrc'
                       # in console. Also may use 'cloud' - to use credentials from clouds section
                       # or supply a path to openrc file
            count: x1  # either exact vm count, or xNUM - in this case would spawn NUM VM's per compute node
            cfg_name: wally_1024
            network_zone_name: net04
            flt_ip_pool: net04_ext

        tests:         # list of test to run
            - io:      # test type, only io for now
                cfg: ceph   # load file path, or load name for loads, supplied with wally
                params:   # load file parameters
                    FILENAME: /dev/vdb
                    NUM_ROUNDS: 7

In case if you don't need to create vm:

tests:
    - io:
        cfg: ceph
        params:
            FILENAME: /dev/vdb
            NUM_ROUNDS: 7

io test group options:
* prefill_files - bool, true by default, fill files with 0x00 data using dd
* use_sudo - bool, true by default, use sudo to run commands on test node
* test_logging - bool, false by default, log information about tests, which are executed
* cfg - str, either test name, if test supplied with wally, or path to load file. All wally tests are
located in wallt/suits/io dorectory.

Tests, available with wally:

* hdd - [[HDD|How to test HDD]] test suite
* ceph - [[Ceph with Openstack|How to test Ceph in Openstack (Fuel)]] [[Ceph without Openstack|How to test Ceph without Openstack]] test suites
* check_distribution (data post processing and reports under development) - run a lot of small tests, plot distribution histogram and provide some stat info 
* check_linearity (reports under development) - run tests with different block sizes and check results [linearity](https://mirantis.jira.com/wiki/display/MOL/Procedure+and+tests+selection)
* vm_count_ec2 (under development) - check how many VM's with EC2 SLA (BW - 60MiBps, 100 IOPS, 30ms lat) can run this cloud

