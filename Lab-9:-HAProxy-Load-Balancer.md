# HAProxy
## Define the front-end
* This is the IP that remote users connect to
* Often referred to as VIP (Virtual IP)
* Edit /etc/haproxy/haproxy.cfg
* Under #define frontend, add the following lines:
   * frontend _web-srv-pool-1_ This creates a VIP for a server pool called _web-srv-pool-1_
   * bind *:80  This tells the pool to use the HAProxy server's IP and port 80
   * default_backend _web_servers_  This will be the group name for the backend servers group
* Under #define backend, add the following lines:
   * backend _web_servers_  creates group called _web_servers_
   * balance roundrobin    uses the roundrobin method for balancing
   * server server1 [server1 IP]:80  defines the servers on the backend
   * server server2 [server2 IP]:80