# Network Traffic Analysis Commands
# Replace 'input.pcap' with your actual pcap file or use '-i interface' for live capture

## 1. TOP 10 TALKERS BY SOURCE IP

# tshark version:
tshark -r input.pcap -T fields -e ip.src | sort | uniq -c | sort -nr | head -10

# tcpdump version (requires additional processing):
tcpdump -r input.pcap -nn | awk '{print $3}' | cut -d'.' -f1-4 | sort | uniq -c | sort -nr | head -10

# Alternative tshark with better formatting:
tshark -r input.pcap -q -z conv,ip | grep -E "^[0-9]" | sort -k5 -nr | head -10


## 2. LEAST TALKERS BY SOURCE IP (Bottom 10 that actually sent packets)

# tshark version:
tshark -r input.pcap -T fields -e ip.src | sort | uniq -c | sort -n | head -10

# tcpdump version:
tcpdump -r input.pcap -nn | awk '{print $3}' | cut -d'.' -f1-4 | sort | uniq -c | sort -n | head -10


## 3. LONG TAIL ANALYSIS: SOURCE IP TO DESTINATION PORT (Ranked by count)

# tshark version:
tshark -r input.pcap -T fields -e ip.src -e tcp.dstport -e udp.dstport | \
awk '{if($2!="") print $1","$2; else if($3!="") print $1","$3}' | \
sort | uniq -c | sort -nr

# More comprehensive tshark version including protocol info:
tshark -r input.pcap -T fields -e ip.src -e ip.proto -e tcp.dstport -e udp.dstport | \
awk '{
    if($2=="6" && $3!="") print $1","$3",TCP"; 
    else if($2=="17" && $4!="") print $1","$4",UDP"
}' | sort | uniq -c | sort -nr

# tcpdump version (TCP only):
tcpdump -r input.pcap -nn tcp | awk '{print $3","$5}' | \
sed 's/:[^,]*,/,/' | sed 's/:.*//' | sort | uniq -c | sort -nr


## 4. ICMP TRAFFIC SUMMARY (Type, Code, Source, Dest with counts)

# tshark version:
tshark -r input.pcap -Y "icmp" -T fields -e ip.src -e ip.dst -e icmp.type -e icmp.code | \
awk '{print $1","$2","$3","$4}' | sort | uniq -c | sort -nr

# Enhanced tshark version with better formatting:
tshark -r input.pcap -Y "icmp" -T fields -e ip.src -e ip.dst -e icmp.type -e icmp.code | \
awk '{printf "%s -> %s (Type:%s Code:%s)\n", $1, $2, $3, $4}' | sort | uniq -c | sort -nr

# tcpdump version:
tcpdump -r input.pcap icmp -v | grep -E "ICMP|>" | \
awk '/ICMP/ {type=$0; getline; print type " " $0}' | sort | uniq -c | sort -nr


## BONUS: COMPLETE PIPELINE EXAMPLES

# Complete pipeline for live analysis (replace eth0 with your interface):
# Top talkers from live traffic:
tshark -i eth0 -T fields -e ip.src | sort | uniq -c | sort -nr | head -10

# Complete analysis pipeline saving to files:
PCAP_FILE="input.pcap"
echo "=== TOP 10 TALKERS ===" > analysis_results.txt
tshark -r $PCAP_FILE -T fields -e ip.src | sort | uniq -c | sort -nr | head -10 >> analysis_results.txt

echo -e "\n=== LEAST 10 TALKERS ===" >> analysis_results.txt
tshark -r $PCAP_FILE -T fields -e ip.src | sort | uniq -c | sort -n | head -10 >> analysis_results.txt

echo -e "\n=== SOURCE IP TO DEST PORT ANALYSIS ===" >> analysis_results.txt
tshark -r $PCAP_FILE -T fields -e ip.src -e tcp.dstport -e udp.dstport | \
awk '{if($2!="") print $1","$2; else if($3!="") print $1","$3}' | \
sort | uniq -c | sort -nr >> analysis_results.txt

echo -e "\n=== ICMP TRAFFIC SUMMARY ===" >> analysis_results.txt
tshark -r $PCAP_FILE -Y "icmp" -T fields -e ip.src -e ip.dst -e icmp.type -e icmp.code | \
awk '{printf "%s -> %s (Type:%s Code:%s)\n", $1, $2, $3, $4}' | sort | uniq -c | sort -nr >> analysis_results.txt

echo "Analysis complete! Results saved to analysis_results.txt"