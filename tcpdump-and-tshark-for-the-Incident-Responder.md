# Corrected Incident Response Commands - tshark

## General Notes
- All timestamps include milliseconds for precise event reconstruction
- Commands corrected for TShark 4.4.9 compatibility
- Display filters used for file reading (`-r`), capture filters for live capture (`-i`)
- Replace `interface` with actual interface name (e.g., eth0, ens33)
- Replace `pcap_file` with actual pcap filename
- Use `-E separator=,` for comma-delimited output (works consistently across all platforms)

## FTP (Port 21)

### tshark (File Analysis)
```bash
# FTP Control Channel Analysis
tshark -t ad -T fields -E header=y -E separator=, -e frame.time_epoch -e ip.src -e ip.dst -e ftp.request.command -e ftp.request.arg -e ftp.response.code -e ftp.response.arg -r pcap_file "tcp.port == 21"

# FTP Data Channel Analysis
tshark -t ad -T fields -E header=y -E separator=, -e frame.time_epoch -e ip.src -e ip.dst -e tcp.srcport -e tcp.dstport -e frame.len -r pcap_file "tcp.port == 20 or ftp-data"
```

### tshark (Live Capture)
```bash
# FTP Control Channel Analysis (Live)
tshark -i interface -t ad -T fields -E header=y -E separator=, -e frame.time_epoch -e ip.src -e ip.dst -e ftp.request.command -e ftp.request.arg -e ftp.response.code -e ftp.response.arg "port 21"

# FTP Data Channel Analysis (Live)
tshark -i interface -t ad -T fields -E header=y -E separator=, -e frame.time_epoch -e ip.src -e ip.dst -e tcp.srcport -e tcp.dstport -e frame.len "port 20 or ftp-data"
```

---

## SSH (Port 22)

### tshark (File Analysis)
```bash
# SSH Protocol Analysis
tshark -t ad -T fields -E header=y -E separator=, -e frame.time_epoch -e ip.src -e ip.dst -e ssh.protocol -e ssh.message_code -e ssh.kex_algorithms -e ssh.server_host_key_algorithms -r pcap_file "tcp.port == 22"

# SSH Connection Events
tshark -t ad -T fields -E header=y -E separator=, -e frame.time_epoch -e ip.src -e ip.dst -e tcp.flags -e tcp.seq -e tcp.ack -r pcap_file "tcp.port == 22 and (tcp.flags.syn==1 or tcp.flags.fin==1)"
```

### tshark (Live Capture)
```bash
# SSH Protocol Analysis (Live)
tshark -i interface -t ad -T fields -E header=y -E separator=, -e frame.time_epoch -e ip.src -e ip.dst -e ssh.protocol -e ssh.message_code -e ssh.kex_algorithms -e ssh.server_host_key_algorithms "port 22"

# SSH Connection Events (Live)
tshark -i interface -t ad -T fields -E header=y -E separator=, -e frame.time_epoch -e ip.src -e ip.dst -e tcp.flags -e tcp.seq -e tcp.ack "port 22 and (tcp[13] & 0x02 != 0 or tcp[13] & 0x01 != 0)"
```

---

## Telnet (Port 23)

### tshark (File Analysis)
```bash
# Telnet Commands and Responses
tshark -t ad -T fields -E header=y -E separator=, -e frame.time_epoch -e ip.src -e ip.dst -e telnet.data -r pcap_file "tcp.port == 23 and telnet"

# Telnet Raw Data
tshark -t ad -T fields -E header=y -E separator=, -e frame.time_epoch -e ip.src -e ip.dst -e data.data -r pcap_file "tcp.port == 23 and data"
```

### tshark (Live Capture)
```bash
# Telnet Commands and Responses (Live)
tshark -i interface -t ad -T fields -E header=y -E separator=, -e frame.time_epoch -e ip.src -e ip.dst -e telnet.data "port 23 and telnet"

# Telnet Raw Data (Live)
tshark -i interface -t ad -T fields -E header=y -E separator=, -e frame.time_epoch -e ip.src -e ip.dst -e data.data "port 23"
```

---

## SMTP (Port 25)

