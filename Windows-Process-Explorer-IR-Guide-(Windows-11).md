# Enhanced Windows Process Explorer Incident Response Guide (Windows 11)

## Overview
Process Explorer (ProcExp) by Microsoft Sysinternals is an essential tool for Windows incident response and malware analysis. This guide provides comprehensive procedures for identifying suspicious processes and conducting initial triage.

## Initial Setup and Configuration

### Administrative Privileges
- **Always run Process Explorer as Administrator** to access all process details
- Right-click and "Run as administrator" or use elevated command prompt
- Without admin privileges, many system process details will be inaccessible

### Essential Configuration Settings
1. **Enable Image Signature Verification**
   - Navigate to `Options → Verify Image Signatures`
   - This validates digital signatures and displays status in the "Verified Signer" column
   - Unsigned Microsoft processes are highly suspicious

2. **Enable Lower Pane Views**
   - `View → Show Lower Pane → DLLs` - Shows loaded libraries and their paths
   - `View → Show Lower Pane → Handles` - Displays file/registry handles (useful for persistence analysis)

3. **Additional Useful Columns**
   - Right-click column headers to add:
     - **Verified Signer** - Shows digital signature status
     - **Image Path** - Full executable path
     - **Command Line** - Complete command with arguments
     - **Start Time** - Process start timestamp
     - **TCP/IP** - Network connection indicator

## Critical Process Analysis Tabs

When investigating suspicious processes, examine these tabs in the Process Properties dialog:

### 1. Image Tab (Primary Analysis)
- **Path**: Verify executable location matches expected directory
- **Command Line**: Review full command with parameters for anomalies
- **Autostart Location**: Check if process has persistence mechanisms
- **Digital Signature**: Unsigned Microsoft-looking processes are red flags
- **Version Info**: Examine file description, company name, and version details

### 2. Performance Tab (New Addition)
- **CPU Usage History**: Unusual spikes or sustained high usage
- **I/O Activity**: Excessive disk or network activity patterns
- **Memory Usage**: Abnormal memory consumption

### 3. TCP/IP Tab (Network Analysis)
- **Active Connections**: Unexpected outbound connections
- **Listening Ports**: Services bound to unusual ports
- **Remote Endpoints**: Connections to suspicious IPs/domains
- **Note**: Network data is volatile and changes rapidly

### 4. Strings Tab (Content Analysis)
- **Embedded Strings**: Scroll through for:
  - Hardcoded passwords or credentials
  - Domain names and URLs
  - File paths indicating dropped files
  - Error messages revealing functionality
  - Cryptocurrency wallet addresses

### 5. Environment Tab (Context Information)
- **Environment Variables**: May reveal injection techniques
- **Current Directory**: Working directory of the process
- **User Context**: Which user account is running the process

### 6. Services Tab (System Integration)
- **Service Information**: If process hosts Windows services
- **Service Dependencies**: Related system components

## Normal Windows 11 Process Baseline

### Core System Processes
1. **System (PID 4)**
   - Only one instance
   - No parent process
   - Runs as NT AUTHORITY\SYSTEM
   - No image path (kernel process)

2. **smss.exe (Session Manager)**
   - Parent: System process
   - Runs as NT AUTHORITY\SYSTEM
   - Location: `%SystemRoot%\System32`
   - Starts immediately after boot

3. **csrss.exe (Client/Server Runtime)**
   - Multiple instances (one per session)
   - Parent: smss.exe (initially)
   - Location: `%SystemRoot%\System32`
   - Critical system process

4. **wininit.exe (Windows Initialization)**
   - Single instance
   - Parent: smss.exe
   - Runs as NT AUTHORITY\SYSTEM
   - Location: `%SystemRoot%\System32`

5. **winlogon.exe (Windows Logon Process)**
   - One per interactive session
   - Parent: smss.exe
   - Location: `%SystemRoot%\System32`

6. **services.exe (Service Control Manager)**
   - Single instance
   - Parent: wininit.exe
   - Runs as NT AUTHORITY\SYSTEM
   - Location: `%SystemRoot%\System32`

7. **lsass.exe (Local Security Authority)**
   - Single instance
   - Parent: wininit.exe
   - Runs as NT AUTHORITY\SYSTEM
   - Location: `%SystemRoot%\System32`
   - **High-value target for attackers**

8. **svchost.exe (Service Host)**
   - Multiple instances (5-15+ typical)
   - Parent: services.exe
   - Command line includes `-k` parameter with service group
   - Location: `%SystemRoot%\System32`

9. **explorer.exe (Windows Explorer)**
   - One per interactive user session
   - Parent: userinit.exe (which then exits)
   - Runs as logged-in user
   - Location: `%SystemRoot%`

### Windows 11 Specific Processes
10. **dwm.exe (Desktop Window Manager)**
    - Single instance per session
    - Handles visual effects and composition

11. **RuntimeBroker.exe**
    - Multiple instances for UWP app permissions
    - Parent: svchost.exe

12. **StartMenuExperienceHost.exe**
    - Handles Windows 11 Start Menu
    - May have multiple instances

## Suspicious Process Indicators

### File System Red Flags
1. **Unusual Locations**
   - Executables in `%SystemRoot%` root (not System32/SysWOW64)
   - User directories: `C:\Users\[user]\AppData\Local\Temp`
   - Temporary directories: `C:\Temp`, `C:\tmp`
   - Downloads folder persistence
   - Config directories: `%SystemRoot%\Config`

2. **File Naming Anomalies**
   - Random character strings: `ab3c4g9.exe`, `xkj2m9n.exe`
   - Misspelled system processes: `svchost.exe` → `svch0st.exe`
   - Similar names in wrong locations: `explorer.exe` in System32
   - No file description or version info

