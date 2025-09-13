Here are a comprehensive set of incident response commands for both tcpdump and tshark, organized by protocol. 

These focus on:
* Simplicity: Commands are straightforward and easy to modify
* Precision: All timestamps include milliseconds for accurate event reconstruction
* Modularity: Separate commands for different aspects (e.g., FTP control vs data channels)

Features:
* Timestamp Consistency: All tshark commands use absolute timestamps with milliseconds
* CSV Output: Field-based output with headers for easy analysis
* Protocol-Specific Fields: Carefully selected fields that capture the most relevant protocol information
* File Extraction: Automated file extraction with metadata tracking
* Sorting Capabilities: Commands designed for timestamp-based sorting to reconstruct event sequences

Usage:
* Replace interface with your actual network interface
* Replace pcap_file with your capture file name and note that if you are using an older system, your tcpdump command may not process pcap-ng formateed pcap files
* Sort any CSV output by the timestamp column to reconstruct event timelines
* Use the provided analysis commands to identify top talkers and connection patterns

# Incident Response Commands - tcpdump and tshark

## General Notes
- All timestamps include milliseconds for precise event reconstruction
- Commands are kept simple for easy modification
- Output can be sorted by timestamp to reconstruct event sequences
- Replace `interface` with actual interface name (e.g., eth0, ens33)
- Replace `pcap_file` with actual pcap filename

## FTP (Port 21)

### tcpdump
```bash
# Capture FTP control channel
tcpdump -tttt -n -s 0 port 21 -A -w ftp_control.pcap

# Capture FTP data channels (passive mode ranges)
tcpdump -tttt -n -s 0 portrange 20-21 or portrange 1024-65535 -w ftp_data.pcap
```

### tshark
```bash
# FTP Control Channel Analysis
tshark -t ad -T fields -E header=y -E separator=\t -e frame.time_epoch -e ip.src -e ip.dst -e ftp.request.command -e ftp.request.arg -e ftp.response.code -e ftp.response.arg -r pcap_file port 21

# FTP Data Channel Analysis
tshark -t ad -T fields -E header=y -E separator=\t -e frame.time_epoch -e ip.src -e ip.dst -e tcp.srcport -e tcp.dstport -e frame.len -r pcap_file port 20 or ftp-data
```

---

## SSH (Port 22)

### tcpdump
```bash
# Capture SSH traffic
tcpdump -tttt -n -s 0 port 22 -w ssh_traffic.pcap
```

### tshark
```bash
# SSH Protocol Analysis
tshark -t ad -T fields -E header=y -E separator=\t -e frame.time_epoch -e ip.src -e ip.dst -e ssh.protocol -e ssh.message_code -e ssh.kex_algorithms -e ssh.server_host_key_algorithms -r pcap_file port 22

# SSH Connection Events
tshark -t ad -T fields -E header=y -E separator=\t -e frame.time_epoch -e ip.src -e ip.dst -e tcp.flags -e tcp.seq -e tcp.ack -r pcap_file port 22 and tcp.flags.syn==1 or tcp.flags.fin==1
```

---

## Telnet (Port 23)

### tcpdump
```bash
# Capture Telnet traffic with payload
tcpdump -tttt -n -s 0 port 23 -A -w telnet_traffic.pcap
```

### tshark
```bash
# Telnet Commands and Responses
tshark -t ad -T fields -E header=y -E separator=\t -e frame.time_epoch -e ip.src -e ip.dst -e telnet.data -r pcap_file port 23 and telnet

# Telnet Raw Data
tshark -t ad -T fields -E header=y -E separator=\t -e frame.time_epoch -e ip.src -e ip.dst -e data.data -r pcap_file port 23 and data
```

---

## SMTP (Port 25)

### tcpdump
These days, SMTP should be delivered over SMTP/TLS. But if you are (un)lucky... these might work. 
```bash
# Capture SMTP traffic
tcpdump -tttt -n -s 0 port 25 -A -w smtp_traffic.pcap
```

### tshark
```bash
# SMTP Commands and Responses
tshark -t ad -T fields -E header=y -E separator=\t -e frame.time_epoch -e ip.src -e ip.dst -e smtp.req.command -e smtp.req.parameter -e smtp.response.code -e smtp.response.parameter -r pcap_file port 25

# SMTP Email Content
tshark -t ad -T fields -E header=y -E separator=\t -e frame.time_epoch -e ip.src -e ip.dst -e smtp.data.fragment -e imf.from -e imf.to -e imf.subject -e imf.date -r pcap_file port 25 and smtp.data.fragment
```

---

## DNS (Port 53)

### tcpdump
```bash
# Capture DNS traffic
tcpdump -tttt -n -s 0 port 53 -w dns_traffic.pcap
```

