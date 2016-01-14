== Jenkins Cloud Slaves provisioning
 * SSL, UsernamePassword based credentials to docker connection.
 * Slave image pulling strategies.
 * Exact configuration for container lifecycle:
   * pull
   * create
   * start
   * stop
   * remove
 * Jenkins slaves connection:
  * JNLP (requires working access from slave to master)
  * SSH (requires working access from master to slave)