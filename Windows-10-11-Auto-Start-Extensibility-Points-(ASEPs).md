In order to extract information using the reg command, at the command line, use this format:

```
reg query "HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\Run"

HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\Windows\CurrentVersion\Run
    SecurityHealth    REG_EXPAND_SZ    %windir%\system32\SecurityHealthSystray.exe
    RtkAudUService    REG_SZ    "C:\Windows\System32\DriverStore\FileRepository\realtekservice.inf_amd64_9366beb5d0043df3\RtkAudUService64.exe" -background
```
In order to extract this information using PowerShell, you need specific syntax for the registry path. HKLM\X needs to be HKLM:\X, as shown in the sample code below.

```
Write-Host "Analyzing Run Keys..." 
$RunKeyPaths = @(
    "HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Run"
)
foreach ($path in $RunKeyPaths) {
    Write-Host "Analyzing: $path"     
    if (Test-Path $path) {
        try {
            $regItems = Get-ItemProperty -Path $path -ErrorAction Stop            
            # Get all property names except the default PowerShell properties
            $propertyNames = $regItems.PSObject.Properties.Name | Where-Object {
                $_ -notin @('PSPath', 'PSParentPath', 'PSChildName', 'PSDrive', 'PSProvider')
            }
            
            if ($propertyNames.Count -gt 0) {
                foreach ($propertyName in $propertyNames) {
                    $value = $regItems.$propertyName
                    $dataType = $value.GetType().Name                    
                    Write-Host "  Name: $propertyName" 
                    Write-Host "  Data: $value"
                }
            } else {
                Write-Host "  No startup entries found in this key" 
            }
        }
        catch {
            Write-Host "  Error reading registry key: $($_.Exception.Message)"
        }
    } else {
        Write-Host "  Path does not exist: $path"     
    }
    Write-Host "-----"
} 
```
# Registry-Based ASEPs
## Run Keys

HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\Run
HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\RunOnce
HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\RunOnceEx
HKCU\SOFTWARE\Microsoft\Windows\CurrentVersion\Run
HKCU\SOFTWARE\Microsoft\Windows\CurrentVersion\RunOnce
HKCU\SOFTWARE\Microsoft\Windows\CurrentVersion\RunOnceEx
HKLM\SOFTWARE\WOW6432Node\Microsoft\Windows\CurrentVersion\Run (64-bit systems)
HKLM\SOFTWARE\WOW6432Node\Microsoft\Windows\CurrentVersion\RunOnce (64-bit systems)

## RunServices Keys
HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\RunServices
HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\RunServicesOnce
HKCU\SOFTWARE\Microsoft\Windows\CurrentVersion\RunServices
HKCU\SOFTWARE\Microsoft\Windows\CurrentVersion\RunServicesOnce

## Policies Run Keys
HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\Policies\Explorer\Run
HKCU\SOFTWARE\Microsoft\Windows\CurrentVersion\Policies\Explorer\Run

## Windows NT/2000/XP/Vista/7/8/10/11 Specific
HKLM\SOFTWARE\Microsoft\Windows NT\CurrentVersion\Winlogon\Userinit
HKLM\SOFTWARE\Microsoft\Windows NT\CurrentVersion\Winlogon\Shell
HKLM\SOFTWARE\Microsoft\Windows NT\CurrentVersion\Winlogon\System
HKLM\SOFTWARE\Microsoft\Windows NT\CurrentVersion\Winlogon\TaskMan
HKLM\SOFTWARE\Microsoft\Windows NT\CurrentVersion\Winlogon\VmApplet
HKLM\SOFTWARE\Microsoft\Windows NT\CurrentVersion\Winlogon\AppSetup
HKLM\SOFTWARE\Microsoft\Windows NT\CurrentVersion\Windows\AppInit_DLLs
HKLM\SOFTWARE\Microsoft\Windows NT\CurrentVersion\Windows\IconServiceLib

## Internet Explorer Browser Helper Objects
HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\Explorer\Browser Helper Objects
HKLM\SOFTWARE\WOW6432Node\Microsoft\Windows\CurrentVersion\Explorer\Browser Helper Objects

