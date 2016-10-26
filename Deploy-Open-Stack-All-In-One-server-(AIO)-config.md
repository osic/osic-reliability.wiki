Minimum Requirements: 8vCPU's, 50GB free disk space on the root partition and 8GB RAM.

Step 1: Install Ubuntu 14.04 Server

Step 2: sudo su

Step 3: apt-get install git -y

Step 4: apt-get update -y

Step 5: export BRANCH=stable/newton

Step 6: export REPO=https://github.com/openstack/openstack-ansible

Step 7: git clone ${REPO} /opt/openstack-ansible

Step 8: cd /opt/openstack-ansible && git checkout ${BRANCH}

Step 9: cd /opt/openstack-ansible && scripts/bootstrap-ansible.sh

Step 10: cd /opt/openstack-ansible && scripts/bootstrap-aio.sh

Step 11: cd /opt/openstack-ansible && scripts/run-playbooks.sh