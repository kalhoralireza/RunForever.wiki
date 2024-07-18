# Index
- [Index](#index)
- [0. User vs System-wide Registry Entries](#0-user-vs-system-wide-registry-entries)
- [1. `Run` and `RunOnce` Registry Keys](#1-run-and-runonce-registry-keys)
- [2. Winlogon](#2-winlogon)
  - [2.1 Userinit](#21-userinit)
  - [2.2 Taskman](#22-taskman)
- [3. RunOnceEx](#3-runonceex)

# 0. User vs System-wide Registry Entries
- User-specific registry entries are served under `HKEY_CURRENT_USER` (`HKCU`) and will apply only to the current user.
- System-wide registry entries are served under `HKEY_LOCAL_MACHINE` (`HKLM`) and will apply to everyone.

# 1. `Run` and `RunOnce` Registry Keys
```
HKEY_LOCAL_MACHINE\Software\Microsoft\Windows\CurrentVersion\Run
HKEY_LOCAL_MACHINE\Software\Microsoft\Windows\CurrentVersion\RunOnce
HKEY_CURRENT_USER\Software\Microsoft\Windows\CurrentVersion\Run
HKEY_CURRENT_USER\Software\Microsoft\Windows\CurrentVersion\RunOnce
```
Use `Run` or `RunOnce` registry keys to make a program run when a user logs on. The 'RunOnce' key makes the program run one time, and then the key will be deleted.
- The data value for a key is a command line no longer than 260 characters.
- You can write multiple entries under a key.
- According to Microsoft, if more than one program is registered under any particular key, the order in which those programs run is indeterminate.
- The value of a `RunOnce` key is deleted before the command line is run, unless you provide an exclamation point (!) to defer deletion of the value until after the command runs.
- By default, these keys are ignored when the computer is started in Safe Mode.
- The value name of `RunOnce` keys can be prefixed with an asterisk (`*`) to force the program to run even in Safe Mode.

## 1.1 How to run?
- CMD:
```batch
reg add HKLM\Software\Microsoft\Windows\CurrentVersion\Run /v "<any-entry-name>" /t REG_EXPAND_SZ /d "<path-to-binary>" /f
```
> `REG_EXPAND_SZ` is a data type used in the Windows registry. It stores a string value that can contain references to environment variables.

- PowerShell:
```powershell
New-ItemProperty -Path HKLM:\Software\Microsoft\Windows\CurrentVersion\Run -Name "<any-entry-name>" -PropertyType ExpandString -Value "<path-to-binary>"
```

## 1.2 References
- https://learn.microsoft.com/en-us/windows/win32/setupapi/run-and-runonce-registry-keys
- https://learn.microsoft.com/en-us/windows/win32/sysinfo/registry-value-types
- https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.management/new-itemproperty?view=powershell-7.4

# 2. Winlogon
```
HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\Windows NT\CurrentVersion\Winlogon
```
The **Winlogon registry** manages the logon process, including user authentication, loading user profiles, and launching the Windows shell.

The specific registry entries within Winlogon that can be used to run a binary file automatically include:
1. `Userinit`
2. `Taskman`

## 2.1 Userinit
`Userinit.exe` is an application that is executed by `MSGina.dll` when the user has logged on. Multiple executables can be specified by separating them with commas. Each executable will be launched sequentially.
### 2.1.1 How to run?
- CMD:
```batch
reg add "HKLM\Software\Microsoft\Windows NT\CurrentVersion\Winlogon" /v Userinit /t REG_SZ /d "C:\Windows\system32\userinit.exe,<path-to-binary>" /f
```
- PowerShell:
```powershell
Set-ItemProperty -Path "HKLM:\SOFTWARE\Microsoft\Windows NT\CurrentVersion\Winlogon" -Name "Userinit" -Value "C:\Windows\system32\userinit.exe,<path-to-binary>"
```
## 2.2 Taskman
The `Taskman` entry specifies an alternative task manager to run. If this value is set, the specified executable will be launched instead of the default task manager.
### 2.2.1 How to run?
- CMD:
```batch
reg add "HKLM\Software\Microsoft\Windows NT\CurrentVersion\Winlogon" /v Taskman /t REG_SZ /d "<path-to-binary>" /f
```
- PowerShell:
```powershell
Set-ItemProperty -Path "HKLM:\SOFTWARE\Microsoft\Windows NT\CurrentVersion\Winlogon" -Name "Taskman" -Value "<path-to-binary>"
```

## References
- [Userinit](https://learn.microsoft.com/en-us/previous-versions/windows/it-pro/windows-2000-server/cc939862(v=technet.10))
- [Taskman](https://learn.microsoft.com/en-us/previous-versions/windows/it-pro/windows-2000-server/cc957402(v=technet.10)?redirectedfrom=MSDN)

# 3. RunOnceEx
```text
HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\Windows\CurrentVersion\RunOnceEx
HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\Windows\CurrentVersion\RunOnceEx\000x
```
The `RunOnceEx` registry key in Windows is used to execute commands or applications the next time the system starts. After execution, the entries are deleted from the registry.
- Each subkey under RunOnceEx represents a set of commands that can be grouped logically.
- The `RunOnceEx` registry key sort the entries and sections alphabetically to force a deterministic order.
- The `RunOnceEx` registry key does not exist by default in recent versions of Windows.
- Entries within a subkey are typically formatted as follows:
```text
HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\Windows\CurrentVersion\RunOnceEx\<SubKey>
"<Any-Name>" = <path-to-binary>
```

## 2.2.1 How to run?
- CMD:
```batch
reg add "HKLM\Software\Microsoft\Windows\CurrentVersion\RunOnceEx\<Any-Name>" /v <any-entry-name> /t REG_SZ /d "<path-to-binary>" /f
```
- PowerShell:
```powershell
New-Item -Path "HKLM:\Software\Microsoft\Windows\CurrentVersion\RunOnceEx\<Any-Name>" -Force;Set-ItemProperty -Path "HKLM:\Software\Microsoft\Windows\CurrentVersion\RunOnceEx\<Any-Name>" -Name "<any-entry-name>" -Value "<path-to-binary>"
```
## References
- [Description of the RunOnceEx Registry Key](https://support.microsoft.com/en-gb/topic/description-of-the-runonceex-registry-key-b85fcbfa-281f-96cb-defc-27ef4ab38142)
- [Description of the RunOnceEx Registry Key - Detailed](https://mskb.pkisolutions.com/kb/310593)