### tshark (File Analysis)
```bash
# SMTP Commands and Responses
tshark -t ad -T fields -E header=y -E separator=, -e frame.time_epoch -e ip.src -e ip.dst -e smtp.req.command -e smtp.req.parameter -e smtp.response.code -e smtp.response.parameter -r pcap_file "tcp.port == 25"

# SMTP Email Content
tshark -t ad -T fields -E header=y -E separator=, -e frame.time_epoch -e ip.src -e ip.dst -e smtp.data.fragment -e imf.from -e imf.to -e imf.subject -e imf.date -r pcap_file "tcp.port == 25 and smtp.data.fragment"
```

### tshark (Live Capture)
```bash
# SMTP Commands and Responses (Live)
tshark -i interface -t ad -T fields -E header=y -E separator=, -e frame.time_epoch -e ip.src -e ip.dst -e smtp.req.command -e smtp.req.parameter -e smtp.response.code -e smtp.response.parameter "port 25"

# SMTP Email Content (Live)
tshark -i interface -t ad -T fields -E header=y -E separator=, -e frame.time_epoch -e ip.src -e ip.dst -e smtp.data.fragment -e imf.from -e imf.to -e imf.subject -e imf.date "port 25"
```

---

## DNS (Port 53)

### tshark (File Analysis)
```bash
# DNS Queries and Responses
Get source records

\tshark.exe" -r <capture file> -Y "dns.qry.type == 65 || dns.resp.type == 65"

tshark -t ad -T fields -E header=y -E separator=, -e frame.time_epoch -e ip.src -e ip.dst -e dns.id -e dns.qry.name -e dns.qry.type -e dns.resp.name -e dns.a -e dns.aaaa -e dns.cname -e dns.flags.response -r pcap_file "dns"

# DNS Transaction Summary
tshark -t ad -T fields -E header=y -E separator=, -e frame.time_epoch -e ip.src -e ip.dst -e dns.id -e dns.qry.name -e dns.count.queries -e dns.count.answers -e dns.flags.rcode -r pcap_file "dns"
```

### tshark (Live Capture)
```bash
# DNS Queries and Responses (Live)
tshark -i interface -t ad -T fields -E header=y -E separator=, -e frame.time_epoch -e ip.src -e ip.dst -e dns.id -e dns.qry.name -e dns.qry.type -e dns.resp.name -e dns.a -e dns.aaaa -e dns.cname -e dns.flags.response "port 53"

# DNS Transaction Summary (Live)
tshark -i interface -t ad -T fields -E header=y -E separator=, -e frame.time_epoch -e ip.src -e ip.dst -e dns.id -e dns.qry.name -e dns.count.queries -e dns.count.answers -e dns.flags.rcode "port 53"
```

---

## HTTP (Port 80)

### tshark (File Analysis)
```bash
# HTTP Requests and Responses
tshark -t ad -T fields -E header=y -E separator=, -e frame.time_epoch -e ip.src -e ip.dst -e http.request.method -e http.request.uri -e http.request.version -e http.host -e http.user_agent -e http.response.code -e http.content_type -e http.content_length -r pcap_file "http"

# HTTP POST Data
tshark -t ad -T fields -E header=y -E separator=, -e frame.time_epoch -e ip.src -e ip.dst -e http.request.method -e http.request.uri -e http.file_data -e urlencoded-form.key -e urlencoded-form.value -r pcap_file "http.request.method == POST"
```

### tshark (Live Capture)
```bash
# HTTP Requests and Responses (Live)
tshark -i interface -t ad -T fields -E header=y -E separator=, -e frame.time_epoch -e ip.src -e ip.dst -e http.request.method -e http.request.uri -e http.request.version -e http.host -e http.user_agent -e http.response.code -e http.content_type -e http.content_length "port 80"

# HTTP POST Data (Live)
tshark -i interface -t ad -T fields -E header=y -E separator=, -e frame.time_epoch -e ip.src -e ip.dst -e http.request.method -e http.request.uri -e http.file_data -e urlencoded-form.key -e urlencoded-form.value "port 80"
```

---

## POP3 (Port 110)

### tshark (File Analysis)
```bash
# POP3 Commands and Responses
tshark -t ad -T fields -E header=y -E separator=, -e frame.time_epoch -e ip.src -e ip.dst -e pop.request.command -e pop.request.parameter -e pop.response.indicator -e pop.response.description -r pcap_file "tcp.port == 110"

# POP3 Email Headers
tshark -t ad -T fields -E header=y -E separator=, -e frame.time_epoch -e ip.src -e ip.dst -e imf.from -e imf.to -e imf.subject -e imf.date -e pop.data.fragment -r pcap_file "tcp.port == 110 and pop.data.fragment"
```

