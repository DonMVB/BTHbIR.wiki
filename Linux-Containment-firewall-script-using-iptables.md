Below is a hardening configuration script for iptables. The beginning has statements that need to be implemented for the destination system.  There are some example lines to allow inbound SSH for source networks or specific IP addresses that should be adapted to support your containment efforts. 
```
#!/bin/bash
# On RedHat/CentOS/Fedora:
#    service iptables 
#    {start|stop|restart|condrestart|status|panic|save}
#    iptables-save/iptables-restore -> /etc/sysconfig/iptables
# On Debian/Ubuntu/Suse/Slakcware
#    iptables-save > /root/firewall.rules
#    iptables-restore < /root/firewall.rules
# For FTP, in /etc/modprobe.conf:
# install ip_conntrack /sbin/modprobe --ignore 
# -install ip_conntrack; /sbin/modprobe 
# ip_conntrack_ftp
# (Important: must be entered as a single long line 
# or your system may not boot!)
PATH=/sbin
export $PATH
# Flush previous rules
iptables -F
# Set "default deny" policy
iptables -P INPUT DROP
iptables -P OUTPUT DROP
iptables -P FORWARD DROP
# Clear traffic on loopback interface
# All other network 127.0.0.0/8 traffic should be dropped
iptables -A INPUT -i lo -j ACCEPT
iptables -A OUTPUT -o lo -j ACCEPT
iptables -A INPUT -s 127.0.0.0/8 -j DROP
# Allow inbound SSH connections from specific networks/IPs only
# Allow SSH from 10.110.0.0/16 network
iptables -A INPUT -s 10.110.0.0/16 -p tcp --dport 22 -m state --state NEW -j ACCEPT
# Allow inbound SSH from specific IP addresses
iptables -A INPUT -s 192.168.44.36 -p tcp --dport 22 -m state --state NEW -j ACCEPT
iptables -A INPUT -s 192.168.44.37 -p tcp --dport 22 -m state --state NEW -j ACCEPT
# Allow unrestricted inbound SSH connections 
# iptables -A INPUT -p tcp --dport 22 -m state --state NEW -j ACCEPT
# Allow other inbound traffic that's part of 
# connections we've started
iptables -A INPUT -p tcp -m state --state ESTABLISHED,RELATED -j ACCEPT
iptables -A INPUT -p udp -m state --state ESTABLISHED,RELATED -j ACCEPT
iptables -A INPUT -p icmp -m state --state ESTABLISHED,RELATED -j ACCEPT
# Allow all outbound traffic
iptables -A OUTPUT -p tcp -m state --state NEW,ESTABLISHED -j ACCEPT
iptables -A OUTPUT -p udp -m state --state NEW,ESTABLISHED -j ACCEPT
iptables -A OUTPUT -p icmp -m state --state NEW,ESTABLISHED -j ACCEPT
# Log any other traffic before it gets whacked by the
# defualt policy (picked up by klogd, default is /var/log/messages)
iptables -A INPUT -j LOG
iptables -A OUTPUT -j LOG
iptables -A FORWARD -j LOG
```
Note: iptables supports three chains for Network Address Translation (NAT). These rules *should* be in the current firewall configuration, so they should be saved off using ‘iptables-save’. The commands to look at the NAT tables are provide for reference, below.
```
# Show all NAT table rules with line numbers
iptables -t nat -L -n --line-numbers
# Show NAT table rules with packet/byte counters
iptables -t nat -L -n -v
# Show NAT table rules with both line numbers and counters
iptables -t nat -L -n -v --line-numbers
# Show just the PREROUTING chain in NAT table
iptables -t nat -L PREROUTING -n -v
# Show just the POSTROUTING chain in NAT table
iptables -t nat -L POSTROUTING -n -v
# Show just the OUTPUT chain in NAT table
iptables -t nat -L OUTPUT -n -v
```