Here is a list of Wireshark display filters for common protocols. This list maintains an incident response focus as the command-line tools on the [tcpdump and tshark](https://github.com/DonMVB/BTHbIR/wiki/wireshark-for-the-Incident-Responder) page.

Oganization:
* Protocol-specific sections with filters for each service
* Granular filters for different aspects (authentication, file operations, errors)
* Combination filters for cross-protocol suspicious activity detection

Key Highlights:
* FTP: Separate filters for control commands, data transfers, and authentication
* SSH: Filters for handshakes, key exchange, and session management
* HTTP/HTTPS: Request methods, response codes, file transfers, and TLS handshake details
* DNS: Query types, response codes, and transaction matching
* SMB: File operations, authentication, and directory access
* Database/RDP: Connection tracking and command analysis

Incident Response Features:
* Custom column recommendations for each protocol
* Suspicious activity combinations (failed auth, data exfiltration)
* Time-based analysis filters
* Analysis workflow guidance

Usage Tips:
* Start with broad protocol filters, then narrow down
* Use the custom column suggestions to display relevant fields
* Combine filters with Wireshark's follow stream feature
* Export filtered results for further analysis

# Incident Response Wireshark Display Filters

## General Notes
- Apply filters in Wireshark's display filter bar
- Use custom columns to display relevant fields alongside timestamp, source IP, and destination IP
- Combine filters with logical operators (and, or, not) as needed
- Right-click packets to follow streams for detailed analysis

---

## Custom Columns Setup
**Recommended custom columns for incident response (View → Columns):**
1. Time (Absolute date and time with milliseconds)
2. Source IP
3. Destination IP
4. Source Port
5. Destination Port
6. Protocol
7. Info (default - shows protocol-specific information)

---

## FTP (Port 21)

### Basic FTP Traffic
``` 
ftp or ftp-data
```

### FTP Control Channel Commands
```
ftp.request.command
```

### FTP Login Attempts
```
ftp.request.command == "USER" or ftp.request.command == "PASS"
```

### FTP Directory Operations
```
ftp.request.command == "LIST" or ftp.request.command == "NLST" or ftp.request.command == "PWD" or ftp.request.command == "CWD"
```

### FTP File Transfer Operations
```
ftp.request.command == "RETR" or ftp.request.command == "STOR" or ftp.request.command == "APPE"
```

### FTP Data Transfer Start/End
```
ftp.request.command == "PASV" or ftp.request.command == "PORT" or ftp-data
```

### FTP Response Codes (Success/Failure)
```
ftp.response.code >= 200 and ftp.response.code < 300
ftp.response.code >= 400
```

---

## SSH (Port 22)

### All SSH Traffic
```
ssh
```

### SSH Protocol Version Exchange
```
ssh.protocol
```

### SSH Key Exchange
```
ssh.message_code == 30 or ssh.message_code == 31 or ssh.message_code == 32 or ssh.message_code == 33
```

### SSH Authentication Attempts
```
ssh.message_code == 50 or ssh.message_code == 51 or ssh.message_code == 52
```

### SSH Session Start/End (TCP level)
```
tcp.port == 22 and (tcp.flags.syn == 1 or tcp.flags.fin == 1 or tcp.flags.rst == 1)
```

### SSH Connection Establishment
```
tcp.port == 22 and tcp.flags.syn == 1 and tcp.flags.ack == 0
```

---

## Telnet (Port 23)

### All Telnet Traffic
```
telnet
```

### Telnet Login Prompts
```
telnet and (frame contains "login:" or frame contains "Login:" or frame contains "username:" or frame contains "Username:")
```

### Telnet Commands (look for common patterns)
```
telnet and (frame contains "ls" or frame contains "pwd" or frame contains "cd" or frame contains "cat" or frame contains "vi" or frame contains "nano")
```

### Telnet Raw Data
```
tcp.port == 23 and data
```

---

## SMTP (Port 25)

### All SMTP Traffic
```
smtp
```

### SMTP HELO/EHLO Commands
```
smtp.req.command == "HELO" or smtp.req.command == "EHLO"
```

### SMTP Authentication
```
smtp.req.command == "AUTH"
```

### SMTP Message Flow
```
smtp.req.command == "MAIL" or smtp.req.command == "RCPT" or smtp.req.command == "DATA"
```

### SMTP Message Content
```
smtp.data.fragment or imf
```

### SMTP Recipients and Subjects
```
imf.to or imf.from or imf.subject
```

### SMTP Response Codes
```
smtp.response.code
```

---


## DNS (Port 53)

### All DNS Traffic
```
dns
```
### DNS Queries Only
```
dns.flags.response == 0
```
### DNS Responses Only
```
dns.flags.response == 1
```
### Put them together
```
dns.flags.response == 0 or  dns.flags.response == 1
```
### DNS Query Types
```
dns.qry.type == 1    # A records
dns.qry.type == 28   # AAAA records  
dns.qry.type == 15   # MX records
dns.qry.type == 5    # CNAME records
```

### DNS Specific Domain Queries
```
dns.qry.name contains "example.com"
```

### DNS Response Codes
```
dns.flags.rcode != 0  # Non-successful responses
dns.flags.rcode == 3  # NXDOMAIN
```

### DNS Transaction Matching
```
dns.id == 12345  # Replace with specific transaction ID
```

---

## HTTP (Port 80)

### All HTTP Traffic
```
http
```

### HTTP Request Methods
```
http.request.method == "GET"
http.request.method == "POST"
http.request.method == "PUT"
http.request.method == "DELETE"
```

### HTTP Specific URLs
```
http.request.uri contains "/admin"
http.request.uri contains ".php"
http.host == "example.com"
```

### HTTP POST Data
```
http.request.method == "POST" and http.file_data
```

### HTTP Response Codes
```
http.response.code >= 200 and http.response.code < 300  # Success
http.response.code >= 400 and http.response.code < 500  # Client errors
http.response.code >= 500  # Server errors
```

### HTTP File Downloads
```
http.content_type contains "application/octet-stream" or http.content_type contains "application/zip"
```

### HTTP Authentication
```
http.authorization or http.www_authenticate
```

---

## POP3 (Port 110)

### All POP3 Traffic
```
pop
```

### POP3 Authentication
```
pop.request.command == "USER" or pop.request.command == "PASS"
```

### POP3 Message Operations
```
pop.request.command == "LIST" or pop.request.command == "RETR" or pop.request.command == "DELE"
```

### POP3 Session Management
```
pop.request.command == "STAT" or pop.request.command == "QUIT"
```

### POP3 Email Content
```
pop.data.fragment or imf
```

### POP3 Response Indicators
```
pop.response.indicator == "+OK" or pop.response.indicator == "-ERR"
```

---

## HTTPS/TLS (Port 443 TCP)

### All HTTPS Traffic
```
tls or ssl
```

### TLS Handshake
```
tls.handshake.type == 1  # Client Hello
tls.handshake.type == 2  # Server Hello
tls.handshake.type == 11 # Certificate
tls.handshake.type == 14 # Server Hello Done
```

### TLS Certificate Details
```
x509ce.dNSName or x509sat.commonName
```

### TLS Certificate Chain
```
tls.handshake.certificate
```

### TLS Application Data
```
tls.record.content_type == 23
```

### TLS Alerts
```
tls.record.content_type == 21
```

### TLS Version Specific
```
tls.record.version == 0x0303  # TLS 1.2
tls.record.version == 0x0304  # TLS 1.3
```

---

## SMB (Port 445)

### All SMB Traffic
```
smb2 or smb
```

### SMB Session Setup
```
smb2.cmd == 1  # Session Setup
```

### SMB Authentication
```
ntlmssp or smb2.cmd == 1
```

### SMB File Operations
```
smb2.cmd == 5   # Create (file open)
smb2.cmd == 6   # Close
smb2.cmd == 8   # Read
smb2.cmd == 9   # Write
```

### SMB Directory Operations
```
smb2.cmd == 14  # Find (directory listing)
```

### SMB Tree Connect (Share Access)
```
smb2.cmd == 3  # Tree Connect
```

### SMB File Names
```
smb2.filename
```

### SMB Response Status
```
smb2.nt_status != 0x00000000  # Non-successful responses
```

---

## MySQL (Port 3306)

### All MySQL Traffic
```
mysql
```

### MySQL Login
```
mysql.login_request or mysql.response_code == 10
```

### MySQL Query Commands
```
mysql.command == 3  # Query
```

### MySQL Specific Query Types
```
mysql.query contains "SELECT"
mysql.query contains "INSERT"
mysql.query contains "UPDATE"
mysql.query contains "DELETE"
mysql.query contains "CREATE"
mysql.query contains "DROP"
```

### MySQL Database Selection
```
mysql.command == 2  # Init DB
```

### MySQL Error Responses
```
mysql.response_code == 255  # Error packet
```

---

## RDP (Port 3389)

### All RDP Traffic
```
rdp
```

### RDP Connection Negotiation
```
rdp.type == 1  # Connection Request
rdp.type == 2  # Connection Confirm
```

### RDP Authentication
```
rdp.securityHeader or ntlmssp
```

### RDP Virtual Channels
```
rdp.channelId
```

### RDP File Transfer (if using clipboard/drive redirection)
```
rdp.shareControlHeader.type == 23  # Data PDU
```

---

## QUIC (Port 443 UDP)

### All QUIC Traffic
```
quic
```

### QUIC Initial Packets
```
quic.header_form == 1 and quic.long.packet_type == 0
```

### QUIC Handshake
```
quic.header_form == 1 and quic.long.packet_type == 2
```

### QUIC HTTP/3 Traffic
```
http3
```

### QUIC HTTP/3 Headers
```
http3.headers.name or http3.headers.value
```

### QUIC Connection Migration
```
quic.connection.number
```

---

## Combination Filters for Incident Response

### Suspicious Activity Combinations
```
# Failed authentication across protocols
(ftp.response.code >= 500) or (smtp.response.code >= 500) or (pop.response.indicator == "-ERR") or (http.response.code == 401) or (smb2.nt_status == 0xc000006d)

# Data exfiltration patterns  
(ftp.request.command == "RETR") or (http.request.method == "POST") or (smb2.cmd == 8 and frame.len > 1000)

# Administrative access
(telnet and frame contains "sudo") or (ssh.message_code == 50) or (rdp.type == 1) or (smb2.filename contains "admin")
```

### Time-based Analysis
```
# Activity during off-hours (adjust time ranges as needed)
frame.time >= "2024-01-01 18:00:00" and frame.time <= "2024-01-02 06:00:00"
```

### High-volume Data Transfer
```
# Large data transfers
frame.len > 1400 and (ftp-data or http or smb2.cmd == 8)
```

---

## Analysis Workflow

1. **Start Broad**: Use basic protocol filters (e.g., `http`, `ftp`, `ssh`)
2. **Narrow Down**: Add specific command/operation filters
3. **Follow Streams**: Right-click packets → Follow → TCP/UDP/SSL Stream
4. **Export Objects**: File → Export Objects → HTTP/SMB/etc.
5. **Statistics**: Statistics menu for protocol hierarchy, conversations, endpoints
6. **Time Analysis**: Use time-based filters to focus on incident timeframes

---

## Custom Column Suggestions by Protocol

### For FTP Analysis:
- Add column: `ftp.request.command`
- Add column: `ftp.response.code`

### For HTTP Analysis:
- Add column: `http.request.method`
- Add column: `http.request.uri`
- Add column: `http.response.code`

### For DNS Analysis:
- Add column: `dns.qry.name`
- Add column: `dns.qry.type`
- Add column: `dns.flags.rcode`

### For SMB Analysis:
- Add column: `smb2.cmd`
- Add column: `smb2.filename`
- Add column: `smb2.nt_status`

---

## Pro Tips

1. **Save Filters**: Save commonly used filters in Wireshark's filter bookmarks
2. **Use Coloring Rules**: Create coloring rules for different types of events
3. **Export Results**: Use File → Export → Specified Packets to save filtered results
4. **Combine with Statistics**: Use Statistics → Protocol Hierarchy with filters applied
5. **Time Display**: Ensure View → Time Display Format is set to "Date and Time of Day" with milliseconds