### tshark (Live Capture)
```bash
# POP3 Commands and Responses (Live)
tshark -i interface -t ad -T fields -E header=y -E separator=, -e frame.time_epoch -e ip.src -e ip.dst -e pop.request.command -e pop.request.parameter -e pop.response.indicator -e pop.response.description "port 110"

# POP3 Email Headers (Live)
tshark -i interface -t ad -T fields -E header=y -E separator=, -e frame.time_epoch -e ip.src -e ip.dst -e imf.from -e imf.to -e imf.subject -e imf.date -e pop.data.fragment "port 110"
```

---

## HTTPS (Port 443 TCP)

### tshark (File Analysis)
```bash
# TLS Handshake and Certificate Details
tshark -t ad -T fields -E header=y -E separator=, -e frame.time_epoch -e ip.src -e ip.dst -e tls.handshake.type -e tls.handshake.version -e x509sat.commonName -e x509sat.organizationName -e x509ce.dNSName -e x509af.validity.notBefore -e x509af.validity.notAfter -r pcap_file "tcp.port == 443"

# HTTPS Application Data Flow
tshark -t ad -T fields -E header=y -E separator=, -e frame.time_epoch -e ip.src -e ip.dst -e tls.record.content_type -e tls.record.length -e tcp.len -r pcap_file "tcp.port == 443 and tls.record.content_type == 23"
```

### tshark (Live Capture)
```bash
# TLS Handshake and Certificate Details (Live)
tshark -i interface -t ad -T fields -E header=y -E separator=, -e frame.time_epoch -e ip.src -e ip.dst -e tls.handshake.type -e tls.handshake.version -e x509sat.commonName -e x509sat.organizationName -e x509ce.dNSName -e x509af.validity.notBefore -e x509af.validity.notAfter "port 443"

# HTTPS Application Data Flow (Live)
tshark -i interface -t ad -T fields -E header=y -E separator=, -e frame.time_epoch -e ip.src -e ip.dst -e tls.record.content_type -e tls.record.length -e tcp.len "port 443"
```

---

## SMB (Port 445)

### tshark (File Analysis)
```bash
# SMB Commands and File Operations
tshark -t ad -T fields -E header=y -E separator=, -e frame.time_epoch -e ip.src -e ip.dst -e smb2.cmd -e smb2.filename -e smb2.response.in -e smb2.nt_status -e smb2.session_id -e smb2.tree_id -r pcap_file "tcp.port == 445"

# SMB Authentication and Sessions
tshark -t ad -T fields -E header=y -E separator=, -e frame.time_epoch -e ip.src -e ip.dst -e smb2.cmd -e smb2.session_id -e smb2.security_blob -e ntlmssp.auth.username -e ntlmssp.auth.domain -r pcap_file "tcp.port == 445 and smb2.cmd == 1"
```

### tshark (Live Capture)
```bash
# SMB Commands and File Operations (Live)
tshark -i interface -t ad -T fields -E header=y -E separator=, -e frame.time_epoch -e ip.src -e ip.dst -e smb2.cmd -e smb2.filename -e smb2.response.in -e smb2.nt_status -e smb2.session_id -e smb2.tree_id "port 445"

# SMB Authentication and Sessions (Live)
tshark -i interface -t ad -T fields -E header=y -E separator=, -e frame.time_epoch -e ip.src -e ip.dst -e smb2.cmd -e smb2.session_id -e smb2.security_blob -e ntlmssp.auth.username -e ntlmssp.auth.domain "port 445"
```

---

## MySQL (Port 3306)

### tshark (File Analysis)
```bash
# MySQL Login and Commands
tshark -t ad -T fields -E header=y -E separator=, -e frame.time_epoch -e ip.src -e ip.dst -e mysql.command -e mysql.query -e mysql.user -e mysql.schema -e mysql.affected_rows -e mysql.insert_id -r pcap_file "tcp.port == 3306"

# MySQL Response Data
tshark -t ad -T fields -E header=y -E separator=, -e frame.time_epoch -e ip.src -e ip.dst -e mysql.num_fields -e mysql.num_rows -e mysql.eof -e mysql.error_code -e mysql.error_message -r pcap_file "tcp.port == 3306"
```

