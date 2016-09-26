Welcome to the osic-reliability wiki!

Similar Projects:
* [[Cloud99]]



* Discovery
  * What is out there
     1. [Mirantis HA tests](https://github.com/Mirantis/openstack-ha-tests): Very basic. Not active dev
     2. [OpenStack Browbeat](https://github.com/openstack/browbeat): Actively supported. Not specific for chaos
     3. [Chaos Lemur](https://github.com/strepsirrhini-army/chaos-lemur): Very basic. No active dev
     4. [Cloud99](https://github.com/cisco-oss-eng/Cloud99/): Expandable. No active dev
     5. [Chaos Monkey] (https://github.com/Netflix/SimianArmy): Actively supported. AWS specific
     6. [DiRT]: Googles initiative. Its a disaster recovery tool which is not aligned to what we are looking for.

  * Make a list with tech info and what that tool is doing (what is reliability to those creators)
  * Can we use one of them
* Monitoring
  * How is Denise’s team using/collecting data
    * [InfluxDB](https://www.influxdata.com/time-series-platform/influxdb/)
    * [Kapacitor](https://www.influxdata.com/time-series-platform/kapacitor/)
    * [telegraf](https://github.com/influxdata/telegraf)
    * [MaaS](https://github.com/rcbops/rpc-openstack/tree/master/maas)
  * How/What are the runners that are collecting data (see above)
  * How do display and retain the data.
    * [Grafana](http://grafana.org/)
  * Other tools to explore:
    * [snap](http://snap-telemetry.io/)
    * [shinken](http://www.shinken-monitoring.org/)
* Failure Scenarios
  * Talk to operators – what is reliability
  * Talk to Ops/Melvin - what is reliability
  * Combine list of tests used on tools we looked at and the interviews/surveys
  * Select which tests we want to use as R0
  * [[List of Failures]]
* Reporting/Results
  * How do we compare?
    1. Cloud Services KPIs
       * Time between failure and recovery
    2. Hardware KPIs
    3. Network KPIs
  * How do display and retain the data.
    1. Realtime analysis and exploration.
    2. Incident response and analysis.
    3. Storyboard


[[SLA Comparisons]]