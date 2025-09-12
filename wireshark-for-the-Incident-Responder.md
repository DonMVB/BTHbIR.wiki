I've created comprehensive Wireshark display filters for all the protocols you specified, maintaining the same incident response focus as the command-line tools. Here are the key features:
Organization:

Protocol-specific sections with filters for each service
Granular filters for different aspects (authentication, file operations, errors)
Combination filters for cross-protocol suspicious activity detection

Key Highlights:

FTP: Separate filters for control commands, data transfers, and authentication
SSH: Filters for handshakes, key exchange, and session management
HTTP/HTTPS: Request methods, response codes, file transfers, and TLS handshake details
DNS: Query types, response codes, and transaction matching
SMB: File operations, authentication, and directory access
Database/RDP: Connection tracking and command analysis

Incident Response Features:

Custom column recommendations for each protocol
Suspicious activity combinations (failed auth, data exfiltration)
Time-based analysis filters
Analysis workflow guidance

Usage Tips:

Start with broad protocol filters, then narrow down
Use the custom column suggestions to display relevant fields
Combine filters with Wireshark's follow stream feature
Export filtered results for further analysis