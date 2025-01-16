# Task Scheduler
Task Scheduler is a built-in Windows component that allows users and system administrators to schedule automated tasks to run at specific times, intervals, or in response to certain triggers (e.g., system events or user actions). These tasks can execute programs, scripts, or commands.

## How to run?
### Syntax
```batch
schtasks /create /sc <scheduletype> /tn <taskname> /tr <taskrun> /ru {[<domain>\]<user> | system}
```
- `/tn`: Task name
- `/tr`: task to run
- `/sc`: Schedule type (e.g., `onlogon`, `onstart`)
- `/ru`: Run as a specific user (SYSTEM grants high privileges)

### Examples
- Scheduled Tasks for Startup Execution (**Adminstrator**):
```batch
schtasks /create /tn "<any-name>" /tr "<path-to-binary>" /sc onlogon /ru SYSTEM
```


- Scheduled Tasks to run when the system is idle:
```batch
schtasks /create /tn "<any-name>" /tr "<path-to-binary>" /sc onidle /i "<idle-time-in-minutes>"
```

- Scheduled Tasks to run every `<n>` minutes:
```batch
schtasks /create /sc minute /mo <n> /tn "<any-name>" /tr "<path-to-binary>"
```

- Scheduled Tasks to run every `<n>` hours:
```batch
schtasks /create /sc hourly /mo <n> /tn "<any-name>" /tr "<path-to-binary>"
```

- Scheduled Tasks to run every `<n>` days:
```batch
schtasks /create /sc daily /mo <n> /tn "<any-name>" /tr "<path-to-binary>"
```

- Deleting a scheduled task:
```batch
schtasks /delete /tn "<Task-Name>"
```

## References
- [schtasks commands](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/schtasks)
- [schtasks create](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/schtasks-create)
- [Task Scheduler](https://learn.microsoft.com/en-us/windows/win32/taskschd/task-scheduler-start-page)