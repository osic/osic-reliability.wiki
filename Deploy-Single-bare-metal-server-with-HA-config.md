Following [Multi-Node AIO](https://github.com/openstack/openstack-ansible-ops/tree/master/multi-node-aio)

Minimum Requirements:
20 CPU Cores, 124GB Memory, 1.3TB Disk Space


Step 1:   Install Ubuntu 14.04 Server

Step 2:   sudo -i

Step 3:   apt-get install openssh-server -y

Step 4:   apt-get install git -y

Optional: apt-get install ubuntu-desktop

Step 5:   git clone https://github.com/openstack/openstack-ansible-ops

Step 6:   cd openstack-ansible-ops/multi-node-aio

Step 7:   Modify setup-host.sh PARTITION_HOST to true

Optional: Modify host.json for desired cloud nodes

Step 8:   ./build.sh