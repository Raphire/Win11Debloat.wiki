## Replacing pinned apps layout in Start

Win11Debloat can replace the layout of pinned apps in the Windows 11 start menu for a specific user, or for all existing & new users. The script does this by replacing the binary `start2.bin` file, which is responsible for storing your list of pinned apps, with a provided template file. To get your own template file, simply create your desired pinned apps layout in Start and copy the `start2.bin` file from `%localappdata%\Packages\Microsoft.Windows.StartMenuExperienceHost_cw5n1h2txyewy\LocalState\`. You can then use this file for other users or even on other computers.

> [!CAUTION]
> Ensure you use a valid `start2.bin` file from a Windows installation with version 22621 or later as a template. Using an invalid file will cause the Start layout to revert to the Windows default, and could cause other issues.

To replace the start menu, launch the script with the `-ReplaceStart` or `-ReplaceStartAllUsers` parameter, followed by the full path to the template file. Example:
```Powershell
& ([scriptblock]::Create((irm "https://debloat.raphi.re/"))) -ReplaceStart "C:/start2.bin"
```

## Running as another user

Win11Debloat can apply changes to a different user profile instead of the currently logged-in user. This allows you to quickly apply changes to multiple users, without having the switch accounts. It also makes it possible to run the script for users that do not have administrator rights.

> [!IMPORTANT]
> The specified user must have logged on at least once before Win11Debloat can make any changes to the account.

To run Win11Debloat as another user, simply select the `Other user` option in the graphical interface when asked what user you want to apply changes to and enter the username of the account. You can also run as another user via the command-line interface. To do this, simply execute the script with the `-User` parameter, followed by the name of the user account. 

Example:
```Powershell
& ([scriptblock]::Create((irm "https://debloat.raphi.re/"))) -User "Jack"
```

Do note that apps, by default, are still uninstalled for all users, regardless of user selection. You can change this behaviour by specifying a user with the `-AppRemovalTarget` parameter. Simply specify the name of the user with the command, or use `CurrentUser` to remove apps for the currently logged in user.

Example:
```Powershell
& ([scriptblock]::Create((irm "https://debloat.raphi.re/"))) -RemoveApps -AppRemovalTarget "Raphire"
```

## Sysprep Mode

Sysprep Mode applies user-specific changes to the Windows default user profile, this ensures that any new user accounts created after running the script will automatically have all of the changes applied to it.  Machine-wide changes affect all users.

> [!NOTE]
> Because of technical limitations some of the changes made in Sysprep Mode will only be applied after a new user logs in for the first time. This means that these changes will not be visible until the user logs out and back in again.

To use Sysprep Mode, launch Win11Debloat with the `-Sysprep` parameter. 

Example:
```Powershell
& ([scriptblock]::Create((irm "https://debloat.raphi.re/"))) -Sysprep
```

You can use the `-Sysprep` parameter in combination with [other parameters](https://github.com/Raphire/Win11Debloat/wiki/Command%E2%80%90line-Interface#parameters). For example, if you want to quickly apply the recommended changes in Sysprep mode without requiring any user input during runtime, you can run the script with the -Sysprep, -RunDefaults, and -Silent parameters:
```Powershell
& ([scriptblock]::Create((irm "https://debloat.raphi.re/"))) -Sysprep -RunDefaults -Silent
```

### Windows Audit Mode
With Sysprep Mode, Win11Debloat can even make changes to a Windows image before any accounts are created. To do this, you first need to enter Windows Audit Mode by pressing **CTRL+SHIFT+F3** in the OOBE (Out-Of-Box-Experience) screen. This will boot your computer into Windows' built-in administrator account. From there, start a new Powershell window as administrator and launch the script with the `-Sysprep` parameter as explained above. Once the script completes, simply exit Windows Audit Mode and you're done! All user accounts will have the changes automatically applied to them.

Please refer to [this article](https://learn.microsoft.com/en-us/windows-hardware/manufacture/desktop/boot-windows-to-audit-mode-or-oobe?view=windows-11) from Microsoft for more information about Windows Audit Mode.