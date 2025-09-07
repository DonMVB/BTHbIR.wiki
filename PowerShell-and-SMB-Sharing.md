# PowerShell Commands for SMB Share Management and Monitoring

#=============================================================================
# 1. SHARING A DIRECTORY
#=============================================================================

# Create a new SMB share
New-SmbShare -Name "ShareName" -Path "C:\Path\To\Directory" -FullAccess "Everyone"

# Create share with specific permissions
New-SmbShare -Name "SecureShare" -Path "C:\SecretFiles" -ReadAccess "Domain\Users" -FullAccess "Domain\Admins"

# Create share with description and folder enumeration settings
New-SmbShare -Name "DataShare" -Path "C:\Data" -Description "Company Data Share" -FolderEnumerationMode AccessBased -FullAccess "Domain\Users"

# View existing shares
Get-SmbShare

# View specific share details
Get-SmbShare -Name "ShareName"

#=============================================================================
# 2. DETERMINE SOURCE IP ADDRESSES AND USERS MAPPING TO SHARES
#=============================================================================

# Get all active SMB sessions (shows connected users and their IPs)
Get-SmbSession

# Get sessions for a specific share
Get-SmbSession | Where-Object {$_.ShareName -eq "ShareName"}

# Get detailed session information with source IP and username
Get-SmbSession | Select-Object SessionId, ClientComputerName, ClientUserName, NumOpens, SecondsIdle, SecondsExists

# Get sessions with filtering for specific IP range
Get-SmbSession | Where-Object {$_.ClientComputerName -like "192.168.*"}

# Get sessions and format for better readability
Get-SmbSession | Format-Table -AutoSize SessionId, ClientComputerName, ClientUserName, @{Name="Connected Since";Expression={(Get-Date).AddSeconds(-$_.SecondsExists)}}, NumOpens

# Alternative method using WMI (older systems compatibility)
Get-WmiObject -Class Win32_ServerSession | Select-Object ComputerName, UserName, ActiveTime, IdleTime

# Get connection details including authentication type
Get-SmbConnection

#=============================================================================
# 3. OPEN FILES ON SHARES (Multiple Methods)
#=============================================================================

# Method 1: Get-SmbOpenFile (Primary method - works without openfiles tracking)
# Shows all open files across all shares
Get-SmbOpenFile

# Get open files for a specific share
Get-SmbOpenFile | Where-Object {$_.ShareRelativePath -like "*ShareName*"}

# Get open files with detailed information
Get-SmbOpenFile | Select-Object FileId, SessionId, Path, ShareRelativePath, ClientComputerName, ClientUserName

# Get open files filtered by client IP/computer name
Get-SmbOpenFile | Where-Object {$_.ClientComputerName -eq "192.168.1.100"}

# Method 2: Using WMI Win32_ServerConnection (shows mapped drives/connections)
Get-WmiObject -Class Win32_ServerConnection | Select-Object ComputerName, ShareName, UserName, ActiveTime

# Method 3: NET commands via PowerShell (legacy but sometimes useful)
# Show sessions
& net session

# Show open files (requires openfiles tracking, but let's try anyway)
& net file

# Method 4: Using CIM (newer alternative to WMI)
Get-CimInstance -ClassName Win32_ServerSession | Select-Object ComputerName, UserName, ActiveTime, IdleTime

#=============================================================================
# 4. COMPREHENSIVE MONITORING FUNCTIONS
#=============================================================================

# Function to get complete share activity overview
function Get-ShareActivity {
    param(
        [string]$ShareName = $null
    )
    
    Write-Host "=== SMB Share Activity Report ===" -ForegroundColor Cyan
    Write-Host "Generated: $(Get-Date)" -ForegroundColor Gray
    Write-Host ""
    
    # Active Sessions
    Write-Host "Active Sessions:" -ForegroundColor Yellow
    if ($ShareName) {
        $sessions = Get-SmbSession | Where-Object {$_.ShareName -eq $ShareName}
    } else {
        $sessions = Get-SmbSession
    }
    $sessions | Format-Table -AutoSize
    
    # Open Files
    Write-Host "Open Files:" -ForegroundColor Yellow
    if ($ShareName) {
        $openFiles = Get-SmbOpenFile | Where-Object {$_.Path -like "*$ShareName*"}
    } else {
        $openFiles = Get-SmbOpenFile
    }
    $openFiles | Format-Table -AutoSize
    
    # Summary
    Write-Host "Summary:" -ForegroundColor Green
    Write-Host "  Active Sessions: $($sessions.Count)"
    Write-Host "  Open Files: $($openFiles.Count)"
    Write-Host "  Unique Users: $(($sessions | Select-Object -Unique ClientUserName).Count)"
    Write-Host "  Unique IPs: $(($sessions | Select-Object -Unique ClientComputerName).Count)"
}

