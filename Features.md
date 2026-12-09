## App Removal

Win11Debloat can remove a wide variety of applications from your PC. You can find more information about app removal [here](https://github.com/Raphire/Win11Debloat/wiki/App-Removal).

## Privacy & Suggested Content

### Disable telemetry, tracking & targeted ads

This setting disables telemetry, diagnostic data collection, activity history, app-launch tracking, targeted ads and more. It limits the data that is sent to Microsoft about your device and usage. If you are a Windows Insider, updates may be blocked until optional diagnostic data collection is turned back on.

Parameter:
`-DisableTelemetry`

Registry files:

- **Apply:** [Disable_Telemetry.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Disable_Telemetry.reg)
- **Undo:** [Enable_Telemetry.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Undo/Enable_Telemetry.reg)


### Disable tips, tricks & suggested content throughout Windows

This setting removes many annoying distractions from Windows. This includes things like notifications, reminders, ads and other interruptions. It also prevents automated installation of suggested apps.

Parameter:
`-DisableSuggestions`

Registry files:

- **Apply:** [Disable_Windows_Suggestions.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Disable_Windows_Suggestions.reg)
- **Undo:** [Enable_Windows_Suggestions.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Undo/Enable_Windows_Suggestions.reg)


### Disable Windows location services & app location access

This will turn off Windows Location Services and deny apps access to your location. This feature uses policies, which will lock down certain settings.

Parameter:
`-DisableLocationServices`

Registry files:

- **Apply:** [Disable_Location_Services.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Disable_Location_Services.reg)
- **Undo:** [Enable_Location_Services.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Undo/Enable_Location_Services.reg)


### Disable Find My Device location tracking

This will turn off the 'Find My Device' feature, which periodically sends your device's location to Microsoft. This feature uses policies, which will lock down certain settings.

Parameter:
`-DisableFindMyDevice`

Registry files:

- **Apply:** [Disable_Find_My_Device.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Disable_Find_My_Device.reg)
- **Undo:** [Enable_Find_My_Device.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Undo/Enable_Find_My_Device.reg)


### Disable tips & tricks on the lock screen

This will turn off the lockscreen spotlight option and disable the tips, tricks and fun facts that appear on the lock screen.

Parameter:
`-DisableLockscreenTips`

Registry files:

- **Apply:** [Disable_Lockscreen_Tips.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Disable_Lockscreen_Tips.reg)
- **Undo:** [Enable_Lockscreen_Tips.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Undo/Enable_Lockscreen_Tips.reg)


### Disable ads, suggestions and newsfeed in Edge

This will turn off various distractions from Microsoft Edge such as ads, suggestions and the MSN news feed. This feature uses policies, which will lock down certain settings.

Parameter:
`-DisableEdgeAds`

Registry files:

- **Apply:** [Disable_Edge_Ads_And_Suggestions.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Disable_Edge_Ads_And_Suggestions.reg)
- **Undo:** [Enable_Edge_Ads_And_Suggestions.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Undo/Enable_Edge_Ads_And_Suggestions.reg)


### Hide Microsoft 365 Copilot ads in Settings Home

This will turn off the Microsoft 365 Copilot ads that appear in the Settings Home page.

Parameter:
`-DisableSettings365Ads`

Registry files:

- **Apply:** [Disable_Settings_365_Ads.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Disable_Settings_365_Ads.reg)
- **Undo:** [Enable_Settings_365_Ads.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Undo/Enable_Settings_365_Ads.reg)

*Requires Windows build >= 22000*


## AI

### Disable Microsoft Copilot

This will disable and uninstall Microsoft Copilot, Windows' built-in AI assistant.

Parameter:
`-DisableCopilot`

Registry files:

- **Apply:** [Disable_Copilot.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Disable_Copilot.reg)
- **Undo:** [Enable_Copilot.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Undo/Enable_Copilot.reg)

*Requires Windows build >= 22621*


### Disable Windows Recall

This will disable Windows Recall, an AI-powered feature that provides quick access to recently used files, apps and activities. This feature uses policies, which will lock down certain settings.

Parameter:
`-DisableRecall`

Registry files:

- **Apply:** [Disable_AI_Recall.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Disable_AI_Recall.reg)
- **Undo:** [Enable_AI_Recall.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Undo/Enable_AI_Recall.reg)

*Requires Windows build >= 22621*


### Prevent AI service from starting automatically

This will set the WSAIFabricSvc service to manual startup, preventing the service from starting automatically with Windows.

Parameter:
`-DisableAISvcAutoStart`

Registry files:

- **Apply:** [Disable_AI_Service_Auto_Start.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Disable_AI_Service_Auto_Start.reg)
- **Undo:** [Enable_AI_Service_Auto_Start.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Undo/Enable_AI_Service_Auto_Start.reg)

*Requires Windows build >= 22621*


### Disable AI features in Microsoft Edge

This will turn off AI features in Microsoft Edge, such as the AI-powered sidebar and Copilot features. This feature uses policies, which will lock down certain settings.

Parameter:
`-DisableEdgeAI`

Registry files:

- **Apply:** [Disable_Edge_AI_Features.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Disable_Edge_AI_Features.reg)
- **Undo:** [Enable_Edge_AI_Features.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Undo/Enable_Edge_AI_Features.reg)

*Requires Windows build >= 22621*


### Disable AI features in Google Chrome

Disables Google Chrome's built-in AI tools and integrations, including Gemini, AI search & suggestions, writing assistance, autofill and more. It also removes local AI models. This feature uses policies, which will lock down certain settings.

Parameter:
`-DisableChromeAI`

Registry files:

- **Apply:** [Disable_Chrome_AI_Features.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Disable_Chrome_AI_Features.reg)
- **Undo:** [Enable_Chrome_AI_Features.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Undo/Enable_Chrome_AI_Features.reg)

*Requires Windows build >= 22621*


### Disable AI features in Paint

This will turn off AI features in Paint, such as the AI-powered image generation and editing tools. This feature uses policies, which will lock down certain settings.

Parameter:
`-DisablePaintAI`

Registry files:

- **Apply:** [Disable_Paint_AI_Features.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Disable_Paint_AI_Features.reg)
- **Undo:** [Enable_Paint_AI_Features.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Undo/Enable_Paint_AI_Features.reg)

*Requires Windows build >= 22621*


### Disable AI features in Notepad

This will turn off AI features in Notepad, such as the AI-powered writing suggestions. This feature uses policies, which will lock down certain settings.

Parameter:
`-DisableNotepadAI`

Registry files:

- **Apply:** [Disable_Notepad_AI_Features.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Disable_Notepad_AI_Features.reg)
- **Undo:** [Enable_Notepad_AI_Features.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Undo/Enable_Notepad_AI_Features.reg)

*Requires Windows build >= 22621*


## System

### Disable Windows system and app notifications

Disables native Windows system and app notifications, this includes notifications from apps like Discord, WhatsApp, Teams, and Slack.

Parameter:
`-DisableNotifications`

Registry files:

- **Apply:** [Disable_Notifications.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Disable_Notifications.reg)
- **Undo:** [Enable_Notifications.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Undo/Enable_Notifications.reg)


### Use classic Windows 10 context menu style

This will restore the classic Windows 10 style context menu, which is normally hidden behind the 'Show more options' entry in the new Windows 11 context menu.

Parameter:
`-RevertContextMenu`

Registry files:

- **Apply:** [Disable_Show_More_Options_Context_Menu.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Disable_Show_More_Options_Context_Menu.reg)
- **Undo:** [Enable_W11_Style_Context_Menu.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Undo/Enable_W11_Style_Context_Menu.reg)

*Requires Windows build >= 22000*


### Disable Enhance Pointer Precision (mouse acceleration)

This will disable mouse acceleration which is enabled by default in Windows. This makes mouse movement more consistent and predictable.

Parameter:
`-DisableMouseAcceleration`

Registry files:

- **Apply:** [Disable_Enhance_Pointer_Precision.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Disable_Enhance_Pointer_Precision.reg)
- **Undo:** [Enable_Enhance_Pointer_Precision.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Undo/Enable_Enhance_Pointer_Precision.reg)


### Disable Sticky Keys keyboard shortcut (5x shift)

This will prevent the Sticky Keys dialog from appearing when you press the Shift key 5 times in a row.

Parameter:
`-DisableStickyKeys`

Registry files:

- **Apply:** [Disable_Sticky_Keys_Shortcut.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Disable_Sticky_Keys_Shortcut.reg)
- **Undo:** [Enable_Sticky_Keys_Shortcut.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Undo/Enable_Sticky_Keys_Shortcut.reg)

*Requires Windows build >= 26100*


### Disable Storage Sense automatic disk cleanup

This will disable Storage Sense, which automatically frees up disk space by deleting temporary files, emptying the recycle bin and cleaning up files in the Downloads folder.

Parameter:
`-DisableStorageSense`

Registry files:

- **Apply:** [Disable_Storage_Sense.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Disable_Storage_Sense.reg)
- **Undo:** [Enable_Storage_Sense.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Undo/Enable_Storage_Sense.reg)

*Requires Windows build >= 22000*


### Disable delayed launch of startup apps

Disables the delay before Windows runs startup apps after you sign in, allowing them to start sooner. This can make Windows less responsive after sign-in on less powerful or older devices.

Parameter:
`-DisableStartupDelay`

Registry files:

- **Apply:** [Disable_Startup_Delay.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Disable_Startup_Delay.reg)
- **Undo:** [Enable_Startup_Delay.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Undo/Enable_Startup_Delay.reg)


### Disable fast start-up

Fast Start-up helps your PC start faster after shutdown by saving a system image to disk. Disabling Fast Start-up can help with certain issues, but may result in slightly longer boot times.

Parameter:
`-DisableFastStartup`

Registry files:

- **Apply:** [Disable_Fast_Startup.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Disable_Fast_Startup.reg)
- **Undo:** [Enable_Fast_Startup.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Undo/Enable_Fast_Startup.reg)


### Disable BitLocker automatic device encryption

For devices that support it, Windows 11 automatically enables BitLocker device encryption. Disabling this will turn off automatic encryption of the device, but you can still manually enable BitLocker encryption if desired. Drives that are already encrypted with BitLocker will remain encrypted when this setting is applied.

Parameter:
`-DisableBitlockerAutoEncryption`

Registry files:

- **Apply:** [Disable_Bitlocker_Auto_Encryption.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Disable_Bitlocker_Auto_Encryption.reg)
- **Undo:** [Enable_Bitlocker_Auto_Encryption.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Undo/Enable_Bitlocker_Auto_Encryption.reg)

*Requires Windows build >= 22000*


### Disable Modern Standby network connectivity

By default, devices that support Modern Standby maintain network connectivity while in sleep mode. Disabling network connectivity during Modern Standby can help save battery life.

Parameter:
`-DisableModernStandbyNetworking`

Registry files:

- **Apply:** [Disable_Modern_Standby_Networking.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Disable_Modern_Standby_Networking.reg)
- **Undo:** [Enable_Modern_Standby_Networking.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Undo/Enable_Modern_Standby_Networking.reg)

*Requires Windows build >= 22000*


## Windows Update

### Prevent getting updates as soon as they're available

This will prevent your PC from being among the first to receive new non-security updates. Your PC will still receive these updates eventually.

Parameter:
`-DisableUpdateASAP`

Registry files:

- **Apply:** [Disable_Update_ASAP.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Disable_Update_ASAP.reg)
- **Undo:** [Enable_Update_ASAP.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Undo/Enable_Update_ASAP.reg)


### Prevent automatic restarts after updates while signed in

This will prevent your PC from automatically restarting after updates while any user is signed in.

Parameter:
`-PreventUpdateAutoReboot`

Registry files:

- **Apply:** [Prevent_Auto_Reboot.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Prevent_Auto_Reboot.reg)
- **Undo:** [Allow_Auto_Reboot.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Undo/Allow_Auto_Reboot.reg)


### Disable driver updates through Windows Update

Prevents Windows from automatically downloading and installing driver updates via regular Windows quality updates. Windows can still automatically install drivers for new devices. Drivers included in security, critical, or feature updates may still be installed.

Parameter:
`-DisableDriverUpdates`

Registry files:

- **Apply:** [Disable_Driver_Updates.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Disable_Driver_Updates.reg)
- **Undo:** [Enable_Driver_Updates.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Undo/Enable_Driver_Updates.reg)


### Disable sharing downloaded updates with other PCs

This will prevent your PC from sharing downloaded updates with other PCs on the local network or on the internet. This also prevents your PC from downloading updates from other PCs.

Parameter:
`-DisableDeliveryOptimization`

Registry files:

- **Apply:** [Disable_Delivery_Optimization.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Disable_Delivery_Optimization.reg)
- **Undo:** [Enable_Delivery_Optimization.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Undo/Enable_Delivery_Optimization.reg)


### Prevent automatic installation of device & manufacturer apps

Stops Windows from silently installing companion apps when you connect certain devices, like monitors or mice, and stops PC manufacturers from automatically installing their own software, like Armoury Crate or Lenovo Vantage. Your devices will still work as expected, and apps that are already installed are not removed. Some older devices may need their software installed manually, and anti-theft software built into some laptops will no longer work.

Parameter:
`-DisableDeviceAutoAppDownload`

Registry files:

- **Apply:** [Disable_Device_Auto_App_Download.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Disable_Device_Auto_App_Download.reg)
- **Undo:** [Enable_Device_Auto_App_Download.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Undo/Enable_Device_Auto_App_Download.reg)


## Appearance

### Enable dark theme for system and apps

This will set the app and system theme to dark mode.

Parameter:
`-EnableDarkMode`

Registry files:

- **Apply:** [Enable_Dark_Mode.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Enable_Dark_Mode.reg)
- **Undo:** [Enable_Light_Mode.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Undo/Enable_Light_Mode.reg)


### Disable transparency effects

This will disable transparency effects on Windows and interfaces. Which can help improve performance on older hardware.

Parameter:
`-DisableTransparency`

Registry files:

- **Apply:** [Disable_Transparency.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Disable_Transparency.reg)
- **Undo:** [Enable_Transparency.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Undo/Enable_Transparency.reg)


### Disable animations and visual effects

This will disable animations and some visual effects in Windows, which can make the interface feel snappier, especially on older hardware.

Parameter:
`-DisableAnimations`

Registry files:

- **Apply:** [Disable_Animations.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Disable_Animations.reg)
- **Undo:** [Enable_Animations.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Undo/Enable_Animations.reg)


### Windows spotlight on the desktop

This setting controls the Windows spotlight desktop background option. Keep the rotating wallpaper with or without the 'Learn about this picture' shortcut, or disable Windows spotlight entirely.

Parameters:
`-EnableDesktopSpotlight` `-HideDesktopSpotlightIcon` `-DisableDesktopSpotlight`

Registry files:

- **Show 'Learn about this picture' shortcut (Default)**: [Enable_Desktop_Spotlight.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Enable_Desktop_Spotlight.reg)
- **Hide 'Learn about this picture' shortcut**: [Hide_Desktop_Spotlight_Icon.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Hide_Desktop_Spotlight_Icon.reg)
- **Disable Windows spotlight desktop background**: [Disable_Desktop_Spotlight.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Disable_Desktop_Spotlight.reg)

## Start Menu & Search

### Remove pinned apps from the start menu

This setting allows you to quickly remove all pinned apps from the start menu.

Parameters:
`-ClearStart` `-ClearStartAllUsers`

Registry files:

- **Remove for the selected user** *(Requires Windows build >= 22621)*
- **Remove for all users** *(Requires Windows build >= 22621)*

### Start menu 'All Apps' view

This setting allows you to change the layout of the 'All Apps' section in the start menu, or hide it entirely. Hiding this section may make it harder to find installed apps on your system. This feature uses policies, which will lock down certain settings.

Parameters:
`-DisableStartAllApps` `-StartAllAppsCategory` `-StartAllAppsGrid` `-StartAllAppsList`

Registry files:

- **Hide**: [Disable_Start_All_Apps.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Disable_Start_All_Apps.reg) *(Requires Windows build >= 26200)*
- **Category (Default)**: [Start_AllApps_Category.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Start_AllApps_Category.reg) *(Requires Windows build >= 26200)*
- **Grid**: [Start_AllApps_Grid.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Start_AllApps_Grid.reg) *(Requires Windows build >= 26200)*
- **List**: [Start_AllApps_List.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Start_AllApps_List.reg) *(Requires Windows build >= 26200)*

### Hide recommended section in the start menu

This will hide the recommended section in the start menu, which shows recently added apps, recently opened files and app recommendations. This feature uses policies, which will lock down certain settings.

Parameter:
`-DisableStartRecommended`

Registry files:

- **Apply:** [Disable_Start_Recommended.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Disable_Start_Recommended.reg)
- **Undo:** [Enable_Start_Recommended.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Undo/Enable_Start_Recommended.reg)

*Requires Windows build >= 22621*


### Disable Phone Link integration in the start menu

This will remove the Phone Link integration in the start menu when you have a mobile device linked to your PC.

Parameter:
`-DisableStartPhoneLink`

Registry files:

- **Apply:** [Disable_Phone_Link_In_Start.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Disable_Phone_Link_In_Start.reg)
- **Undo:** [Enable_Phone_Link_In_Start.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Undo/Enable_Phone_Link_In_Start.reg)

*Requires Windows build >= 22621*


### Disable Bing web search & Copilot integration in search

This will turn off Bing web search results and Copilot integration in the Windows search experience. This feature uses policies, which will lock down certain settings.

Parameter:
`-DisableBing`

Registry files:

- **Apply:** [Disable_Bing_Cortana_In_Search.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Disable_Bing_Cortana_In_Search.reg)
- **Undo:** [Enable_Bing_Cortana_In_Search.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Undo/Enable_Bing_Cortana_In_Search.reg)


### Disable Microsoft Store app suggestions in search

This will disable the Microsoft Store app suggestions in Windows search.

Parameter:
`-DisableStoreSearchSuggestions`


*Requires Windows build >= 22621*


### Optimize Windows search memory usage by disabling WebView2

Reduces memory usage by preventing Windows search from using WebView2. This setting applies to all users.

Parameter:
`-DisableStartWebView2`

Registry files:

- **Apply:** [Disable_Start_WebView2.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Disable_Start_WebView2.reg)
- **Undo:** [Enable_Start_WebView2.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Undo/Enable_Start_WebView2.reg)

*Requires Windows build >= 22000*


## Taskbar

### Align taskbar to the left

By default, Windows 11 has the taskbar buttons centered. Enabling this setting will move the taskbar buttons to the left, similar to previous versions of Windows.

Parameter:
`-TaskbarAlignLeft`

Registry files:

- **Apply:** [Align_Taskbar_Left.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Align_Taskbar_Left.reg)
- **Undo:** [Align_Taskbar_Center.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Undo/Align_Taskbar_Center.reg)

*Requires Windows build >= 22000*


### Taskbar search style

This setting allows you to customize the appearance of the search box on the taskbar.

Parameters:
`-ShowSearchBoxTb` `-ShowSearchLabelTb` `-ShowSearchIconTb` `-HideSearchTb`

Registry files:

- **Show search box (Default)**: [Show_Search_Box.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Show_Search_Box.reg) *(Requires Windows build >= 22000)*
- **Show search icon and label**: [Show_Search_Icon_And_Label.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Show_Search_Icon_And_Label.reg) *(Requires Windows build >= 22000)*
- **Show search icon only**: [Show_Search_Icon.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Show_Search_Icon.reg) *(Requires Windows build >= 22000)*
- **Hide**: [Hide_Search_Taskbar.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Hide_Search_Taskbar.reg) *(Requires Windows build >= 22000)*

### Hide 'Task view' button on the taskbar

This will disable the 'Task view' button on the taskbar, which allows you to see all your open windows and virtual desktops.

Parameter:
`-HideTaskview`

Registry files:

- **Apply:** [Hide_Taskview_Taskbar.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Hide_Taskview_Taskbar.reg)
- **Undo:** [Show_Taskview_Taskbar.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Undo/Show_Taskview_Taskbar.reg)

*Requires Windows build >= 22000*


### Disable widgets on the taskbar & lock screen

This will disable the widgets features in Windows, including the widgets button on the taskbar and the widgets that can appear on the lock screen.

Parameter:
`-DisableWidgets`



### Hide Chat (meet now) icon on the taskbar

This will disable the Chat (meet now) icon on the taskbar.

Parameter:
`-HideChat`

Registry files:

- **Apply:** [Disable_Chat_Taskbar.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Disable_Chat_Taskbar.reg)
- **Undo:** [Enable_Chat_Taskbar.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Undo/Enable_Chat_Taskbar.reg)

*Requires Windows build <= 22621*


### Show 'End Task' option in taskbar context menu

When enabled, adds an 'End Task' option to the right-click context menu for apps in the taskbar, allowing you to quickly force close apps.

Parameter:
`-EnableEndTask`

Registry files:

- **Apply:** [Enable_End_Task.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Enable_End_Task.reg)
- **Undo:** [Disable_End_Task.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Undo/Disable_End_Task.reg)

*Requires Windows build >= 22631*


### Enable 'Last Active Click' behavior for taskbar apps

When enabled, clicking on an app in the taskbar will switch to the last active window of that app, instead of only showing the thumbnail preview.

Parameter:
`-EnableLastActiveClick`

Registry files:

- **Apply:** [Enable_Last_Active_Click.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Enable_Last_Active_Click.reg)
- **Undo:** [Disable_Last_Active_Click.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Undo/Disable_Last_Active_Click.reg)

*Requires Windows build >= 22000*


### Show taskbar apps on

This setting allows you to choose where taskbar app buttons are shown when using multiple monitors.

Parameters:
`-MMTaskbarModeAll` `-MMTaskbarModeMainActive` `-MMTaskbarModeActive`

Registry files:

- **All taskbars (Default)**: [MMTaskbarMode_All.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/MMTaskbarMode_All.reg) *(Requires Windows build >= 22000)*
- **Main taskbar and taskbar where window is open**: [MMTaskbarMode_Main_Active.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/MMTaskbarMode_Main_Active.reg) *(Requires Windows build >= 22000)*
- **Taskbar where window is open**: [MMTaskbarMode_Active.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/MMTaskbarMode_Active.reg) *(Requires Windows build >= 22000)*

### Combine taskbar buttons on the main display

This setting allows you to choose how taskbar buttons are combined on the main display.

Parameters:
`-CombineTaskbarAlways` `-CombineTaskbarWhenFull` `-CombineTaskbarNever`

Registry files:

- **Always (Default)**: [Combine_Taskbar_Always.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Combine_Taskbar_Always.reg) *(Requires Windows build >= 22000)*
- **When taskbar is full**: [Combine_Taskbar_When_Full.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Combine_Taskbar_When_Full.reg) *(Requires Windows build >= 22000)*
- **Never**: [Combine_Taskbar_Never.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Combine_Taskbar_Never.reg) *(Requires Windows build >= 22000)*

### Combine taskbar buttons on secondary displays

This setting allows you to choose how taskbar buttons are combined on secondary displays.

Parameters:
`-CombineMMTaskbarAlways` `-CombineMMTaskbarWhenFull` `-CombineMMTaskbarNever`

Registry files:

- **Always (Default)**: [Combine_MMTaskbar_Always.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Combine_MMTaskbar_Always.reg) *(Requires Windows build >= 22000)*
- **When taskbar is full**: [Combine_MMTaskbar_When_Full.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Combine_MMTaskbar_When_Full.reg) *(Requires Windows build >= 22000)*
- **Never**: [Combine_MMTaskbar_Never.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Combine_MMTaskbar_Never.reg) *(Requires Windows build >= 22000)*

## File Explorer

### Open File Explorer to

This setting allows you to choose the default location that File Explorer opens to.

Parameters:
`-ExplorerToHome` `-ExplorerToThisPC` `-ExplorerToDownloads` `-ExplorerToOneDrive`

Registry files:

- **Home (Default)**: [Launch_File_Explorer_To_Home.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Launch_File_Explorer_To_Home.reg)
- **This PC**: [Launch_File_Explorer_To_This_PC.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Launch_File_Explorer_To_This_PC.reg)
- **Downloads**: [Launch_File_Explorer_To_Downloads.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Launch_File_Explorer_To_Downloads.reg)
- **OneDrive**: [Launch_File_Explorer_To_OneDrive.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Launch_File_Explorer_To_OneDrive.reg)

### Show file extensions for known file types

This will show file extensions for known file types. By default, Windows hides file extensions for known file types which can lead to confusion and security risks.

Parameter:
`-ShowKnownFileExt`

Registry files:

- **Apply:** [Show_Extensions_For_Known_File_Types.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Show_Extensions_For_Known_File_Types.reg)
- **Undo:** [Hide_Extensions_For_Known_File_Types.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Undo/Hide_Extensions_For_Known_File_Types.reg)


### Show hidden files, folders and drives

By default, Windows hides certain files, folders and drives to prevent accidental modification or deletion. Turn this on to show all files in File Explorer.

Parameter:
`-ShowHiddenFolders`

Registry files:

- **Apply:** [Show_Hidden_Folders.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Show_Hidden_Folders.reg)
- **Undo:** [Hide_Hidden_Folders.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Undo/Hide_Hidden_Folders.reg)


### Hide duplicate removable drive entries

By default, Windows shows removable drives both under 'This PC' and in the navigation pane with its own entry. Enable this setting to only show removable drives under 'This PC'.

Parameter:
`-HideDupliDrive`

Registry files:

- **Apply:** [Hide_duplicate_removable_drives_from_navigation_pane_of_File_Explorer.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Hide_duplicate_removable_drives_from_navigation_pane_of_File_Explorer.reg)
- **Undo:** [Show_duplicate_removable_drives_in_navigation_pane_of_File_Explorer.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Undo/Show_duplicate_removable_drives_in_navigation_pane_of_File_Explorer.reg)


### Hide 'Home' from navigation pane

Hides the 'Home' section from the File Explorer navigation pane. Warning: This may prevent Quick access links from updating until you restart your PC or Windows Explorer.

Parameter:
`-HideHome`

Registry files:

- **Apply:** [Hide_Home_from_Explorer.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Hide_Home_from_Explorer.reg)
- **Undo:** [Show_Home_in_Explorer.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Undo/Show_Home_in_Explorer.reg)

*Requires Windows build >= 22000*


### Hide 'Gallery' from navigation pane

Hides the 'Gallery' section from the File Explorer navigation pane.

Parameter:
`-HideGallery`

Registry files:

- **Apply:** [Hide_Gallery_from_Explorer.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Hide_Gallery_from_Explorer.reg)
- **Undo:** [Show_Gallery_in_Explorer.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Undo/Show_Gallery_in_Explorer.reg)

*Requires Windows build >= 22000*


### Hide 'OneDrive' from navigation pane

Hides the 'OneDrive' section from the File Explorer navigation pane.

Parameter:
`-HideOnedrive`

Registry files:

- **Apply:** [Hide_Onedrive_Folder.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Hide_Onedrive_Folder.reg)
- **Undo:** [Show_Onedrive_Folder.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Undo/Show_Onedrive_Folder.reg)


### Hide '3D objects' folder under 'This PC'

Hides the '3D objects' folder from the File Explorer navigation pane.

Parameter:
`-Hide3dObjects`

Registry files:

- **Apply:** [Hide_3D_Objects_Folder.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Hide_3D_Objects_Folder.reg)
- **Undo:** [Show_3D_Objects_Folder.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Undo/Show_3D_Objects_Folder.reg)

*Requires Windows build <= 21999*


### Hide 'Music' folder under 'This PC'

Hides the 'Music' folder from the File Explorer navigation pane.

Parameter:
`-HideMusic`

Registry files:

- **Apply:** [Hide_Music_Folder.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Hide_Music_Folder.reg)
- **Undo:** [Show_Music_Folder.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Undo/Show_Music_Folder.reg)

*Requires Windows build <= 21999*


### Add common folders back to 'This PC' page

This setting will add common folders like Desktop, Documents, Downloads, Music, Pictures and Videos back to the 'This PC' page in File Explorer.

Parameter:
`-AddFoldersToThisPC`

Registry files:

- **Apply:** [Add_All_Folders_Under_This_PC.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Add_All_Folders_Under_This_PC.reg)
- **Undo:** [Remove_All_Folders_Under_This_PC.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Undo/Remove_All_Folders_Under_This_PC.reg)

*Requires Windows build >= 22000*


### Hide 'Include in library' option in the context menu

Hides the 'Include in library' option from the File Explorer context menu.

Parameter:
`-HideIncludeInLibrary`

Registry files:

- **Apply:** [Disable_Include_in_library_from_context_menu.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Disable_Include_in_library_from_context_menu.reg)
- **Undo:** [Enable_Include_in_library_in_context_menu.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Undo/Enable_Include_in_library_in_context_menu.reg)

*Requires Windows build <= 21999*


### Hide 'Give access to' option in the context menu

Hides the 'Give access to' option from the File Explorer context menu.

Parameter:
`-HideGiveAccessTo`

Registry files:

- **Apply:** [Disable_Give_access_to_context_menu.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Disable_Give_access_to_context_menu.reg)
- **Undo:** [Enable_Give_access_to_context_menu.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Undo/Enable_Give_access_to_context_menu.reg)

*Requires Windows build <= 21999*


### Hide 'Share' option in the context menu

Hides the 'Share' option from the File Explorer context menu.

Parameter:
`-HideShare`

Registry files:

- **Apply:** [Disable_Share_from_context_menu.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Disable_Share_from_context_menu.reg)
- **Undo:** [Enable_Share_in_context_menu.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Undo/Enable_Share_in_context_menu.reg)

*Requires Windows build <= 21999*


### Drive letter position

This setting allows you to choose where drive letters are shown in File Explorer.

Parameters:
`-ShowDriveLettersLast` `-ShowDriveLettersFirst` `-ShowNetworkDriveLettersFirst` `-HideDriveLetters`

Registry files:

- **Show drive letters after drive label (Default)**: [Show_Drive_Letters_Last.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Show_Drive_Letters_Last.reg)
- **Show drive letters before drive label**: [Show_Drive_Letters_First.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Show_Drive_Letters_First.reg)
- **Show network drive letters before drive label**: [Show_Network_Drive_Letters_First.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Show_Network_Drive_Letters_First.reg)
- **Hide all drive letters**: [Hide_Drive_Letters.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Hide_Drive_Letters.reg)

## Multi-tasking

### Disable window snapping

This will turn off the ability to snap windows to the sides or corners of the screen.

Parameter:
`-DisableWindowSnapping`

Registry files:

- **Apply:** [Disable_Window_Snapping.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Disable_Window_Snapping.reg)
- **Undo:** [Enable_Window_Snapping.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Undo/Enable_Window_Snapping.reg)


### Disable showing app suggestions when snapping windows

This will turn off app suggestions when you snap windows to the sides or corners of the screen.

Parameter:
`-DisableSnapAssist`

Registry files:

- **Apply:** [Disable_Snap_Assist.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Disable_Snap_Assist.reg)
- **Undo:** [Enable_Snap_Assist.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Undo/Enable_Snap_Assist.reg)

*Requires Windows build >= 22000*


### Hide snap layout flyout at top of screen and on maximize button

This will turn off the snap layout flyout that appears when you hover over the maximize button or drag windows to the top of the screen.

Parameter:
`-DisableSnapLayouts`

Registry files:

- **Apply:** [Disable_Snap_Layouts.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Disable_Snap_Layouts.reg)
- **Undo:** [Enable_Snap_Layouts.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Undo/Enable_Snap_Layouts.reg)

*Requires Windows build >= 22000*


### Show tabs from apps when snapping or pressing Alt+Tab

This setting allows you to choose whether to show tabs from apps (such as Edge browser tabs) when snapping windows or pressing Alt+Tab.

Parameters:
`-HideTabsInAltTab` `-Show3TabsInAltTab` `-Show5TabsInAltTab` `-Show20TabsInAltTab`

Registry files:

- **Don't show tabs**: [Hide_Tabs_In_Alt_Tab.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Hide_Tabs_In_Alt_Tab.reg) *(Requires Windows build >= 22000)*
- **Show 3 most recent tabs (Default)**: [Show_3_Tabs_In_Alt_Tab.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Show_3_Tabs_In_Alt_Tab.reg) *(Requires Windows build >= 22000)*
- **Show 5 most recent tabs**: [Show_5_Tabs_In_Alt_Tab.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Show_5_Tabs_In_Alt_Tab.reg) *(Requires Windows build >= 22000)*
- **Show 20 most recent tabs**: [Show_20_Tabs_In_Alt_Tab.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Show_20_Tabs_In_Alt_Tab.reg) *(Requires Windows build >= 22000)*

## Gaming

### Disable Xbox game/screen recording

This will disable the Xbox game/screen recording features included with the Game Bar app. This feature uses policies, which will lock down certain settings.

Parameter:
`-DisableDVR`

Registry files:

- **Apply:** [Disable_DVR.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Disable_DVR.reg)
- **Undo:** [Enable_DVR.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Undo/Enable_DVR.reg)


### Disable Game Bar integration

This will disable the Game Bar integration with games and controllers. This stops annoying ms-gamebar popups when launching games or connecting a controller.

Parameter:
`-DisableGameBarIntegration`

Registry files:

- **Apply:** [Disable_Game_Bar_Integration.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Disable_Game_Bar_Integration.reg)
- **Undo:** [Enable_Game_Bar_Integration.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Undo/Enable_Game_Bar_Integration.reg)


## Other

### Hide Settings 'Home' page

Removes the 'Home' page from the Settings app.

Parameter:
`-DisableSettingsHome`

Registry files:

- **Apply:** [Disable_Settings_Home.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Disable_Settings_Home.reg)
- **Undo:** [Enable_Settings_Home.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Undo/Enable_Settings_Home.reg)

*Requires Windows build >= 22000*


### Disable bloat in Brave browser (AI, Crypto, etc.)

This will disable Brave's built-in AI features, Crypto wallet, News, Rewards, Talk and VPN. This feature uses policies, which will lock down certain settings.

Parameter:
`-DisableBraveBloat`

Registry files:

- **Apply:** [Disable_Brave_Bloat.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Disable_Brave_Bloat.reg)
- **Undo:** [Enable_Brave_Bloat.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Undo/Enable_Brave_Bloat.reg)


## Optional Windows Features

### Enable Windows Sandbox

Windows Sandbox is a lightweight desktop environment for safely running applications in isolation. Software installed inside the Windows Sandbox environment remains 'sandboxed' and runs separately from the host machine. Only supported on Windows 11 Pro, Workstation, Enterprise, and Education editions.

Parameter:
`-EnableWindowsSandbox`


*Requires Windows build >= 22483*


### Enable Windows Subsystem for Linux

Windows Subsystem for Linux allows you to run a Linux environment directly on Windows without the need for a virtual machine.

Parameter:
`-EnableWindowsSubsystemForLinux`


*Requires Windows build >= 22000*
