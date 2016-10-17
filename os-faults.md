OS_Faults performs destructive actions inside an OpenStack cloud. It provides an abstraction layer over different types of cloud deployments. The actions are implemented as drivers (e.g. DevStack driver, Fuel driver, Libvirt driver, IPMI driver).

[Analysis of disruptors supported](https://docs.google.com/spreadsheets/d/1enzIxnpMI3meq-eW9HfDgbMbI8rzFE2NqRolPZgs1sM/edit#gid=0)

*Service-oriented* commands perform specified action against service on
all, on one random node or on the node specified by FQDN:

    <action> <service> service [on (random|one|single|<fqdn> node[s])]

    where:
      action is one of:
        freeze - Pause service execution
        kill - Terminate Service abruptly on all nodes or on particular subset
        plug - Plug Service into network on all nodes or on particular subset
        restart - Restart Service on all nodes or on particular subset
        start - Start Service on all nodes or on particular subset
        terminate - Terminate Service gracefully on all nodes or on particular subset
        unfreeze - Resume service execution
        unplug - Unplug Service out of network on all nodes or on particular subset
      service is one of supported by driver:
        fuel: glance-api, heat-api, heat-engine, keystone, memcached, mysql,
              neutron-l3-agent, neutron-openvswitch-agent, nova-api,
              nova-compute, nova-scheduler, rabbitmq
        devstack: keystone

Examples:
    * "Restart Keystone service" - restarts Keystone service on all nodes.
    * "kill nova-api service on one node" - restarts Nova API on one
      randomly-picked node.

*Node-oriented* commands perform specified action on node specified by FQDN
or set of service's nodes:

    <action> [random|one|single|<fqdn>] node[s] [with <service> service]

    where:
      action is one of:
        connect - Connect nodes to <network_name> network
        disconnect - Disconnect nodes from <network_name> network
        oom - Fill all node's RAM
        poweroff - Power off all nodes abruptly
        poweron - Power on all nodes abruptly
        reboot - Reboot all nodes gracefully
        reset - Reset (cold restart) all nodes
      service is one of supported by driver:
        fuel: glance-api, heat-api, heat-engine, keystone, memcached, mysql,
              neutron-l3-agent, neutron-openvswitch-agent, nova-api,
              nova-compute, nova-scheduler, rabbitmq
        devstack: keystone

Examples:
    * "Reboot one node with mysql" - reboots one random node with MySQL.
    * "Reset node-2.domain.tld node" - reset node node-2.domain.tld.

*Network-oriented* commands are subset of node-oriented and perform network
management operation on selected nodes:

    [connect|disconnect] <network> network on [random|one|single|<fqdn>] node[s]
      [with <service> service]

    where:
      network is one of supported by driver:
        fuel: management, private, public, storage
        devstack: all-in-one
      service is one of supported by driver:
        fuel: glance-api, heat-api, heat-engine, keystone, memcached, mysql,
              neutron-l3-agent, neutron-openvswitch-agent, nova-api,
              nova-compute, nova-scheduler, rabbitmq
        devstack: keystone

Examples:
    * "Disconnect management network on nodes with rabbitmq service" - shuts
      down management network interface on all nodes where rabbitmq runs.
    * "Connect storage network on node-1.domain.tld node" - enables storage
      network interface on node-1.domain.tld.