# Function to monitor specific directory (by path)
function Get-DirectoryActivity {
    param(
        [Parameter(Mandatory=$true)]
        [string]$DirectoryPath
    )
    
    Write-Host "=== Directory Activity: $DirectoryPath ===" -ForegroundColor Cyan
    
    # Find shares that match this directory
    $matchingShares = Get-SmbShare | Where-Object {$_.Path -eq $DirectoryPath}
    
    if ($matchingShares) {
        foreach ($share in $matchingShares) {
            Write-Host "Share: $($share.Name)" -ForegroundColor Yellow
            
            # Get sessions for this share
            $sessions = Get-SmbSession | Where-Object {$_.ShareName -eq $share.Name}
            Write-Host "  Active Sessions: $($sessions.Count)"
            $sessions | Format-Table -AutoSize SessionId, ClientComputerName, ClientUserName, NumOpens
            
            # Get open files for this share
            $openFiles = Get-SmbOpenFile | Where-Object {$_.Path -like "*$($share.Name)*"}
            Write-Host "  Open Files: $($openFiles.Count)"
            $openFiles | Format-Table -AutoSize FileId, ShareRelativePath, ClientComputerName, ClientUserName
        }
    } else {
        Write-Host "No shares found for directory: $DirectoryPath" -ForegroundColor Red
    }
}

#=============================================================================
# 5. REAL-TIME MONITORING LOOP
#=============================================================================

# Continuous monitoring function
function Start-ShareMonitoring {
    param(
        [int]$IntervalSeconds = 30,
        [string]$ShareName = $null
    )
    
    Write-Host "Starting SMB Share monitoring (Ctrl+C to stop)..." -ForegroundColor Green
    Write-Host "Refresh interval: $IntervalSeconds seconds" -ForegroundColor Gray
    
    while ($true) {
        Clear-Host
        Get-ShareActivity -ShareName $ShareName
        Start-Sleep -Seconds $IntervalSeconds
    }
}

#=============================================================================
# 6. SECURITY-FOCUSED QUERIES
#=============================================================================

# Detect suspicious activity - multiple connections from same IP
Get-SmbSession | Group-Object ClientComputerName | Where-Object {$_.Count -gt 5} | Select-Object Name, Count

# Find sessions with no recent activity (potential abandoned connections)
Get-SmbSession | Where-Object {$_.SecondsIdle -gt 3600} | Select-Object ClientComputerName, ClientUserName, SecondsIdle

# Find files open for extended periods
Get-SmbOpenFile | Select-Object Path, ClientComputerName, ClientUserName, @{Name="OpenDuration";Expression={[TimeSpan]::FromTicks($_.Locks[0].LockLength)}}

# Administrative shares access
Get-SmbSession | Where-Object {$_.ShareName -like "*$"}

#=============================================================================
# 7. CLEANUP AND MANAGEMENT
#=============================================================================

# Close specific session
# Close-SmbSession -SessionId <SessionID> -Confirm:$false

# Close all sessions for a specific computer
# Get-SmbSession | Where-Object {$_.ClientComputerName -eq "ComputerName"} | Close-SmbSession -Confirm:$false

# Close specific open file
# Close-SmbOpenFile -FileId <FileID> -Confirm:$false

# Remove share
# Remove-SmbShare -Name "ShareName" -Confirm:$false

#=============================================================================
# 8. EXPORT RESULTS
#=============================================================================

# Export session information to CSV
Get-SmbSession | Export-Csv -Path "C:\temp\SMB_Sessions_$(Get-Date -Format 'yyyyMMdd_HHmmss').csv" -NoTypeInformation

# Export open files to CSV
Get-SmbOpenFile | Export-Csv -Path "C:\temp\SMB_OpenFiles_$(Get-Date -Format 'yyyyMMdd_HHmmss').csv" -NoTypeInformation

# Combined report
$report = @{
    'Sessions' = Get-SmbSession
    'OpenFiles' = Get-SmbOpenFile
    'Shares' = Get-SmbShare
}
$report | ConvertTo-Json -Depth 3 | Out-File "C:\temp\SMB_Report_$(Get-Date -Format 'yyyyMMdd_HHmmss').json"

#=============================================================================
# USAGE EXAMPLES
#=============================================================================

<#
# Example 1: Create a share and monitor it
New-SmbShare -Name "TestShare" -Path "C:\TestData" -FullAccess "Everyone"
Get-ShareActivity -ShareName "TestShare"

# Example 2: Monitor specific directory
Get-DirectoryActivity -DirectoryPath "C:\Users\Public\Documents"

# Example 3: Start continuous monitoring
Start-ShareMonitoring -IntervalSeconds 60 -ShareName "TestShare"

# Example 4: Quick security check
Get-SmbSession | Format-Table -AutoSize
Get-SmbOpenFile | Format-Table -AutoSize

# Example 5: Find all external connections
Get-SmbSession | Where-Object {$_.ClientComputerName -notlike "*$env:USERDOMAIN*"}
#>