### Digital Signature Issues
1. **Missing Signatures**
   - Microsoft-looking processes without valid signatures
   - System processes that should be signed but aren't

2. **Invalid Signatures**
   - Expired certificates
   - Revoked certificates
   - Self-signed certificates for system-like processes

### Behavioral Anomalies
1. **Network Activity**
   - Unexpected outbound connections
   - Connections to known malicious IPs
   - Non-standard ports for legitimate processes
   - Beaconing behavior (regular periodic connections)

2. **Resource Usage**
   - Excessive CPU usage without clear purpose
   - High memory consumption
   - Unusual disk I/O patterns
   - Network traffic inconsistent with process purpose

3. **Parent-Child Relationships**
   - Wrong parent processes (e.g., explorer.exe spawning svchost.exe)
   - System processes with user-mode parents
   - Unusual process trees

## Incident Response Procedures

### Initial Triage Steps
1. **Document Current State**
   - Screenshot the process tree
   - Export process list: `File → Save`
   - Note system time and timezone

2. **Process Isolation**
   - Right-click suspicious process → **Suspend Process**
   - This stops execution while preserving memory
   - Do NOT kill immediately - you'll lose forensic data

3. **Memory Acquisition**
   - Right-click suspended process → **Create Dump → Create Full Dump**
   - Save to secure location for analysis
   - Include process tree dumps if parent/child relationships suspicious

4. **Network Documentation**
   - Screenshot TCP/IP tab before suspension
   - Document all network connections and ports
   - Note remote IP addresses and ports

5. **Process Termination**
   - After memory dump: Right-click → **Kill Process Tree**
   - This terminates the process and all children
   - Monitor for automatic restart (indicates persistence)

### Advanced Analysis Techniques

#### VirusTotal Integration
- Right-click process → **Check VirusTotal**
- Submits file hash for multi-engine scanning
- **Caution**: This uploads file metadata to public service
- Alternative: Use hash lookup first to avoid submission

#### DLL Analysis
- Switch lower pane to DLL view
- Look for:
  - DLLs loaded from unusual locations
  - Unsigned DLLs in system processes
  - Known malicious library names
  - Process hollowing indicators (mismatched DLLs)

#### Handle Analysis
- Switch lower pane to Handle view
- Examine:
  - Open file handles (may reveal dropped files)
  - Registry keys (persistence mechanisms)
  - Mutexes and events (malware coordination)
  - Named pipes (inter-process communication)

## Enhanced Suspicious Indicators

### Process Hollowing Detection
- Legitimate process name with suspicious memory regions
- DLLs that don't match the expected process
- Mismatched file descriptions vs. actual behavior

### Living-off-the-Land Binaries (LOLBins)
- PowerShell with suspicious command lines
- Rundll32.exe with unusual DLL parameters
- Regsvr32.exe with network activity
- Wscript.exe/Cscript.exe with encoded payloads

### Persistence Mechanisms
- Processes with autostart entries
- Services with unusual names or descriptions
- Scheduled tasks (check Environment tab for TASK_* variables)
- WMI event consumers

## Documentation and Evidence Collection

### Critical Information to Capture
1. **Process Details**
   - Full image path and command line
   - Process ID (PID) and Parent PID (PPID)
   - Start time and user context
   - Digital signature status

2. **Network Connections**
   - Local and remote IP:Port pairs
   - Connection state and protocol
   - Process responsible for each connection

3. **File System Artifacts**
   - DLL load paths and signatures
   - File handles and registry keys
   - Temporary files created

4. **Memory Dumps**
   - Full process dumps of suspicious processes
   - Parent process dumps if relationship suspicious
   - System memory dump if widespread infection suspected

## Integration with Other Tools

### Recommended Complementary Tools
- **Autoruns**: Identify persistence mechanisms
- **TCPView**: Real-time network connection monitoring
- **PsList**: Command-line process listing
- **Volatility**: Advanced memory analysis of acquired dumps
- **YARA**: Pattern matching for malware identification

### PowerShell Integration
Process Explorer can be launched and configured via PowerShell:
```powershell
# Download and run Process Explorer
Start-Process "procexp64.exe" -Verb RunAs -ArgumentList "/AcceptEula"
```

## Limitations and Considerations

### Anti-Analysis Evasion
- Some malware detects Process Explorer and modifies behavior
- Consider using alternative tools if evasion suspected
- Use kernel-level analysis tools for rootkit detection

### Performance Impact
- Image signature verification can slow system performance
- DLL view increases memory usage
- Consider impact on production systems

### Legal and Compliance
- Memory dumps may contain sensitive data
- Follow organizational data handling policies
- Consider privacy implications of VirusTotal submissions

## Updated Recommendations

### Windows 11 Specific Considerations
1. **Windows Defender Integration**
   - Check processes against Windows Security exclusions
   - Verify Defender Real-time Protection status

2. **UWP and Modern Apps**
   - Understanding RuntimeBroker.exe behavior
   - ApplicationFrameHost.exe for UWP apps
   - Modern app sandbox limitations

3. **Enhanced Security Features**
   - Virtualization-based security impacts
   - Windows Hello and biometric processes
   - Credential Guard related processes

### Automation Opportunities
- Script common analysis tasks
- Integrate with SIEM/SOAR platforms
- Automated baseline comparisons
- Regular process inventory and comparison

This enhanced guide provides a comprehensive framework for using Process Explorer in Windows 11 incident response scenarios, incorporating modern threats and defensive techniques.