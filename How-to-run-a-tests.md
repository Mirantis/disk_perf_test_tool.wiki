Wally requires two files to run a test - configuration file and load template(s).

Configuration file is a [yaml](http://yaml.org/) file describes test options: cluster for tests, sensors configuration, vm spawning configuration, data storage, etc.

Load file is a fio configuration file, extended with simple cycles and variable substitution. No template engine is used, because it parser should be stand-alone.

Configuration file consists of next sections:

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

just an ordinal Openstack [credentials](http://docs.openstack.org/api/quick-start/content/index.html#Compute_API_Quick_Start)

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




        