### tshark (Live Capture)
```bash
# MySQL Login and Commands (Live)
tshark -i interface -t ad -T fields -E header=y -E separator=, -e frame.time_epoch -e ip.src -e ip.dst -e mysql.command -e mysql.query -e mysql.user -e mysql.schema -e mysql.affected_rows -e mysql.insert_id "port 3306"

# MySQL Response Data (Live)
tshark -i interface -t ad -T fields -E header=y -E separator=, -e frame.time_epoch -e ip.src -e ip.dst -e mysql.num_fields -e mysql.num_rows -e mysql.eof -e mysql.error_code -e mysql.error_message "port 3306"
```

---

## RDP (Port 3389)

### tshark (File Analysis)
```bash
# RDP Connection and Authentication
tshark -t ad -T fields -E header=y -E separator=, -e frame.time_epoch -e ip.src -e ip.dst -e rdp.type -e rdp.length -e x224.type -e mcs.type -e rdp.negReq.type -e rdp.negRsp.type -r pcap_file "tcp.port == 3389"

# RDP Virtual Channel Data
tshark -t ad -T fields -E header=y -E separator=, -e frame.time_epoch -e ip.src -e ip.dst -e rdp.type -e rdp.shareControlHeader.type -e rdp.channelId -e rdp.length -r pcap_file "tcp.port == 3389 and rdp.shareControlHeader"
```

### tshark (Live Capture)
```bash
# RDP Connection and Authentication (Live)
tshark -i interface -t ad -T fields -E header=y -E separator=, -e frame.time_epoch -e ip.src -e ip.dst -e rdp.type -e rdp.length -e x224.type -e mcs.type -e rdp.negReq.type -e rdp.negRsp.type "port 3389"

# RDP Virtual Channel Data (Live)
tshark -i interface -t ad -T fields -E header=y -E separator=, -e frame.time_epoch -e ip.src -e ip.dst -e rdp.type -e rdp.shareControlHeader.type -e rdp.channelId -e rdp.length "port 3389"
```

---

## QUIC (Port 443 UDP)

### tshark (File Analysis)
```bash
# QUIC Connection Details
tshark -t ad -T fields -E header=y -E separator=, -e frame.time_epoch -e ip.src -e ip.dst -e quic.connection.number -e quic.packet.packet_number -e quic.frame.type -e quic.tls.handshake.type -r pcap_file "udp.port == 443 and quic"

# QUIC HTTP/3 Data
tshark -t ad -T fields -E header=y -E separator=, -e frame.time_epoch -e ip.src -e ip.dst -e quic.connection.number -e http3.headers.name -e http3.headers.value -e http3.data.length -r pcap_file "udp.port == 443 and http3"
```

### tshark (Live Capture)
```bash
# QUIC Connection Details (Live)
tshark -i interface -t ad -T fields -E header=y -E separator=, -e frame.time_epoch -e ip.src -e ip.dst -e quic.connection.number -e quic.packet.packet_number -e quic.frame.type -e quic.tls.handshake.type "udp port 443 and quic"

# QUIC HTTP/3 Data (Live)
tshark -i interface -t ad -T fields -E header=y -E separator=, -e frame.time_epoch -e ip.src -e ip.dst -e quic.connection.number -e http3.headers.name -e http3.headers.value -e http3.data.length "udp port 443 and http3"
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

## Basic Analysis Commands (Corrected)

### tshark (File Analysis)
```bash
# Count connections per protocol
tshark -r pcap_file -T fields -e tcp.dstport -e udp.dstport | sort | uniq -c | sort -nr

# Top talkers
tshark -r pcap_file -T fields -e ip.src -e ip.dst | sort | uniq -c | sort -nr | head -20

# Timeline of key events
tshark -r pcap_file -T fields -e frame.time_epoch -e ip.src -e ip.dst -e tcp.dstport | sort -n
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

---


## Usage Notes for TShark 4.4.9

- **File Analysis (`-r`)**: Always use display filter syntax
- **Live Capture (`-i`)**: Use capture filter syntax  
- **CSV Output**: Use `-E separator=,` for comma-delimited output that works on all platforms
- **Complex Filters**: Use parentheses for proper logical grouping
- **Protocol Detection**: Use protocol names (`dns`, `http`, `tls`) when available instead of port numbers for better accuracy