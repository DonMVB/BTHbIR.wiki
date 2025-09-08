# Welcome to the BTHb Incident Response wiki!

Here you will find a wide variety of Blue Team focused commands and tutorials.

1. [[Essential Pattern Matching Tutorial for Grep ‐ Incident Response]]
2. [[Windows 10 11 Auto Start Extensibility Points (ASEPs)]]
3. [[Windows Process Explorer IR Guide (Windows 11)]]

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
1. There is also an XML [configuration file](https://github.com/DonMVB/BTHbIR/blob/main/Utilties/swift-with-net.xml ) which has Event ID 3 (network traffic) events enabled. 
