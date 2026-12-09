Win11Debloat offers a powerful command-line interface which allows you to access all of it's features right from the terminal. Basic operations like applying the defaults can be achieved through an interactive CLI menu, but it's also possible to apply changes directly without requiring any further user input. This opens up a lot of automation opportunities, which is explored in more detail [here](https://github.com/Raphire/Win11Debloat/wiki/Automation).
#### CLI Menu

The interactive CLI menu makes it easy to perform common actions such as:
- Applying the default settings
- Removing specific applications
- Reapplying your last used settings

<img alt="Command-line interface" src="https://github.com/user-attachments/assets/21d663d0-965a-47ac-9848-3b2eefac0270" />

To launch the CLI menu, run the script with the `-CLI` parameter:

```PowerShell
& ([scriptblock]::Create((irm "https://debloat.raphi.re/"))) -CLI
```
#### Running Specific Commands

Alternatively, you can skip the menu and apply specific changes directly by running the script with their respective command-line parameters. Multiple parameters can be used together in a single command. For example, the following command disables Windows telemetry, removes bing web search from the Windows search and removes tips, tricks, and other suggested content while skipping all interactive prompts:
```PowerShell
& ([scriptblock]::Create((irm "https://debloat.raphi.re/"))) -DisableTelemetry -DisableBing -DisableSuggestions -Silent
```

> [!TIP]
> See the Parameters section below for more details on the supported parameters.
## Parameters

Both the quick and advanced launch methods support command-line parameters. A full list of all supported parameters and what they do can be found below.
### Command parameters

| Parameter | Description |
| :---: | --- |
| -CLI | Opens the script CLI menu, instead of the graphical interface. |
| -CreateRestorePoint | Create a system restore point before making any changes. Unless a restore point was already created in the last 24 hours. |
| -Language `<LANGUAGE>` | Set the interface language using a locale code, such as `en-US`. This overrides the saved language preference and system language. |
| -LogPath `<PATH>` | Change in what folder the script will save the log file. By default, logs are saved in `%LOCALAPPDATA%\Win11Debloat\Logs`. If LOCALAPPDATA is unavailable, the script uses the `Logs` folder inside its directory. The specified folder must already exist. |
| -Silent | Suppresses all interactive prompts, so the script will run without requiring any user input. |
| -SkipExplorerRestart | This prevents the script from restarting the Windows Explorer process after applying changes like it would normally do. This means that most of the changes made by Win11Debloat will not be applied until you manually restart or sign-out. |
| -SkipRegistryBackup | Skip the automatic registry backup before applying changes. |
| -Sysprep | Run the script in Sysprep mode. User-specific changes will be applied to the Windows default user profile for new accounts. Machine-wide changes affect all users. Click [here](https://github.com/Raphire/Win11Debloat/wiki/Advanced-Features#sysprep-mode) for more details. |
| -User `<USERNAME>` | This allows you to specify what user the script should apply changes to, instead of the currently logged in user. This user must have logged on at least once, and cannot be logged in at the time the script is run. Click [here](https://github.com/Raphire/Win11Debloat/wiki/Advanced-Features#running-as-another-user) for more details. |
| -WhatIf | Preview the changes that would be made by the script, without actually applying the selected tweaks or removing apps. |

### Preset and configuration parameters

| Parameter | Description |
| :---: | --- |
| -Config `<PATH>` | Run the script with the settings from the provided config file. A config file can currently only be generated through the graphical interface. [Click here](https://github.com/Raphire/Win11Debloat/wiki/Importing-&-Exporting-Configuration) for more details. |
| -RunDefaults | Run the script with the [default settings](https://github.com/Raphire/Win11Debloat/wiki/Default-Settings), including removing the default selection of apps. |
| -RunDefaultsLite | Run the script with the [default settings](https://github.com/Raphire/Win11Debloat/wiki/Default-Settings), but without removing any apps. |
| -RunSavedSettings | Run the script with the settings from last time. These settings are saved to and read from `%LOCALAPPDATA%\Win11Debloat\LastUsedSettings.json`. If LOCALAPPDATA is unavailable, this file is stored in the script directory. |

### App Removal Parameters

Please refer to [this](https://github.com/Raphire/Win11Debloat/wiki/App-Removal) page for more information on app removal.

| Parameter | Description |
| :---: | --- |
| -AppRemovalTarget `<USERNAME>` | This allows you specify for which user(s) apps are removed. It's also possible to enter `AllUsers` or `CurrentUser` to remove apps for all users or the current user respectively. If this parameter is omitted, apps will be removed for all users. If you specify a specific user, the user must have logged on at least once. |
| -Apps `<APPS>` | The selection of apps to remove, specified as a comma separated list. If the `-Apps` parameter is omitted the default selection of apps is removed. Example usage: `-RemoveApps -Apps "Microsoft.OneDrive,Microsoft.Whiteboard"` |
| -ForceRemoveEdge | Forcefully remove Microsoft Edge, this option leaves Core, WebView and Update components installed for compatibility. NOT RECOMMENDED! |
| -RemoveApps | Remove the apps specified with the `-Apps` parameter. If the `-Apps` parameter is omitted the default selection of apps is removed. |
| -RemoveGamingApps | Remove the Xbox App and Xbox Game Bar. |
| -RemoveHPApps | Remove preinstalled HP apps. Click [here](https://github.com/Raphire/Win11Debloat/wiki/App-Removal#hp-apps) for a full list. |

### Feature parameters

Please refer to the [this](https://github.com/Raphire/Win11Debloat/wiki/Features) page for more detailed information on individual features.

| Parameter | Description | Version restrictions |
| :---: | --- | --- |
| -AddFoldersToThisPC | This setting will add common folders like Desktop, Documents, Downloads, Music, Pictures and Videos back to the 'This PC' page in File Explorer. | >= 22000 |
| -ClearStart | Remove all pinned apps from the start menu for this user only | >= 22621 |
| -ClearStartAllUsers | Remove all pinned apps from the start menu for all existing and new users | >= 22621 |
| -CombineMMTaskbarAlways | Always combine taskbar buttons and hide labels for secondary displays | >= 22000 |
| -CombineMMTaskbarNever | Never combine taskbar buttons and show labels for secondary displays | >= 22000 |
| -CombineMMTaskbarWhenFull | Combine taskbar buttons and hide labels when taskbar is full for secondary displays | >= 22000 |
| -CombineTaskbarAlways | Always combine taskbar buttons and hide labels for the main display | >= 22000 |
| -CombineTaskbarNever | Never combine taskbar buttons and show labels for the main display | >= 22000 |
| -CombineTaskbarWhenFull | Combine taskbar buttons and hide labels when taskbar is full for the main display | >= 22000 |
| -DisableAISvcAutoStart | This will set the WSAIFabricSvc service to manual startup, preventing the service from starting automatically with Windows. | >= 22621 |
| -DisableAnimations | This will disable animations and some visual effects in Windows, which can make the interface feel snappier, especially on older hardware. |  |
| -DisableBing | This will turn off Bing web search results and Copilot integration in the Windows search experience. This feature uses policies, which will lock down certain settings. |  |
| -DisableBitlockerAutoEncryption | For devices that support it, Windows 11 automatically enables BitLocker device encryption. Disabling this will turn off automatic encryption of the device, but you can still manually enable BitLocker encryption if desired. Drives that are already encrypted with BitLocker will remain encrypted when this setting is applied. This works best when run in Sysprep mode, before any users are created. | >= 22000 |
| -DisableBraveBloat | This will disable Brave's built-in AI features, Crypto wallet, News, Rewards, Talk and VPN. This feature uses policies, which will lock down certain settings. |  |
| -DisableChromeAI | Disables Google Chrome's built-in AI tools and integrations, including Gemini, AI search & suggestions, writing assistance, autofill and more. It also removes local AI models. This feature uses policies, which will lock down certain settings. | >= 22621 |
| -DisableCopilot | This will disable and uninstall Microsoft Copilot, Windows' built-in AI assistant. | >= 22621 |
| -DisableDeliveryOptimization | This will prevent your PC from sharing downloaded updates with other PCs on the local network or on the internet. This also prevents your PC from downloading updates from other PCs. |  |
| -DisableDesktopSpotlight | Turns off Windows spotlight for the desktop background, which displays rotating images and may show tips and fun facts. This feature uses policies, which will lock down certain settings. |  |
| -DisableDeviceAutoAppDownload | Stops Windows from silently installing companion apps when you connect certain devices, like monitors or mice, and stops PC manufacturers from automatically installing their own software, like Armoury Crate or Lenovo Vantage. Your devices will still work as expected, and apps that are already installed are not removed. Some older devices may need their software installed manually, and anti-theft software built into some laptops will no longer work. |  |
| -DisableDriverUpdates | Prevents Windows from automatically downloading and installing driver updates via regular Windows quality updates. Windows can still automatically install drivers for new devices. Drivers included in security, critical, or feature updates may still be installed. |  |
| -DisableDVR | This will disable the Xbox game/screen recording features included with the Game Bar app. This feature uses policies, which will lock down certain settings. |  |
| -DisableEdgeAds | This will turn off various distractions from Microsoft Edge such as ads, suggestions and the MSN news feed. This feature uses policies, which will lock down certain settings. |  |
| -DisableEdgeAI | This will turn off AI features in Microsoft Edge, such as the AI-powered sidebar and Copilot features. This feature uses policies, which will lock down certain settings. | >= 22621 |
| -DisableFastStartup | Fast Start-up helps your PC start faster after shutdown by saving a system image to disk. Disabling Fast Start-up can help with certain issues, but may result in slightly longer boot times. |  |
| -DisableFindMyDevice | This will turn off the 'Find My Device' feature, which periodically sends your device's location to Microsoft. This feature uses policies, which will lock down certain settings. |  |
| -DisableGameBarIntegration | This will disable the Game Bar integration with games and controllers. This stops annoying ms-gamebar popups when launching games or connecting a controller. |  |
| -DisableLocationServices | This will turn off Windows Location Services and deny apps access to your location. This feature uses policies, which will lock down certain settings. |  |
| -DisableLockscreenTips | This will turn off the lockscreen spotlight option and disable the tips, tricks and fun facts that appear on the lock screen. |  |
| -DisableModernStandbyNetworking | By default, devices that support Modern Standby maintain network connectivity while in sleep mode. Disabling network connectivity during Modern Standby can help save battery life. | >= 22000 |
| -DisableMouseAcceleration | This will disable mouse acceleration which is enabled by default in Windows. This makes mouse movement more consistent and predictable. |  |
| -DisableNotepadAI | This will turn off AI features in Notepad, such as the AI-powered writing suggestions. This feature uses policies, which will lock down certain settings. | >= 22621 |
| -DisableNotifications | Disables native Windows system and app notifications, this includes notifications from apps like Discord, WhatsApp, Teams, and Slack. |  |
| -DisablePaintAI | This will turn off AI features in Paint, such as the AI-powered image generation and editing tools. This feature uses policies, which will lock down certain settings. | >= 22621 |
| -DisableRecall | This will disable Windows Recall, an AI-powered feature that provides quick access to recently used files, apps and activities. This feature uses policies, which will lock down certain settings. | >= 22621 |
| -DisableSettings365Ads | This will turn off the Microsoft 365 Copilot ads that appear in the Settings Home page. | >= 22000 |
| -DisableSettingsHome | Removes the 'Home' page from the Settings app. | >= 22000 |
| -DisableSnapAssist | This will turn off app suggestions when you snap windows to the sides or corners of the screen. | >= 22000 |
| -DisableSnapLayouts | This will turn off the snap layout flyout that appears when you hover over the maximize button or drag windows to the top of the screen. | >= 22000 |
| -DisableStartAllApps | This will hide the 'All Apps' section in the start menu, which shows all installed apps. WARNING: Hiding this section may make it harder to find installed apps on your system. This feature uses policies, which will lock down certain settings. | >= 26200 |
| -DisableStartPhoneLink | This will remove the Phone Link integration in the start menu when you have a mobile device linked to your PC. | >= 22621 |
| -DisableStartRecommended | This will hide the recommended section in the start menu, which shows recently added apps, recently opened files and app recommendations. This feature uses policies, which will lock down certain settings. | >= 22621 |
| -DisableStartupDelay | Disables the delay before Windows runs startup apps after you sign in, allowing them to start sooner. This can make Windows less responsive after sign-in on less powerful or older devices. |  |
| -DisableStartWebView2 | Reduces memory usage by preventing Windows search from using WebView2. This setting applies to all users. | >= 22000 |
| -DisableStickyKeys | This will prevent the Sticky Keys dialog from appearing when you press the Shift key 5 times in a row. | >= 26100 |
| -DisableStorageSense | This will disable Storage Sense, which automatically frees up disk space by deleting temporary files, emptying the recycle bin and cleaning up files in the Downloads folder. | >= 22000 |
| -DisableStoreSearchSuggestions | This will disable the Microsoft Store app suggestions in Windows search. | >= 22621 |
| -DisableSuggestions | This setting removes many annoying distractions from Windows. This includes things like notifications, reminders, ads and other interruptions. It also prevents automated installation of suggested apps. |  |
| -DisableTelemetry | This setting disables telemetry, diagnostic data collection, activity history, app-launch tracking, targeted ads and more. It limits the data that is sent to Microsoft about your device and usage. If you are a Windows Insider, updates may be blocked until optional diagnostic data collection is turned back on. |  |
| -DisableTransparency | This will disable transparency effects on Windows and interfaces. Which can help improve performance on older hardware. |  |
| -DisableUpdateASAP | This will prevent your PC from being among the first to receive new non-security updates. Your PC will still receive these updates eventually. |  |
| -DisableWidgets | This will disable the widgets features in Windows, including the widgets button on the taskbar and the widgets that can appear on the lock screen. |  |
| -DisableWindowSnapping | This will turn off the ability to snap windows to the sides or corners of the screen. |  |
| -EnableDarkMode | This will set the app and system theme to dark mode. |  |
| -EnableDesktopSpotlight | Restores the Windows spotlight desktop background and the 'Learn about this picture' shortcut. |  |
| -EnableEndTask | When enabled, adds an 'End Task' option to the right-click context menu for apps in the taskbar, allowing you to quickly force close apps. | >= 22631 |
| -EnableLastActiveClick | When enabled, clicking on an app in the taskbar will switch to the last active window of that app, instead of only showing the thumbnail preview. | >= 22000 |
| -EnableWindowsSandbox | Windows Sandbox is a lightweight desktop environment for safely running applications in isolation. Software installed inside the Windows Sandbox environment remains 'sandboxed' and runs separately from the host machine. Only supported on Windows 11 Pro, Workstation, Enterprise, and Education editions. | >= 22483 |
| -EnableWindowsSubsystemForLinux | Windows Subsystem for Linux allows you to run a Linux environment directly on Windows without the need for a virtual machine. | >= 22000 |
| -ExplorerToDownloads | Change the default location that File Explorer opens to 'Downloads' |  |
| -ExplorerToHome | Change the default location that File Explorer opens to 'Home' |  |
| -ExplorerToOneDrive | Change the default location that File Explorer opens to 'OneDrive' |  |
| -ExplorerToThisPC | Change the default location that File Explorer opens to 'This PC' |  |
| -Hide3dObjects | Hides the '3D objects' folder from the File Explorer navigation pane. | <= 21999 |
| -HideChat | This will disable the Chat (meet now) icon on the taskbar. | <= 22621 |
| -HideDesktopSpotlightIcon | Hides the 'Learn about this picture' desktop shortcut while keeping Windows spotlight wallpaper rotation enabled. It does not disable Windows spotlight. |  |
| -HideDriveLetters | This setting will hide all drive letters from the File Explorer navigation pane and 'This PC'. |  |
| -HideDupliDrive | By default, Windows shows removable drives both under 'This PC' and in the navigation pane with its own entry. Enable this setting to only show removable drives under 'This PC'. |  |
| -HideGallery | Hides the 'Gallery' section from the File Explorer navigation pane. | >= 22000 |
| -HideGiveAccessTo | Hides the 'Give access to' option from the File Explorer context menu. | <= 21999 |
| -HideHome | Hides the 'Home' section from the File Explorer navigation pane. Warning: This may prevent Quick access links from updating until you restart your PC or Windows Explorer. | >= 22000 |
| -HideIncludeInLibrary | Hides the 'Include in library' option from the File Explorer context menu. | <= 21999 |
| -HideMusic | Hides the 'Music' folder from the File Explorer navigation pane. | <= 21999 |
| -HideOnedrive | Hides the 'OneDrive' section from the File Explorer navigation pane. |  |
| -HideSearchTb | Hide search icon from the taskbar | >= 22000 |
| -HideShare | Hides the 'Share' option from the File Explorer context menu. | <= 21999 |
| -HideTabsInAltTab | Hide tabs from apps when snapping or pressing Alt+Tab | >= 22000 |
| -HideTaskview | This will disable the 'Task view' button on the taskbar, which allows you to see all your open windows and virtual desktops. | >= 22000 |
| -MMTaskbarModeActive | Show app icons only on taskbar where the window is open | >= 22000 |
| -MMTaskbarModeAll | Show app icons on all taskbars | >= 22000 |
| -MMTaskbarModeMainActive | Show app icons on main taskbar and on taskbar where the window is open | >= 22000 |
| -PreventUpdateAutoReboot | This will prevent your PC from automatically restarting after updates while any user is signed in. |  |
| -ReplaceStart `<PATH>` | Replace the start menu layout for this user only with the provided template file. See [replacing pinned apps in Start](https://github.com/Raphire/Win11Debloat/wiki/Advanced-Features#replacing-pinned-apps-layout-in-start) for template instructions. | >= 22621 |
| -ReplaceStartAllUsers `<PATH>` | Replace the start menu layout for all existing and new users with the provided template file. See [replacing pinned apps in Start](https://github.com/Raphire/Win11Debloat/wiki/Advanced-Features#replacing-pinned-apps-layout-in-start) for template instructions. | >= 22621 |
| -RevertContextMenu | This will restore the classic Windows 10 style context menu, which is normally hidden behind the 'Show more options' entry in the new Windows 11 context menu. | >= 22000 |
| -Show20TabsInAltTab | Show 20 tabs from apps when snapping or pressing Alt+Tab | >= 22000 |
| -Show3TabsInAltTab | Show 3 tabs from apps when snapping or pressing Alt+Tab | >= 22000 |
| -Show5TabsInAltTab | Show 5 tabs from apps when snapping or pressing Alt+Tab | >= 22000 |
| -ShowDriveLettersFirst | This setting will show drive letters before the drive label in File Explorer. |  |
| -ShowDriveLettersLast | This setting will show drive letters after the drive label in File Explorer (Default Windows behavior). |  |
| -ShowHiddenFolders | By default, Windows hides certain files, folders and drives to prevent accidental modification or deletion. Turn this on to show all files in File Explorer. |  |
| -ShowKnownFileExt | This will show file extensions for known file types. By default, Windows hides file extensions for known file types which can lead to confusion and security risks. |  |
| -ShowNetworkDriveLettersFirst | This setting will show only network drive letters before the drive label in File Explorer. |  |
| -ShowSearchBoxTb | Show search box on the taskbar | >= 22000 |
| -ShowSearchIconTb | Show search icon on the taskbar | >= 22000 |
| -ShowSearchLabelTb | Show search icon with label on the taskbar | >= 22000 |
| -StartAllAppsCategory | This will set the All Apps section in the start menu to show apps grouped by category. | >= 26200 |
| -StartAllAppsGrid | This will set the All Apps section in the start menu to show apps in an alphabetical grid layout. | >= 26200 |
| -StartAllAppsList | This will set the All Apps section in the start menu to show apps in an alphabetical list layout. | >= 26200 |
| -TaskbarAlignLeft | By default, Windows 11 has the taskbar buttons centered. Enabling this setting will move the taskbar buttons to the left, similar to previous versions of Windows. | >= 22000 |
