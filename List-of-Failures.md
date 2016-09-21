* CPU is under extreme load
* HDD is under extreme load
* RAM is under extreme load
* Network is under extreme load
* A node goes down (either reboot or dropped off the network)
* A node is isolated from the network for X minutes then rejoins
* HDD corruption
* HDD full
* HDD failure
* Cloud controller goes down
* RabbitMQ failures (details?)
  * Partitions
  * other?
  * note: sounds like RabbitMQ is a common source of significant failures (source: David Lyle)
* [Fault Genes](https://docs.google.com/spreadsheets/d/1sekKLp7C8lsTh-niPHNa2QLk5kzEC_2w_UsG6ifC-Pw)
* Network Connection Failures
* Controller node dies
* Various services on a controller die
* API call saturation for various services
* Network slowdowns
* Network saturation
* multi-region issues
  * syncing, especially Keystone
* firewall failures
  * ports closed
* Emulate MySQL deadlock
* Load balancer failure