### tshark

The first example has tshark reading from a file. The seond assumes that tshark is reading from interface 9.

```bash
# DNS Queries and Responses
tshark -t ad -T fields -E header=y -E separator=\t -e frame.time_epoch -e ip.src -e ip.dst -e dns.id -e dns.qry.name -e dns.qry.type -e dns.resp.name -e dns.a -e dns.aaaa -e dns.cname -e dns.flags.response -r pcap_file "port 53"

tshark -i 9 -t ad -T fields -E header=y -E separator=\t -e frame.time_epoch -e ip.src -e ip.dst -e dns.id -e dns.qry.name -e dns.qry.type -e dns.resp.name -e dns.a -e dns.aaaa -e dns.cname -e dns.flags.response "port 53"

# DNS Transaction Summary
tshark -t ad -T fields -E header=y -E separator=\t -e frame.time_epoch -e ip.src -e ip.dst -e dns.id -e dns.qry.name -e dns.count.queries -e dns.count.answers -e dns.flags.rcode -r pcap_file port 53

tshark -i 9 -t ad -T fields -E header=y -E separator=\t -e frame.time_epoch -e ip.src -e ip.dst -e dns.id -e dns.qry.name -e dns.count.queries -e dns.count.answers -e dns.flags.rcode "port 53"
```

---

## HTTP (Port 80)

### tcpdump
```bash
# Capture HTTP traffic
tcpdump -tttt -n -s 0 port 80 -A -w http_traffic.pcap
```

### tshark
```bash
# HTTP Requests and Responses
tshark -t ad -T fields -E header=y -E separator=\t -e frame.time_epoch -e ip.src -e ip.dst -e http.request.method -e http.request.uri -e http.request.version -e http.host -e http.user_agent -e http.response.code -e http.content_type -e http.content_length -r pcap_file port 80

# HTTP POST Data
tshark -t ad -T fields -E header=y -E separator=\t -e frame.time_epoch -e ip.src -e ip.dst -e http.request.method -e http.request.uri -e http.file_data -e urlencoded-form.key -e urlencoded-form.value -r pcap_file port 80 and http.request.method==POST
```

---

## POP3 (Port 110)

### tcpdump
```bash
# Capture POP3 traffic
tcpdump -tttt -n -s 0 port 110 -A -w pop3_traffic.pcap
```

### tshark
```bash
# POP3 Commands and Responses
tshark -t ad -T fields -E header=y -E separator=\t -e frame.time_epoch -e ip.src -e ip.dst -e pop.request.command -e pop.request.parameter -e pop.response.indicator -e pop.response.description -r pcap_file port 110

# POP3 Email Headers
tshark -t ad -T fields -E header=y -E separator=\t -e frame.time_epoch -e ip.src -e ip.dst -e imf.from -e imf.to -e imf.subject -e imf.date -e pop.data.fragment -r pcap_file port 110 and pop.data.fragment
```

---

## HTTPS (Port 443 TCP)

### tcpdump
```bash
# Capture HTTPS traffic
tcpdump -tttt -n -s 0 port 443 -w https_traffic.pcap
```

### tshark
```bash
# TLS Handshake and Certificate Details
tshark -t ad -T fields -E header=y -E separator=\t -e frame.time_epoch -e ip.src -e ip.dst -e tls.handshake.type -e tls.handshake.version -e x509sat.commonName -e x509sat.organizationName -e x509ce.dNSName -e x509af.validity.notBefore -e x509af.validity.notAfter -r pcap_file port 443

# HTTPS Application Data Flow
tshark -t ad -T fields -E header=y -E separator=\t -e frame.time_epoch -e ip.src -e ip.dst -e tls.record.content_type -e tls.record.length -e tcp.len -r pcap_file port 443 and tls.record.content_type==23
```

---

## SMB (Port 445)

### tcpdump
```bash
# Capture SMB traffic
tcpdump -tttt -n -s 0 port 445 -w smb_traffic.pcap
```

### tshark
```bash
# SMB Commands and File Operations
tshark -t ad -T fields -E header=y -E separator=\t -e frame.time_epoch -e ip.src -e ip.dst -e smb2.cmd -e smb2.filename -e smb2.response.in -e smb2.nt_status -e smb2.session_id -e smb2.tree_id -r pcap_file port 445

# SMB Authentication and Sessions
tshark -t ad -T fields -E header=y -E separator=\t -e frame.time_epoch -e ip.src -e ip.dst -e smb2.cmd -e smb2.session_id -e smb2.security_blob -e ntlmssp.auth.username -e ntlmssp.auth.domain -r pcap_file port 445 and smb2.cmd==1
```

---