## Shell Extensions
HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\Shell Extensions\Approved
HKLM\SOFTWARE\Classes\*\shellex\ContextMenuHandlers
HKLM\SOFTWARE\Classes\*\shellex\PropertySheetHandlers
HKLM\SOFTWARE\Classes\AllFileSystemObjects\ShellEx\ContextMenuHandlers
HKLM\SOFTWARE\Classes\AllFileSystemObjects\ShellEx\DragDropHandlers
HKLM\SOFTWARE\Classes\AllFileSystemObjects\ShellEx\PropertySheetHandlers
HKLM\SOFTWARE\Classes\Directory\shellex\ContextMenuHandlers
HKLM\SOFTWARE\Classes\Directory\shellex\CopyHookHandlers
HKLM\SOFTWARE\Classes\Directory\shellex\DragDropHandlers
HKLM\SOFTWARE\Classes\Directory\shellex\PropertySheetHandlers
HKLM\SOFTWARE\Classes\Drive\shellex\ContextMenuHandlers
HKLM\SOFTWARE\Classes\Folder\shellex\ContextMenuHandlers
HKLM\SOFTWARE\Classes\Folder\shellex\ColumnHandlers

## Windows Explorer Shell Execute Hooks
HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\Explorer\ShellExecuteHooks
HKLM\SOFTWARE\WOW6432Node\Microsoft\Windows\CurrentVersion\Explorer\ShellExecuteHooks

## Shared Task Scheduler
HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\Explorer\SharedTaskScheduler
HKLM\SOFTWARE\WOW6432Node\Microsoft\Windows\CurrentVersion\Explorer\SharedTaskScheduler

## Session Manager
HKLM\SYSTEM\CurrentControlSet\Control\Session Manager\BootExecute
HKLM\SYSTEM\CurrentControlSet\Control\Session Manager\SetupExecute
HKLM\SYSTEM\CurrentControlSet\Control\Session Manager\S0InitialCommand

S## ervices
HKLM\SYSTEM\CurrentControlSet\Services\* (where Start=2 for automatic)
HKLM\SYSTEM\CurrentControlSet\Services\*\Parameters\ServiceDll

## Known DLLs
HKLM\SYSTEM\CurrentControlSet\Control\Session Manager\KnownDLLs

## LSA Authentication Packages
HKLM\SYSTEM\CurrentControlSet\Control\Lsa\Authentication Packages
HKLM\SYSTEM\CurrentControlSet\Control\Lsa\Notification Packages
HKLM\SYSTEM\CurrentControlSet\Control\Lsa\Security Packages

## Network Providers
HKLM\SYSTEM\CurrentControlSet\Control\NetworkProvider\Order\ProviderOrder

## Print Monitor
HKLM\SYSTEM\CurrentControlSet\Control\Print\Monitors

## WinSock Providers
HKLM\SYSTEM\CurrentControlSet\Services\WinSock2\Parameters\Protocol_Catalog9\Catalog_Entries
HKLM\SYSTEM\CurrentControlSet\Services\WinSock2\Parameters\NameSpace_Catalog5\Catalog_Entries
## Image File Execution Options
HKLM\SOFTWARE\Microsoft\Windows NT\CurrentVersion\Image File Execution Options\*\Debugger
HKLM\SOFTWARE\WOW6432Node\Microsoft\Windows NT\CurrentVersion\Image File Execution Options\*\Debugger

## Windows Load/Run Keys (Legacy)
HKLM\SYSTEM\CurrentControlSet\Control\Session Manager\Execute
HKCU\SOFTWARE\Microsoft\Windows NT\CurrentVersion\Windows\Load
HKCU\SOFTWARE\Microsoft\Windows NT\CurrentVersion\Windows\Run

## Terminal Server
HKLM\SYSTEM\CurrentControlSet\Control\Terminal Server\Wds\rdpwd\StartupPrograms

## Active Setup
HKLM\SOFTWARE\Microsoft\Active Setup\Installed Components\*\StubPath
HKLM\SOFTWARE\WOW6432Node\Microsoft\Active Setup\Installed Components\*\StubPath

## Group Policy Scripts
HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\Group Policy\Scripts\Startup
HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\Group Policy\Scripts\Shutdown
HKCU\SOFTWARE\Microsoft\Windows\CurrentVersion\Group Policy\Scripts\Logon
HKCU\SOFTWARE\Microsoft\Windows\CurrentVersion\Group Policy\Scripts\Logoff

## Windows 10/11 Specific Registry Locations
HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\Explorer\StartupApproved\Run
HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\Explorer\StartupApproved\Run32
HKCU\SOFTWARE\Microsoft\Windows\CurrentVersion\Explorer\StartupApproved\Run
HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\Explorer\StartupApproved\StartupFolder
HKCU\SOFTWARE\Microsoft\Windows\CurrentVersion\Explorer\StartupApproved\StartupFolder

## Windows Search Protocol Handlers
HKLM\SOFTWARE\Microsoft\Windows Search\ProtocolHandlers

