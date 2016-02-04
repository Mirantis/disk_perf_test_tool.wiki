# Testing oslo.messaging 

### Preparation
Clone this repo

    git clone https://github.com/Mirantis/disk_perf_test_tool.git
    git checkout omg

install requirements from _requirements.txt_

Config file
Create config file 
Use configs-examples/omg.yaml as template.
Add your fuel credentials, openstack env name and tests you want to run.

### Run wally

    python -m wally test test configs-examples/omg.yaml

Test will be run on all nodes with roles put in discover section of config.

On first run wally will run preparation on each node:
create virtualenv for tests
install needed packages, download and install oslo.messaging

### Testing
Script starts \<num_servers\> rpc-servers simulator processes and one rpc-client process with \<num_clients\> client threads. 

Simulator proccesses run for defined period of time (/<timeout/> in config)
Client receives list of targets to use (\<topic\>.\<server\>)
Targets are product of topics and all servers that we use for testing. So min number of clients should be  num_topics * num_nodes.

After tests finished we collect number of sent messages from client log and number of received messages from servers logs

### Bugs and limitations:
1. Zmq: config file for zmq is hardcoded in wally/suits/omgbench/run.sh lines 66-68
2. rpc-servers for creating target are taken from /etc/hosts. In line 80 controller's hostnames are removed from output (grep -v \<node-name\>)
3. Setting node_limit will not affect targets used (we will try to send messages for non-existed targets).
4. Works only with in openstack env. Will not work with explicit nodes because /etc/hosts file used