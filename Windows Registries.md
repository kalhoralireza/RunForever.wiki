# Index
- [0. User vs System-wide Registry Entries](#0-user-vs-system-wide-registry-entries)
- [1. `Run` and `RunOnce` Registry Keys](#1-run-and-runonce-registry-keys)
    - [1.1. How to run?](#11-how-to-run)
    - [1.2. References](#12-references)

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
```
reg add HKLM\Software\Microsoft\Windows\CurrentVersion\Run /v "<any-entry-name>" /t REG_EXPAND_SZ /d "<path-to-binary>" /f
```
> `REG_EXPAND_SZ` is a data type used in the Windows registry. It stores a string value that can contain references to environment variables.

- PowerShell:
```
New-ItemProperty -Path HKLM:\Software\Microsoft\Windows\CurrentVersion\Run -Name "<any-entry-name>" -PropertyType ExpandString -Value "<path-to-binary>"
```

## 1.2 References
- https://learn.microsoft.com/en-us/windows/win32/setupapi/run-and-runonce-registry-keys
- https://learn.microsoft.com/en-us/windows/win32/sysinfo/registry-value-types
- https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.management/new-itemproperty?view=powershell-7.4
