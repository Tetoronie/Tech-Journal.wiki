# HAProxy
## Define the front-end and back-end
* This is the IP that remote users connect to
* Often referred to as VIP (Virtual IP)
* Edit /etc/haproxy/haproxy.cfg
* Under #define frontend, add the following lines:
   * frontend _web-srv-pool-1_ : This creates a VIP for a server pool called _web-srv-pool-1_
   * bind *:80  : This tells the pool to use the HAProxy server's IP and port 80
   * default_backend _web_servers_  : This will be the group name for the backend servers group
* Under #define backend, add the following lines:
   * backend _web_servers_  : creates group called _web_servers_
   * balance roundrobin    : uses the roundrobin method for balancing
   * server server1 [server1 IP]:80  defines the servers on the backend
   * server server2 [server2 IP]:80
* Restart haproxy

## Enable HAProxy Logging
* Edit /etc/rsyslog.conf
* Uncomment lines 15 & 16
   * $ModLoad imudp
   * $UDPSeverRun 514
* Add one line 17:
   * $AllowedSender UDP, 127.0.0.1
* Add to end of line 54:
   * _*.info;mail.none;authpriv.none;cron.none,**local2.none**_
* Add to line 55:
   * _local2.*_                                    _/var/log/haproxy.log_
* Restart rsyslog and haproxy

## Enable Health Checks
* Edit /etc/haproxy/haproxy.cfg
* In the backend section, add _check_ after the server definitions:
   * server server1 [server1 IP]:80 **_check_**
   * server server2 [server2 IP]:80 **_check_**
* Save file and restart haproxy

## Enable HTTPD checks
* under "backend web_servers" add:
   * option httpchk METHOD URL Protocol\r\nHost:any_domain_name
   * Example: httpchk HEAD /index.html HTTP/1.1\r\nHost:server1