This page is specifically pulling out control plane features of various SLAs.  

It appears that control plane uptime is a very infrequently mentioned part of most cloud SLAs.

* [Google Cloud Services SLA](https://cloud.google.com/compute/sla)

  * Any downtime less than 5 minutes is not considered an downtime (for compute)
  * Downtime does NOT include scheduled downtime

* [Google Cloud Storage SLA](https://cloud.google.com/storage/sla)
  * Any downtime less than 10 minutes is not considered a "downtime period"
  * Downtime is defined as a >5% error rate, as measured on the server
  * Requires client to perform exponential backoff of requests up to at least 32 seconds between requests in case of a failure scenario

* [Amazon EC2 SLA](https://aws.amazon.com/ec2/sla/)
  * Any official downtime requires more than 1 availability zone to be impacted
  * “Unavailable” and “Unavailability” mean:
    * For Amazon EC2, when all of your running instances have no external connectivity.
    * For Amazon EBS, when all of your attached volumes perform zero read write IO, with pending IO in the queue.
  

* [Rackspace SLA] (https://www.rackspace.com/information/legal/cloud/sla)
  * API errors are defined as those that return a 5xx error, or no response because the API is not available
  * Monthly availability defined as "1 – (total API Errors)/(total Valid API Requests)."
  * Control plane SLA guarantees 99.9% uptime

  
