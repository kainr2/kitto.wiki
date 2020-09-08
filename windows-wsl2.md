# Install WSL2
You will need Win10 build 2004 or later

## Enable WSL and Virtual Machine Platform
Run in **PowerShell** with _administrator_ privilege
```
### Enable WSL
dism.exe /online /enable-feature /featurename:Microsoft-Windows-Subsystem-Linux /all /norestart

### Win10 (2004)
dism.exe /online /enable-feature /featurename:VirtualMachinePlatform /all /norestart

### Select WSL2
wsl --set-default-version 2
```

Reference:
* https://www.omgubuntu.co.uk/how-to-install-wsl2-on-windows-10
* https://medium.com/swlh/get-wsl2-working-on-windows-10-2ee84ef8ed43

## Install App and OS
In Microsoft Store, install...
* Windows Terminal
* Linux OS

## [Optional] Update Port Reservation
As for Sept 2020, Hyper-V has a way of **dynamically** reserving thousands of ports that are normally used by different apps (sub-10K range).  This sometimes make apps failed after a restart due to reservations.  To fix this problem, we will move its reservation to 40K+ range.

```
### Show what ports are being reserved
netsh int ipv4 show excludedportrange protocol=tcp

netsh int ipv6 show excludedportrange protocol=tcp

### Change the range for dynamic ports
netsh int ipv4 set dynamic tcp start=49152 num=16384

netsh int ipv6 set dynamic tcp start=49152 num=16384

### Prevent port reservation
reg add HKLM\SYSTEM\CurrentControlSet\Services\hns\State /v EnableExcludedPortRange /d 0 /f
```

Reference:
* https://stackoverflow.com/questions/48478869/cannot-bind-to-some-ports-due-to-permission-denied/62061654#62061654
* https://github.com/docker/for-win/issues/3171