## Credential Providers
HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\Authentication\Credential Providers
HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\Authentication\Credential Provider Filters
## Scheduled Tasks (Registry)
HKLM\SOFTWARE\Microsoft\Windows NT\CurrentVersion\Schedule\TaskCache\Tasks
HKLM\SOFTWARE\Microsoft\Windows NT\CurrentVersion\Schedule\TaskCache\Tree

## Windows Error Reporting
HKLM\SOFTWARE\Microsoft\Windows\Windows Error Reporting\RuntimeExceptionHelperModules

## Windows Subsystem for Linux (WSL)
HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\Lxss\DefaultDistribution

# File System ASEPs
## Startup Folders
C:\Users\[Username]\AppData\Roaming\Microsoft\Windows\Start Menu\Programs\Startup
C:\ProgramData\Microsoft\Windows\Start Menu\Programs\Startup
C:\Users\All Users\Microsoft\Windows\Start Menu\Programs\Startup (Legacy)
C:\Users\All Users\Start Menu\Programs\Startup (Legacy)

## System Directories
%SystemRoot%\System32\ (DLL hijacking potential)
%SystemRoot%\SysWOW64\ (DLL hijacking potential on 64-bit systems)
%SystemRoot%\ (DLL hijacking potential)
%ProgramFiles%\ and subdirectories
%ProgramFiles(x86)%\ and subdirectories (64-bit systems)

## User Profile Directories
%UserProfile%\AppData\Local\
%UserProfile%\AppData\Roaming\
%UserProfile%\AppData\LocalLow\

# Common DLL Hijacking Locations
Application directory (same folder as executable)
Current working directory
System directories
Windows directory
Directories listed in PATH environment variable

# Task Scheduler ASEPs
C:\Windows\System32\Tasks\ (Task files)
C:\Windows\Tasks\ (Legacy .job files)
Scheduled Tasks accessible via schtasks.exe command
Task Scheduler MMC snap-in locations

# Windows Management Instrumentation (WMI) ASEPs
WMI Event Subscriptions
SELECT * FROM Win32_StartupCommand (WMI query showing startup items)
WMI Event Consumers
WMI Event Filters
Permanent WMI Event Subscriptions in ROOT\SUBSCRIPTION namespace

# Windows Services Framework
Windows Services installed via InstallUtil.exe
Services registered through Service Control Manager (SCM)
.NET Services using ServiceBase class

# Component Object Model (COM) ASEPs
COM Class Registrations
HKLM\SOFTWARE\Classes\CLSID
HKCU\SOFTWARE\Classes\CLSID
HKLM\SOFTWARE\WOW6432Node\Classes\CLSID (64-bit systems)
DCOM Applications
HKLM\SOFTWARE\Classes\AppID

# Windows 10/11 Modern App ASEPs
Windows Store Apps (UWP) startup tasks
HKCU\SOFTWARE\Classes\ActivatableClasses\Package
Background tasks for UWP applications
Application manifest declarations for background execution

# Boot and Startup Process ASEPs - you cannot easily query these, but you should be aware that they are vectors that are exploitable
Master Boot Record (MBR)
Volume Boot Record (VBR)
Windows Boot Manager (bootmgr)
Boot Configuration Data (BCD)
%SystemRoot%\System32\drivers\ (kernel drivers)
UEFI boot entries

# Additional Windows 10/11 Specific ASEPs
Cortana integration points
Windows Hello authentication providers
Microsoft Edge extensions
Windows Defender exclusions and overrides
Windows Update delivery optimization
OneDrive sync client integration
Windows 10/11 background apps settings

# Legacy ASEPs (May still be present, or Windows XP anyone?)
win.ini file [windows] section load= and run=
system.ini file modifications
Autoexec.bat (very legacy systems)
Config.sys (very legacy systems)

# Persistence Mechanisms Often Overlooked
Windows Event Log subscriptions
Performance counter DLLs
Network Location Awareness (NLA) service hooks
Windows File Protection (WFP) exclusions
Application Compatibility shims
PowerShell profile scripts
Office add-ins and macros
Browser extensions and plugins (for research, check out the Dec 2024 Cyberhaven event)
Font loading mechanisms
Screen saver executable replacement

# PowerShell-Specific ASEPs
PowerShell profiles: 
$PROFILE.CurrentUserCurrentHost
$PROFILE.CurrentUserAllHosts
$PROFILE.AllUsersCurrentHost
$PROFILE.AllUsersAllHosts
PowerShell module auto-loading
PowerShell execution policy bypasses

# Windows Subsystem for Linux (WSL) ASEPs
WSL distribution startup commands
Linux cron jobs within WSL instances
WSL service integrations with Windows
________________________________________
Note: This list covers the most common and known ASEPs for Windows 10 and 11. New ones are discovered and Microsoft frequently updates Windows. YMMV.

