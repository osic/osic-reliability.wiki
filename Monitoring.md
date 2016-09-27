1. Basic cloud services monitoring:
   * is the service running?
     * Success: Services should be running all the time on an HA environment
     * Failure: downtime period
   * how long does it take to respond?
     * Success: Services should take the same average amount of time to respond 99% of the time
     * Failure: Service fail to respond in average time, timeout occurred
   * is it delivering the correct contents?
     * Success: Data returned by the services should always be accurate
     * Failure: Data is corrupted/truncated in case of failure
   * time threshold between failure and recovery