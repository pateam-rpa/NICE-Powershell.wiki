# Setup Invoke-Task.ps1 & Invoke-Task-Volume.ps1

Copy the PowerShell script you want to use into
D:\nice_systems\RTServer\scripts\
In case of tight security, make sure SYSTEM has the permissions to read and execute the ps1 files.

## Configure a task to run
1. Open Windows Task Scheduler (taskschd.msc)
2. If this is the first time creating a task, to keep things organized, create a new folder under 'Task Scheduler Library' called 'Invokers'
3. After creating the folder, open it, and click 'Create Task...' (not 'Create Basic Task...)
4. Give it a name, e.g. which process will this invoke.
5. Under security options click 'Change User or Group...', in the new window type 'SYSTEM' and click ok, this should set the user account to be used to NT AUTHORITY\SYSTEM. Alternative: Use a service account.
6. Go to the triggers tab and click New.
7. For example add a task to begin on a schedule with the following parameters:
* Weekly
* Start today at 05:00
* Recur every 1 week on: Monday, Tuesday, Wednesday, Thursday and Friday
* Repeat the task every: 8 minutes (note you can type in this field!! the drop down is not a restriction)
* For the duration of: 15 hours (same as the above, just type what you need)
8. Repeat if you want to add more triggers, e.g. to run on a saturday.
9. Go to Actions and click new
10. Select Start a program and set the following parameters:
* Program/script: Powershell.exe
* Leave 'Start in' empty
* Add arguments: you will need to adjust this to your own needs; the format is
### Invoke-Task-Volume.ps1
-file <NICE INSTALL DIR>\scripts\Invoke-Task-Volume.ps1 <dprojID> <Robotic workflow ID> "<Display name of robotic workflow>" <priority, e.g. 1, 4 or 9> <number of tasks to invoke(passing on to the robot>

For example:
-file D:\nice_systems\RTServer\scripts\Invoke-Task-Volume.ps1 dproj_rbdioskBzs2bIrjNkhs0z $Project.workflowItem1_x5ii "My first RPA process" 4 1

### Invoke-Task.ps1
-file <NICE INSTALL DIR>\scripts\Invoke-Task.ps1 <dprojID> <Robotic workflow ID> "<Display name of robotic workflow>" <priority, e.g. 1, 4 or 9>

For example:
-file D:\nice_systems\RTServer\scripts\Invoke-Task-Volume.ps1 dproj_rbdioskBzs2bIrjNkhs0z $Project.workflowItem1_x5ii "My first RPA process" 4
11. Click ok to close
12. These are the settings we typically use, obviously more settings are possible, task scheduler is quite flexible.







