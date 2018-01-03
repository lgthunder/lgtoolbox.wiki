
# firewall-cmd --list-all
列出所有服务和端口
public
  target: default
  icmp-block-inversion: no
  interfaces: 
  sources: 
  services: ssh dhcpv6-client
  ports: 80/tcp 1120/tcp 8989/tcp
  protocols: 
  masquerade: no
  forward-ports: 
  source-ports: 
  icmp-blocks: 
  rich rules: 

ping 端口
telnet 47.52.158.231 8989


