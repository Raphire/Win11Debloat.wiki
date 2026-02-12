All of the functionality offered by Win11Debloat is available right from the command line. This allows you to not only run Win11Debloat directly from Powershell, but also integrate it in your existing setup/configuration scripts or automate it using Task Scheduler. You can find a few different examples below.

> [!TIP]
> Check out the Parameters section on [this page](https://github.com/Raphire/Win11Debloat/wiki/Command%E2%80%90line-Interface#parameters) for a full list of all parameters that are supported by Win11Debloat. 

## Examples

### Example 1: Automatically download and run Win11Debloat

This example will automatically download and run the latest version of Win11Debloat. 4 parameters are passed to the script in this example: `-Silent` to ensure the script runs without requiring any user input, `-CreateRestorePoint` ensures a restore point is created before execution, `-RemoveApps` removes the [default selection](https://github.com/Raphire/Win11Debloat/wiki/Default-Settings#default-app-selection) of apps, and `-DisableTelemetry` disables telemetry.

```Powershell
& ([scriptblock]::Create((irm "https://debloat.raphi.re/"))) -Silent -CreateRestorePoint -RemoveApps -DisableTelemetry
```

### Example 2: Run Win11Debloat in a background process

This example starts a new powershell process where the script is executed in a hidden window. The process points to the script at `C:\Win11Debloat\Win11Debloat.ps1`. The script is run with 2 parameters: `-Silent` to ensure the script runs without requiring any user input, and `-RunDefaults` which runs the [default settings](https://github.com/Raphire/Win11Debloat/wiki/Default-Settings) automatically. `-Verb RunAs` ensures the command is run as administrator.

```Powershell
Start-Process powershell.exe -PassThru -ArgumentList "-executionpolicy bypass -WindowStyle Hidden -File C:\Win11Debloat\Win11Debloat.ps1 -Silent -RunDefaults" -Verb RunAs
```
### Example 3: Automate with Task Scheduler

This example will use [Task Scheduler](https://learn.microsoft.com/en-us/windows/win32/taskschd/about-the-task-scheduler) to execute Win11Debloat. Task Scheduler is a built-in Windows utility that allows users to automate the execution of scripts, programs, or tasks at specified times or events. In the case of this example we'll create a basic task that runs when you sign in.

First, open Task Scheduler and create a basic task

![Image](https://github.com/user-attachments/assets/b287ea2b-ec8a-4144-9c65-aa8b186373ff)

Choose a name for the task

![Image](https://github.com/user-attachments/assets/af13603f-8c77-4149-9b39-b0787029cf72)

Set the start trigger to 'When I log on' to ensure the script is run after the user logs on.

![Image](https://github.com/user-attachments/assets/96ae5895-18b3-47f2-9265-cbd1aae2ee23)

Set action type to `Start a program`.

![Image](https://github.com/user-attachments/assets/c9070a32-9d2f-482c-b1ac-974be7439a56)

Set program to `powershell.exe`, and set arguments to the script file path and add any parameters you want to use at the end, with spaces in between. Below are a few different options. For these examples the script is run with the `-Silent` and `-RunDefaults` parameters.

**Option 1**

Run the script using a locally saved copy at `C:\Win11Debloat\Win11Debloat.ps1`.
```Powershell
"C:\Win11Debloat\Win11Debloat.ps1" -RunDefaults -Silent
```

**Option 2**

Run the script in a hidden window, using a locally saved copy at `C:\Win11Debloat\Win11Debloat.ps1`.
```Powershell
-WindowStyle Hidden "C:\Win11Debloat\Win11Debloat.ps1" -RunDefaults -Silent
```

**Option 3**

Automatically download & run the latest version of the script.
```Powershell
& ([scriptblock]::Create((irm "https://debloat.raphi.re/"))) -RunDefaults -Silent
```

![Image](https://github.com/user-attachments/assets/90dd5720-6a9f-40db-8d3b-c34e10de85a5)

Next, make sure to tick `Open the Properties dialog for this task when I click Finish`, then click `Finish`.

![Image](https://github.com/user-attachments/assets/75c51e8d-9c40-49e7-81ac-4fafcb9356d6)

Now the Properties window will open, make sure to select the correct user here and tick `Run with highest privileges`. 

![image](https://github.com/user-attachments/assets/7757ce8b-b6de-4ca1-9cb2-0a2c61476157)

And you're done! The script should now automatically run every time you log on.