_**This page is in DRAFT status for BTHb. **_
Commands listed below will be reviewed and validated - consider this a preview page.

# Routers and Switches are Packet Pushers
From an IR perspective routers and switches "push packets". IR teams need to be sure that packet pushing is configurared to match what they are expecting, the configuration is not altered, etc.

# Big picture
* Config comparison: Use show archive config differences to compare running vs. startup config, and show file information commands for timestamps and sizes.
* NAT translations: show ip nat translations provides active translations, while show ip nat statistics gives usage stats.
* Tunnels: Commands cover IPSec, GRE, DMVPN, and other tunnel types with show interfaces tunnel and crypto-related commands.
* Services: show control-plane host open-ports and service-specific commands identify what's running.
* Syslog: show logging shows destinations and current log status.

# Command Set
Many of the commands listed here need to be run at priv level 15. Some will work, but if you are getting syntax errors, check your priv level.

Important notes: Some debug commands are commented out as they generate significant output. Use ```terminal length 0``` before running commands if you want to capture full output. The ```show tech-support``` command provides comprehensive system information. Consider saving output to flash memory for offline analysis, and then retrieving it from the device. 

```
! ====================================================================
! CISCO IOS INCIDENT RESPONSE COMMAND SET - Version 15.X and Higher
! ====================================================================

! 1. CONFIG FILE INFORMATION AND COMPARISON
! ------------------------------------------
show startup-config | include ! Last configuration change
show running-config | include ! Last configuration change
dir flash: | include config
dir nvram: | include startup-config
show file information flash:/.../startup-config
show file information nvram:startup-config
show version | include Configuration register
show configuration lock
show archive config differences
show archive config differences nvram:startup-config running-config

! Alternative file info commands
show file systems
show file information bootflash:
dir bootflash: | include .cfg
show configuration sessions

! 2. NAT TRANSLATION INFORMATION
! ------------------------------
show ip nat translations
show ip nat translations verbose
show ip nat statistics
show ip nat pool
show access-list | include nat
show running-config | section ip nat
show ip nat translations summary
show ip nat translations inside
show ip nat translations outside

! 3. TUNNEL INFORMATION
! ---------------------
show interfaces tunnel
show ip route tunnel
show running-config | section interface Tunnel
show crypto session
show crypto isakmp sa
show crypto ipsec sa
show dmvpn
show ip ospf virtual-links
show mpls ldp discovery
show tunnel protection
show ip nhrp
show crypto map

! 4. ENABLED SERVICES
! -------------------
show ip http server status
show ip http client all
show ntp status
show ntp associations
show ntp peer-list
show running-config | include service
show tcp brief
show control-plane host open-ports
show processes | include HTTP
show processes | include NTP
show cdp neighbors
show lldp neighbors
show snmp
show running-config | section snmp-server
show ip ssh
show line vty
show users
show tcp brief all

! Service-specific checks
show ip domain-lookup
show running-config | include tftp
show running-config | include ftp
show running-config | include telnet
show running-config | include ssh

! 5. SYSLOG DESTINATIONS
! ----------------------
show logging
show logging history
show running-config | include logging
show running-config | section logging
show log config
show archive log config all

! 6. ADDITIONAL INCIDENT RESPONSE COMMANDS
! =========================================

! SYSTEM INFORMATION
! ------------------
show version
show inventory
show environment all
show processes cpu history
show processes memory
show memory summary
show tech-support

! INTERFACE AND NETWORK STATUS
! -----------------------------
show ip interface brief
show interfaces status
show interfaces counters errors
show ip route summary
show ip arp
show mac address-table
show spanning-tree summary
show vlan brief
show port-security

! SECURITY-RELATED
! -----------------
show login
show login failures
show users all
show privilege
show running-config | include username
show running-config | include enable
show running-config | section line
show access-lists
show ip access-lists
show running-config | include access-list
show crypto key mypubkey rsa
show license summary
show running-config | include aaa

! ROUTING INFORMATION
! -------------------
show ip protocols
show ip ospf neighbor
show ip eigrp neighbors
show ip bgp summary
show ip route
show ipv6 route
show ip cef inconsistency

! PERFORMANCE AND TROUBLESHOOTING
! --------------------------------
show processes cpu sorted
show memory usage
show buffers
show stacks
show exception
show reload
show boot
show flash
show clock
show calendar

! MONITORING AND LOGS
! -------------------
show logging onboard summary
show logging onboard message all
show crash
show core
show diagnostic result
show monitor session all
show ip flow export
show ip cache flow

! VPN AND ENCRYPTION STATUS
! -------------------------
show crypto engine connections active
show crypto pki certificates
show crypto pki trustpoints
show crypto call admission statistics
show crypto session detail
show crypto gdoi

! HIGH AVAILABILITY
! -----------------
show redundancy
show standby brief
show track brief
show glbp brief
show hsrp brief

! NETWORK SERVICES
! ----------------
show ip dhcp binding
show ip dhcp conflict
show ip dns view
show zone security
show policy-map interface
show class-map

! FORENSICS AND TIMELINE
! ----------------------
show clock detail
show ntp status
show archive log config all provisioning
show configuration lock
show parser view all
show file information flash:/.info

! REAL-TIME MONITORING (Use with caution)
! ----------------------------------------
! monitor session 1 source interface GigabitEthernet0/1
! debug ip packet access-list 100
! debug crypto isakmp
! debug tunnel

! SAVE OUTPUT TO FILE (if available)
! ----------------------------------
! terminal length 0
! show tech-support | redirect bootflash:incident-response.txt
```