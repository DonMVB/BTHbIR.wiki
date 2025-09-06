# Pan OS

* Config comparison: PAN-OS uses show config diff to compare candidate vs. running config, and show config audit for change tracking. The show config versions shows configuration history.
* NAT translations: While PAN-OS doesn't have traditional NAT tables like Cisco, it uses policy-based NAT rules. Use show session all filter source-nat yes to see active NAT sessions and show running nat-policy for NAT rules.
* Tunnels: Comprehensive VPN tunnel information with show vpn tunnel, show vpn ipsec-tunnel, and GlobalProtect tunnel status commands.
* Services: show system services shows enabled services, with specific commands for management interfaces, NTP, DNS-proxy, and other services.
* Syslog: show log-settings and show running syslog provide syslog destination information, plus log forwarding profiles.

Important PAN-OS notes:

Commands support pipe filters: | match, | except, | count
Use set cli pager off to disable paging for long output
Log queries support complex filters: (addr in 192.168.1.0/24)
Some features require specific licenses (GlobalProtect, WildFire, etc.)
Export commands use SCP for remote file transfer

```
# ====================================================================
# PALO ALTO NETWORKS PAN-OS INCIDENT RESPONSE COMMANDS - Version 11+
# ====================================================================

# 1. CONFIG FILE INFORMATION AND COMPARISON
# ------------------------------------------
show config running
show config candidate
show config diff
show config audit
show config pushed-template
show jobs all
show jobs id <job-id>
show system info | match cfg.
show system disk-space
show config versions
show config list changes
show system commit-history

# Configuration management
show config saved <saved-config-name>
show panorama status
show system setting config-bundle-export-schedule
show config-bundle list
show system setting config-bundle-export

# 2. NAT TRANSLATION INFORMATION (PAN-OS Equivalent)
# ---------------------------------------------------
show running nat-policy
show running nat-rule
show session all filter source-nat yes
show session all filter destination-nat yes
show counter global filter delta yes | match nat
show counter global filter severity drop | match nat
show running nat-rule-ipv6
show log nat

# NAT pool and address information
show running pool
show running address
show running address-group

# 3. TUNNEL INFORMATION
# ---------------------
show vpn tunnel
show vpn ipsec-tunnel
show vpn ike-tunnel  
show vpn flow tunnel-id all
show running tunnel
show network interface tunnel
show network interface all
show vpn global-protect-gateway
show vpn global-protect-portal
show running ipsec-crypto-profile
show running ike-crypto-profile
show running ike-gateway
show running ipsec-tunnel

# Tunnel status and statistics
show vpn tunnel-flow
show counter tunnel
show log tunnel

# 4. ENABLED SERVICES
# -------------------
show system services
show network interface management
show deviceconfig system
show running service
show running service-group
show system setting management-interface
show system setting service-route

# Specific services
show ntp
show dns-proxy statistics
show log-collector statistics
show user-id-agent state all
show redistribution profile
show system setting ssl-decrypt
show system setting ssl-tls-service-profile

# Management services
show admins
show api-key
show system setting session
show system setting global-protect-app

# 5. SYSLOG DESTINATIONS AND LOGGING
# -----------------------------------
show log-settings
show system setting logging
show running syslog
show running log-settings
show log system
show log system direction equal backward
show system logdb-quota
show log-collector config

# Log forwarding and profiles
show running log-forwarding
show running shared log-settings
show log-receiver statistics

# 6. ADDITIONAL INCIDENT RESPONSE COMMANDS
# =========================================

# SYSTEM INFORMATION
# ------------------
show system info
show chassis-ready
show system resources
show system statistics
show system state
show system disk-space
show system software status
show clock
show system environmentals
show high-availability state
show jobs all

# INTERFACE AND NETWORK STATUS  
# -----------------------------
show network interface all
show network interface ethernet1/1
show arp all
show mac all
show routing route
show routing protocol bgp summary
show routing protocol ospf summary
show routing protocol rip summary
show counter interface all
show interface all

# Network segments and zones
show network vlan
show zone all
show network virtual-router all
show network profiles interface-management-profile

# SECURITY POLICIES AND RULES
# ----------------------------
show running security-policy-rule
show rulebase security
show rulebase nat
show rulebase qos
show rulebase policy-based-forwarding
show rulebase decryption
show counter rule all
show log traffic
show session info

# Security profiles
show running spyware
show running vulnerability  
show running anti-virus
show running url-filtering
show running file-blocking
show running wildfire-analysis
show running data-filtering

# USERS AND AUTHENTICATION
# -------------------------
show user ip-user-mapping all
show authentication
show running authentication-profile
show running authentication-sequence
show running ldap-profile
show running radius-profile
show running tacacs-profile
show running saml-profile
show running local-user-database user
show admins

# User-ID and GlobalProtect
show user-id ip-user-mapping all
show global-protect-gateway statistics
show global-protect-portal statistics
show user-id-agent state all

# THREAT INTELLIGENCE AND SECURITY
# ---------------------------------
show threats
show wildfire global
show wildfire status
show antivirus version
show url-filtering version
show threat url-info
show content version
show dynamic-updates status

# URL and application information
show application
show predefined-application
show running application
show running application-group

# PERFORMANCE AND MONITORING
# ---------------------------
show session info
show session meter
show counter global
show counter interface all
show counter category any
show system resources follow
show running resource-monitor
show system statistics application
show system statistics session

# Resource utilization
show system resources
show job all
show global-protect-gateway current-user
show panorama-status
show device-group

# VPN AND ENCRYPTION STATUS
# -------------------------
show vpn flow
show vpn tunnel
show running certificate
show running certificate-profile
show ssl-decrypt statistics
show ssl-tls-service-profile
show crypto-profiles ike-crypto-profiles
show crypto-profiles ipsec-crypto-profiles

# SSL/TLS and certificates  
show certificate-management certificates
show certificate-management pending-requests
show certificate-management crl
show ssl-decrypt statistics
show ssl-decrypt cache-stats

# HIGH AVAILABILITY AND CLUSTERING
# ---------------------------------
show high-availability all
show high-availability state
show high-availability link
show high-availability path-monitoring
show high-availability interface
show high-availability transitions

# LOGS AND FORENSICS
# ------------------
show log system severity equal critical
show log system severity equal high  
show log config
show log hipmatch
show log threat
show log traffic
show log url
show log data
show log wildfire
show log auth
show log sctp
show log iptag
show log userid

# Log queries with filters (examples)
show log traffic recent 100
show log threat recent 100  
show log system recent 100
show log traffic (addr in 192.168.1.0/24)
show log threat (action eq allow)

# NETWORK ANALYSIS
# ----------------
show counter tunnel
show counter global
show counter rule
show counter vsys
show packet-diag
show running qos-profile
show running qos-policy-rule

# Traffic and session analysis
show session id <session-id>
show session all filter <filter-criteria>
show session info
show global-protect-gateway previous-user

# SYSTEM MAINTENANCE AND BACKUP
# ------------------------------
show config-locks
show system disk-space  
show jobs all
show system software status
show license info
show support info

# Export and backup commands
scp export configuration to <destination>
scp export tech-support to <destination>  
scp export application-pcap to <destination>
scp export threat-pcap to <destination>

# REAL-TIME MONITORING (Use with caution)
# ----------------------------------------
# debug dataplane packet-diag set filter on
# less mp-log mp-monitor.log
# tail follow yes mp-log mp-monitor.log
# show counter global filter delta yes

# PANORAMA MANAGEMENT (if applicable)  
# -----------------------------------
show panorama status
show device-group
show template
show template-stack  
show deviceconfig system panorama-server
show running shared
show commit-all panorama-push status

# Notes:
# - Many commands support additional filters and options
# - Use 'set cli pager off' to disable paging for long output
# - Commands can be piped with | match, | except, | count
# - Some commands may require specific licensing (e.g., GlobalProtect, WildFire)
```



