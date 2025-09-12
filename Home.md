# Welcome to the BTHb Incident Response wiki!

Here you will find a wide variety of Blue Team focused commands and tutorials.

1. [[Essential Pattern Matching Tutorial for Grep ‐ Incident Response]]
2. [[Windows 10 11 Auto Start Extensibility Points (ASEPs)]]
3. [[Windows Process Explorer IR Guide (Windows 11)]]

For examining Windows processes there are several scripts.
1. Collect a long tail analysis view of EXE's frmo Event ID 1 in the sysmon logs with [get-sysmon-exe-longtail.ps1](https://github.com/DonMVB/BTHbIR/blob/main/Processes%20/get-sysmon-exe-longtail.ps1). There is a "hours" counter in the script.
2. Need the current list of processes and the owner? We have you covered with [get-process-owner-cmdline.ps1
](https://github.com/DonMVB/BTHbIR/blob/main/Processes%20/get-process-owner-cmdline.ps1)
3. Services summary, a little better than the SC command. [get-service-summary.ps1](https://github.com/DonMVB/BTHbIR/blob/main/Processes%20/get-service-summary.ps1)
4. Gather quite a bit of WMI data with [get-wmi-info.ps1](https://github.com/DonMVB/BTHbIR/blob/main/Processes%20/get-wmi-info.ps1)

Windows System State 
1. [get-installed-apps-registry.ps1](https://github.com/DonMVB/BTHbIR/blob/main/System_State/get-installed-apps-registry.ps1) will pull out installed applications based on the system registry using multiple keys. 
2. [get-installed-apps-brief.ps1](https://github.com/DonMVB/BTHbIR/blob/main/System_State/get-installed-apps-brief.ps1) will list installed apps in a brief format, similar to Control Panels list, and provides names, version, and size.
3. [get-disk-info.ps1](https://github.com/DonMVB/BTHbIR/blob/main/System_State/get-disk-info.ps1) to pull out details and summary about physical and logical volumes.
4. [get-last-24-with-detail.ps1](https://github.com/DonMVB/BTHbIR/blob/main/System_State/get-last-24-with-detail.ps1) can be used to find what has changed in the last 24 hours. 

Thhere are a wide variety of utility oriented scripts.
1. [set-win-ad-audit-cis.ps1](https://github.com/DonMVB/BTHbIR/blob/main/Utilties/set-win-ad-audit-cis.ps1) can be used to configure Windows auditing in accordance with the CIS 2019 bench mark (plus, added detailed tracking for the 4688 event!)
2. [posh_clock.ps1](https://github.com/DonMVB/BTHbIR/blob/main/Utilties/posh_clock.ps1) creates a very large clock in a PowerShell prompt. Has some code to change the digits colors on the hour and the last five minutes in the hour. 
3. [get-sysinternals.ps1](https://github.com/DonMVB/BTHbIR/blob/main/Utilties/get-sysinternals.ps1) downloads Microsofts Sysinternals tools into C:\Sysinternals from the stable URL and cleans up after itself. 


For Linux containment, there are two exmaple scripts.
1. [[Linux Containment firewall script using nft]]
2. [[Linux Containment firewall script using iptables]]
3. [[Docker Investigation]]

For Router, Switch, and Firewall, here are some useful commands.
1. [[Cisco IOS 15.X IR Commands]]
2. [[PanOS 11.X IR Commands]]

For memory analysis with Volatility 3, there are two utility scripts 
1. The first script is an [installer](https://github.com/DonMVB/BTHbIR/blob/main/Volatility/install_volatility3.sh), which assumes a freshly installed Ubuntu.
2. There is also a more complete [symbol install](https://github.com/DonMVB/BTHbIR/blob/main/Volatility/update_volatility3_symbols.sh) script to ensure that Windows 11 memory images can be examined.

For Sysmon, there are several scripts forthcoming.
1. There is an XML [configuration file](https://github.com/DonMVB/BTHbIR/blob/main/Utilties/swift-with-net.xml ) which has Event ID 3 (network traffic) events enabled. This is a copy of the Swift on Security XML config, but w/ the extra spice of Event ID 3 enabled. 
