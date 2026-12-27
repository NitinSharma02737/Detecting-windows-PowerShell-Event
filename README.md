# Day 1 Simulating-and-Detecting-windows-PowerShell-Event

**Project Overview**

Performed a basic Windows SOC lab to simulate PowerShell command execution and monitor the activity using Windows Event Logging.

Enabled PowerShell Script Block Logging through Group Policy, executed PowerShell commands, and verified the generated Event ID 4104 in Windows Event Viewer.

**Lab Architecture**

Operating System: Windows

Command Execution: Windows PowerShell

Logging: PowerShell Script Block Logging

Monitoring: Windows Event Viewer

**Implementation**

Enabled PowerShell Script Block Logging through Local Group Policy Editor. Executed the PowerShell command to retrieve local user accounts. Opened Windows Event Viewer and navigated to PowerShell Operational Logs. Identified Event ID 4104 and verified that the executed PowerShell command was recorded in the event details.

**PowerShell Command**

Get-LocalUser | Select-Object Name, Enabled

**Event Monitoring**

PowerShell Script Block Logging (Event ID 4104)

Verified the executed PowerShell command in Windows Event Viewer.

**Skills Demonstrated**

Windows Event Logging | PowerShell Monitoring | Group Policy Configuration | Event ID Analysis | Basic SOC Investigation

**Screenshots**

Add screenshots of Script Block Logging configuration, PowerShell command execution, and Event ID 4104 in Windows Event Viewer here.

**Tools Used**

Windows PowerShell | Group Policy Editor | Windows Event Viewer | VMWare

<img width="809" height="604" alt="image" src="https://github.com/user-attachments/assets/599802db-556f-4a5e-9579-3503b528dcac" />
<img width="808" height="619" alt="image" src="https://github.com/user-attachments/assets/7711d8f9-97f2-4736-a065-573a69d7d19f" />

<img width="810" height="599" alt="image" src="https://github.com/user-attachments/assets/d75aa5a5-7d1f-4b6e-8721-a83542009d97" />