## MySQL (Port 3306)

### tcpdump
```bash
# Capture MySQL traffic
tcpdump -tttt -n -s 0 port 3306 -w mysql_traffic.pcap
```

### tshark
```bash
# MySQL Login and Commands
tshark -t ad -T fields -E header=y -E separator=\t -e frame.time_epoch -e ip.src -e ip.dst -e mysql.command -e mysql.query -e mysql.user -e mysql.schema -e mysql.affected_rows -e mysql.insert_id -r pcap_file port 3306

# MySQL Response Data
tshark -t ad -T fields -E header=y -E separator=\t -e frame.time_epoch -e ip.src -e ip.dst -e mysql.num_fields -e mysql.num_rows -e mysql.eof -e mysql.error_code -e mysql.error_message -r pcap_file port 3306
```

---

## RDP (Port 3389)

### tcpdump
```bash
# Capture RDP traffic
tcpdump -tttt -n -s 0 port 3389 -w rdp_traffic.pcap
```

### tshark
```bash
# RDP Connection and Authentication
tshark -t ad -T fields -E header=y -E separator=\t -e frame.time_epoch -e ip.src -e ip.dst -e rdp.type -e rdp.length -e x224.type -e mcs.type -e rdp.negReq.type -e rdp.negRsp.type -r pcap_file port 3389

# RDP Virtual Channel Data
tshark -t ad -T fields -E header=y -E separator=\t -e frame.time_epoch -e ip.src -e ip.dst -e rdp.type -e rdp.shareControlHeader.type -e rdp.channelId -e rdp.length -r pcap_file port 3389 and rdp.shareControlHeader
```

---

## QUIC (Port 443 UDP)

### tcpdump
```bash
# Capture QUIC traffic
tcpdump -tttt -n -s 0 udp port 443 -w quic_traffic.pcap
```

### tshark
```bash
# QUIC Connection Details
tshark -t ad -T fields -E header=y -E separator=\t -e frame.time_epoch -e ip.src -e ip.dst -e quic.connection.number -e quic.packet.packet_number -e quic.frame.type -e quic.tls.handshake.type -r pcap_file udp port 443 and quic

# QUIC HTTP/3 Data
tshark -t ad -T fields -E header=y -E separator=\t -e frame.time_epoch -e ip.src -e ip.dst -e quic.connection.number -e http3.headers.name -e http3.headers.value -e http3.data.length -r pcap_file udp port 443 and http3
```

---

## File Extraction

### Extract Files from HTTP
```bash
# Create extraction directory
mkdir -p Extracted

# Extract HTTP files
tshark -r pcap_file --export-objects http,Extracted/ -q

# Extract files with metadata
tshark -r pcap_file -T fields -e frame.time_epoch -e ip.src -e ip.dst -e http.request.uri -e http.content_type -e http.content_length --export-objects http,Extracted/ > Extracted/http_files_metadata.csv
```

### Extract Files from SMB
```bash
# Extract SMB files
tshark -r pcap_file --export-objects smb,Extracted/ -q

# Extract files with metadata
tshark -r pcap_file -T fields -e frame.time_epoch -e ip.src -e ip.dst -e smb2.filename -e smb2.cmd --export-objects smb,Extracted/ > Extracted/smb_files_metadata.csv
```

### Extract Files from FTP
```bash
# Extract FTP files
tshark -r pcap_file --export-objects ftp-data,Extracted/ -q
```

---

## Output Sorting and Analysis

### Sort by Timestamp
```bash
# Sort any CSV output by timestamp
sort -t, -k1 -n output_file.csv > sorted_output.csv

# Combine multiple protocol outputs and sort
cat *_output.csv | sort -t, -k1 -n > complete_timeline.csv
```

### Basic Analysis Commands
```bash
# Count connections per protocol
tshark -r pcap_file -T fields -e tcp.dstport -e udp.dstport | sort | uniq -c | sort -nr

# Top talkers
tshark -r pcap_file -T fields -e ip.src -e ip.dst | sort | uniq -c | sort -nr | head -20

# Timeline of key events
tshark -r pcap_file -T fields -e frame.time_epoch -e ip.src -e ip.dst -e tcp.dstport | sort -n
```

---

## Usage Notes

1. **Timestamp Format**: All commands use `-t ad` for absolute date/time with milliseconds
2. **Field Extraction**: Use `-T fields` with `-E header=y` for CSV output with headers
3. **File Naming**: Save outputs with descriptive names including timestamp: `protocol_YYYYMMDD_HHMMSS.csv`
4. **Memory Considerations**: For large captures, consider using capture filters or splitting analysis by time ranges
5. **Sorting**: Always sort timestamp-based outputs to reconstruct event sequences accurately

