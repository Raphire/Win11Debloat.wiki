This information was automatically generated from `Assets/Features.json` on 2026-02-15.

## App Removal

Win11Debloat can remove a wide variety of applications from your PC. You can find more information about app removal [here](https://github.com/Raphire/Win11Debloat/wiki/App-Removal).

## Privacy & Suggested Content

### Disable telemetry, tracking & targeted ads

This settings disables telemetry, diagnostic data collection, activity history, app-launch tracking and targeted ads. This limits the data that is sent to Microsoft about your device and usage.

Parameter: 
`-DisableTelemetry`

Registry files:

- **Apply:** [Disable_Telemetry.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Disable_Telemetry.reg)
- **Undo:** [Enable_Telemetry.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Undo/Enable_Telemetry.reg)


### Disable tips, tricks & suggested content throughout Windows

Disabling this will disable various tips, tricks, suggestions and ads throughout Windows.

Parameter: 
`-DisableSuggestions`

Registry files:

- **Apply:** [Disable_Windows_Suggestions.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Disable_Windows_Suggestions.reg)
- **Undo:** [Enable_Windows_Suggestions.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Undo/Enable_Windows_Suggestions.reg)


### Disable tips & tricks on the lock screen

Disabling this will turn off the tips, tricks and fun facts that appear on the lock screen.

Parameter: 
`-DisableLockscreenTips`

Registry files:

- **Apply:** [Disable_Lockscreen_Tips.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Disable_Lockscreen_Tips.reg)
- **Undo:** [Enable_Lockscreen_Tips.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Undo/Enable_Lockscreen_Tips.reg)


### Disable Windows Spotlight for desktop

Disabling this will turn off the 'Windows Spotlight' feature for the desktop background, which shows different background images and occasionally tips and fun facts on the desktop.

Parameter: 
`-DisableDesktopSpotlight`

Registry files:

- **Apply:** [Disable_Desktop_Spotlight.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Disable_Desktop_Spotlight.reg)
- **Undo:** [Enable_Desktop_Spotlight.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Undo/Enable_Desktop_Spotlight.reg)


### Disable ads, suggestions and newsfeed in Edge

Disabling this will turn off various distractions from Microsoft Edge such as ads, suggestions and the MSN news feed. This setting uses policies, which means some settings will be locked.

Parameter: 
`-DisableEdgeAds`

Registry files:

- **Apply:** [Disable_Edge_Ads_And_Suggestions.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Disable_Edge_Ads_And_Suggestions.reg)
- **Undo:** [Enable_Edge_Ads_And_Suggestions.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Undo/Enable_Edge_Ads_And_Suggestions.reg)


### Hide Microsoft 365 Copilot ads in Settings Home

Disabling this will turn off the Microsoft 365 Copilot ads that appear in the Settings Home page.

Parameter: 
`-DisableSettings365Ads`

Registry files:

- **Apply:** [Disable_Settings_365_Ads.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Disable_Settings_365_Ads.reg)
- **Undo:** [Enable_Settings_365_Ads.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Undo/Enable_Settings_365_Ads.reg)


## AI

### Disable Microsoft Copilot

Disabling this will turn off and uninstall Microsoft Copilot, the AI assistant integrated throughout Windows.

Parameter: 
`-DisableCopilot`

Registry files:

- **Apply:** [Disable_Copilot.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Disable_Copilot.reg)
- **Undo:** [Enable_Copilot.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Undo/Enable_Copilot.reg)

*Requires Windows build >= 22621*


### Disable Windows Recall

Disabling this will turn off Windows Recall, an AI-powered feature that provides quick access to recently used files, apps and activities.

Parameter: 
`-DisableRecall`

Registry files:

- **Apply:** [Disable_AI_Recall.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Disable_AI_Recall.reg)
- **Undo:** [Enable_AI_Recall.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Undo/Enable_AI_Recall.reg)

*Requires Windows build >= 22621*


### Disable Click To Do, AI text & image analysis

Disabling this will turn off Click To Do, which provides AI-powered text and image analysis features in Windows.

Parameter: 
`-DisableClickToDo`

Registry files:

- **Apply:** [Disable_Click_to_Do.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Disable_Click_to_Do.reg)
- **Undo:** [Enable_Click_to_Do.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Undo/Enable_Click_to_Do.reg)

*Requires Windows build >= 22621*


### Disable AI features in Microsoft Edge

Disabling this will turn off AI features in Microsoft Edge, such as the AI-powered sidebar and Copilot features. This setting uses policies, which means some settings will be locked.

Parameter: 
`-DisableEdgeAI`

Registry files:

- **Apply:** [Disable_Edge_AI_Features.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Disable_Edge_AI_Features.reg)
- **Undo:** [Enable_Edge_AI_Features.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Undo/Enable_Edge_AI_Features.reg)

*Requires Windows build >= 22621*


### Disable AI features in Paint

Disabling this will turn off AI features in Paint, such as the AI-powered image generation and editing tools.

Parameter: 
`-DisablePaintAI`

Registry files:

- **Apply:** [Disable_Paint_AI_Features.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Disable_Paint_AI_Features.reg)
- **Undo:** [Enable_Paint_AI_Features.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Undo/Enable_Paint_AI_Features.reg)

*Requires Windows build >= 22621*


### Disable AI features in Notepad

Disabling this will turn off AI features in Notepad, such as the AI-powered writing suggestions.

Parameter: 
`-DisableNotepadAI`

Registry files:

- **Apply:** [Disable_Notepad_AI_Features.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Disable_Notepad_AI_Features.reg)
- **Undo:** [Enable_Notepad_AI_Features.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Undo/Enable_Notepad_AI_Features.reg)

*Requires Windows build >= 22621*


## System

### Disable 'Drag Tray' for sharing & moving files

The Drag Tray is a new feature for sharing & moving files in Windows 11, it appears at the top of the screen when dragging files.

Parameter: 
`-DisableDragTray`

Registry files:

- **Apply:** [Disable_Share_Drag_Tray.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Disable_Share_Drag_Tray.reg)
- **Undo:** [Enable_Share_Drag_Tray.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Undo/Enable_Share_Drag_Tray.reg)

*Requires Windows build >= 26200*


### Use classic Windows 10 context menu style

This will restore the classic Windows 10 style context menu instead of the modern Windows 11 style menu.

Parameter: 
`-RevertContextMenu`

Registry files:

- **Apply:** [Disable_Show_More_Options_Context_Menu.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Disable_Show_More_Options_Context_Menu.reg)
- **Undo:** [Enable_W11_Style_Context_Menu.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Undo/Enable_W11_Style_Context_Menu.reg)

*Requires Windows build >= 22000*


### Disable Enhance Pointer Precision (mouse acceleration)

By default, Windows has a mouse acceleration enabled, which can make the mouse movement less predictable, especially for gaming. Disabling this will make the mouse movement more consistent.

Parameter: 
`-DisableMouseAcceleration`

Registry files:

- **Apply:** [Disable_Enhance_Pointer_Precision.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Disable_Enhance_Pointer_Precision.reg)
- **Undo:** [Enable_Enhance_Pointer_Precision.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Undo/Enable_Enhance_Pointer_Precision.reg)


### Disable Sticky Keys keyboard shortcut (5x shift)

Disabling this will prevent the Sticky Keys dialog from appearing when you press the Shift key 5 times in a row.

Parameter: 
`-DisableStickyKeys`

Registry files:

- **Apply:** [Disable_Sticky_Keys_Shortcut.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Disable_Sticky_Keys_Shortcut.reg)
- **Undo:** [Enable_Sticky_Keys_Shortcut.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Undo/Enable_Sticky_Keys_Shortcut.reg)

*Requires Windows build >= 26100*


### Disable fast start-up

Fast Start-up helps your PC start faster after shutdown by saving a system image to disk. Disabling Fast Start-up can help with certain issues, but may result in slightly longer boot times.

Parameter: 
`-DisableFastStartup`

Registry files:

- **Apply:** [Disable_Fast_Startup.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Disable_Fast_Startup.reg)
- **Undo:** [Enable_Fast_Startup.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Undo/Enable_Fast_Startup.reg)


### Disable BitLocker automatic device encryption

For devices that support it, Windows 11 automatically enables BitLocker device encryption. Disabling this will turn off automatic encryption of the device, but you can still manually enable BitLocker encryption if desired.

Parameter: 
`-DisableBitlockerAutoEncryption`

Registry files:

- **Apply:** [Disable_Bitlocker_Auto_Encryption.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Disable_Bitlocker_Auto_Encryption.reg)
- **Undo:** [Enable_Bitlocker_Auto_Encryption.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Undo/Enable_Bitlocker_Auto_Encryption.reg)

*Requires Windows build >= 22000*


### Disable Modern Standby network connectivity

By default, devices that support Modern Standby maintain network connectivity while in sleep mode to allow for features like receiving calls or messages while asleep. Disabling network connectivity during Modern Standby can help save battery life.

Parameter: 
`-DisableModernStandbyNetworking`

Registry files:

- **Apply:** [Disable_Modern_Standby_Networking.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Disable_Modern_Standby_Networking.reg)
- **Undo:** [Enable_Modern_Standby_Networking.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Undo/Enable_Modern_Standby_Networking.reg)

*Requires Windows build >= 22000*


## Windows Update

### Prevent getting updates as soon as they're available

Disabling this will prevent your PC from being among the first to receive new non-security updates. Your PC will still receive these updates eventually.

Parameter: 
`-DisableUpdateASAP`

Registry files:

- **Apply:** [Disable_Update_ASAP.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Disable_Update_ASAP.reg)
- **Undo:** [Enable_Update_ASAP.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Undo/Enable_Update_ASAP.reg)


### Prevent automatic restarts after updates while signed in

Disabling this will prevent your PC from automatically restarting after updates while any user is signed in.

Parameter: 
`-PreventUpdateAutoReboot`

Registry files:

- **Apply:** [Prevent_Auto_Reboot.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Prevent_Auto_Reboot.reg)
- **Undo:** [Allow_Auto_Reboot.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Undo/Allow_Auto_Reboot.reg)


### Disable sharing downloaded updates with other PCs

Disabling this will prevent your PC from sharing downloaded updates with other PCs on the local network or on the internet. This also prevents your PC from downloading updates from other PCs.

Parameter: 
`-DisableDeliveryOptimization`

Registry files:

- **Apply:** [Disable_Delivery_Optimization.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Disable_Delivery_Optimization.reg)
- **Undo:** [Enable_Delivery_Optimization.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Undo/Enable_Delivery_Optimization.reg)


## Appearance

### Enable dark theme for system and apps

Enabling this will set the default app mode and system theme to dark mode, which changes the appearance of Windows and supported apps.

Parameter: 
`-EnableDarkMode`

Registry files:

- **Apply:** [Enable_Dark_Mode.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Enable_Dark_Mode.reg)
- **Undo:** [Enable_Light_Mode.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Undo/Enable_Light_Mode.reg)


### Disable transparency effects

Disabling this will turn off transparency effects on Windows and interfaces. Which can help improve performance on older hardware.

Parameter: 
`-DisableTransparency`

Registry files:

- **Apply:** [Disable_Transparency.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Disable_Transparency.reg)
- **Undo:** [Enable_Transparency.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Undo/Enable_Transparency.reg)


### Disable animations and visual effects

Disabling this will turn off animations and some visual effects in Windows, which can make the interface feel snappier and more responsive, especially on older hardware.

Parameter: 
`-DisableAnimations`

Registry files:

- **Apply:** [Disable_Animations.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Disable_Animations.reg)
- **Undo:** [Enable_Animations.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Undo/Enable_Animations.reg)


## Start Menu

### Remove pinned apps from the start menu

This setting allows you to quickly remove all pinned apps from the start menu.

Parameters: 
`-ClearStart` `-ClearStartAllUsers`

Registry files:

- **Remove for the current user**
- **Remove for all users**

### Hide recommended section in the start menu

Disabling this will hide the recommended section in the start menu, which shows recently added apps, recently opened files and app recommendations.

Parameter: 
`-DisableStartRecommended`

Registry files:

- **Apply:** [Disable_Start_Recommended.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Disable_Start_Recommended.reg)
- **Undo:** [Enable_Start_Recommended.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Undo/Enable_Start_Recommended.reg)

*Requires Windows build >= 22621*


### Disable Bing web search & Copilot integration

Disabling this will turn off Bing web search results and Copilot integration in the Windows search experience.

Parameter: 
`-DisableBing`

Registry files:

- **Apply:** [Disable_Bing_Cortana_In_Search.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Disable_Bing_Cortana_In_Search.reg)
- **Undo:** [Enable_Bing_Cortana_In_Search.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Undo/Enable_Bing_Cortana_In_Search.reg)


### Disable Phone Link integration in the start menu

Disabling this will remove the Phone Link integration that appears in the start menu when you have a mobile device linked to your PC.

Parameter: 
`-DisableStartPhoneLink`

Registry files:

- **Apply:** [Disable_Phone_Link_In_Start.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Disable_Phone_Link_In_Start.reg)
- **Undo:** [Enable_Phone_Link_In_Start.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Undo/Enable_Phone_Link_In_Start.reg)

*Requires Windows build >= 22621*


## Taskbar

### Left taskbar alignment

By default, Windows 11 has the taskbar buttons centered. Enabling this will align the taskbar buttons to the left, similar to previous versions of Windows.

Parameter: 
`-TaskbarAlignLeft`

Registry files:

- **Apply:** [Align_Taskbar_Left.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Align_Taskbar_Left.reg)
- **Undo:** [Align_Taskbar_Center.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Undo/Align_Taskbar_Center.reg)

*Requires Windows build >= 22000*


### Taskbar search style

This setting allows you to customize the appearance of the search box on the taskbar.

Parameters: 
`-HideSearchTb` `-ShowSearchIconTb` `-ShowSearchLabelTb` `-ShowSearchBoxTb`

Registry files:

- **Hide**: [Hide_Search_Taskbar.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Hide_Search_Taskbar.reg)
- **Show search icon only**: [Show_Search_Box.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Show_Search_Box.reg)
- **Show search icon and label**: [Show_Search_Box.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Show_Search_Box.reg)
- **Show search box**: [Show_Search_Box.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Show_Search_Box.reg)

### Hide 'Task view' button on the taskbar

Disabling this will turn off the 'Task view' button on the taskbar, which allows you to see all your open windows and virtual desktops.

Parameter: 
`-HideTaskview`

Registry files:

- **Apply:** [Hide_Taskview_Taskbar.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Hide_Taskview_Taskbar.reg)
- **Undo:** [Show_Taskview_Taskbar.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Undo/Show_Taskview_Taskbar.reg)

*Requires Windows build >= 22000*


### Disable widgets on the taskbar & lock screen

Disabling this will turn off the widgets features in Windows, including the widgets button on the taskbar and the widgets that can appear on the lock screen.

Parameter: 
`-DisableWidgets`

Registry files:

- **Apply:** [Disable_Widgets_Service.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Disable_Widgets_Service.reg)
- **Undo:** [Enable_Widgets_Service.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Undo/Enable_Widgets_Service.reg)


### Hide Chat (meet now) icon on the taskbar

Disabling this will turn off the Chat (meet now) icon on the taskbar.

Parameter: 
`-HideChat`

Registry files:

- **Apply:** [Disable_Chat_Taskbar.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Disable_Chat_Taskbar.reg)
- **Undo:** [Enable_Chat_Taskbar.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Undo/Enable_Chat_Taskbar.reg)

*Requires Windows build <= 22621*


### Show 'End Task' option in taskbar context menu

When enabled, adds an 'End Task' option to the right-click context menu for apps in the taskbar, allowing you to quickly force close apps without opening Task Manager.

Parameter: 
`-EnableEndTask`

Registry files:

- **Apply:** [Enable_End_Task.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Enable_End_Task.reg)
- **Undo:** [Disable_End_Task.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Undo/Disable_End_Task.reg)

*Requires Windows build >= 22631*


### Enable 'Last Active Click' behavior for taskbar apps

When enabled, clicking on an app in the taskbar will switch to the last active window of that app, instead of showing the thumbnail preview.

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

- **All taskbars**: [MMTaskbarMode_All.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/MMTaskbarMode_All.reg)
- **Main taskbar and taskbar where window is open**: [MMTaskbarMode_Main_Active.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/MMTaskbarMode_Main_Active.reg)
- **Taskbar where window is open**: [MMTaskbarMode_Active.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/MMTaskbarMode_Active.reg)

### Combine taskbar buttons on the main display

This setting allows you to choose how taskbar buttons are combined on the main display.

Parameters: 
`-CombineTaskbarAlways` `-CombineTaskbarWhenFull` `-CombineTaskbarNever`

Registry files:

- **Always**: [Combine_Taskbar_Always.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Combine_Taskbar_Always.reg)
- **When taskbar is full**: [Combine_Taskbar_When_Full.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Combine_Taskbar_When_Full.reg)
- **Never**: [Combine_Taskbar_Never.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Combine_Taskbar_Never.reg)

### Combine taskbar buttons on secondary displays

This setting allows you to choose how taskbar buttons are combined on secondary displays.

Parameters: 
`-CombineMMTaskbarAlways` `-CombineMMTaskbarWhenFull` `-CombineMMTaskbarNever`

Registry files:

- **Always**: [Combine_MMTaskbar_Always.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Combine_MMTaskbar_Always.reg)
- **When taskbar is full**: [Combine_MMTaskbar_When_Full.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Combine_MMTaskbar_When_Full.reg)
- **Never**: [Combine_MMTaskbar_Never.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Combine_MMTaskbar_Never.reg)

## File Explorer

### Open File Explorer to

This setting allows you to choose the default location that File Explorer opens to.

Parameters: 
`-ExplorerToHome` `-ExplorerToThisPC` `-ExplorerToDownloads` `-ExplorerToOneDrive`

Registry files:

- **Home**: [Launch_File_Explorer_To_Home.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Launch_File_Explorer_To_Home.reg)
- **This PC**: [Launch_File_Explorer_To_This_PC.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Launch_File_Explorer_To_This_PC.reg)
- **Downloads**: [Launch_File_Explorer_To_Downloads.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Launch_File_Explorer_To_Downloads.reg)
- **OneDrive**: [Launch_File_Explorer_To_OneDrive.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Launch_File_Explorer_To_OneDrive.reg)

### Show file extensions for known file types

Enabling this will show file extensions for known file types. By default, Windows hides file extensions for known file types which can lead to confusion and security risks.

Parameter: 
`-ShowKnownFileExt`

Registry files:

- **Apply:** [Show_Extensions_For_Known_File_Types.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Show_Extensions_For_Known_File_Types.reg)
- **Undo:** [Hide_Extensions_For_Known_File_Types.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Undo/Hide_Extensions_For_Known_File_Types.reg)


### Show hidden files, folders and drives

By default, Windows hides certain files, folders and drives to prevent accidental modification or deletion. Enabling this will show hidden files, folders and drives in File Explorer.

Parameter: 
`-ShowHiddenFolders`

Registry files:

- **Apply:** [Show_Hidden_Folders.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Show_Hidden_Folders.reg)
- **Undo:** [Hide_Hidden_Folders.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Undo/Hide_Hidden_Folders.reg)


### Hide 'Home' from navigation pane

Hides the 'Home' section from the File Explorer navigation pane.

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


### Hide duplicate removable drive entries

When you connect a removable drive, Windows shows the drive both under 'This PC' and in the navigation pane with its own entry. Hiding duplicate removable drive entries will only show the drive under 'This PC' and remove it from the navigation pane.

Parameter: 
`-HideDupliDrive`

Registry files:

- **Apply:** [Hide_duplicate_removable_drives_from_navigation_pane_of_File_Explorer.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Hide_duplicate_removable_drives_from_navigation_pane_of_File_Explorer.reg)
- **Undo:** [Show_duplicate_removable_drives_in_navigation_pane_of_File_Explorer.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Undo/Show_duplicate_removable_drives_in_navigation_pane_of_File_Explorer.reg)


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


### Hide 'OneDrive' folder from navigation pane

Hides the 'OneDrive' folder from the File Explorer navigation pane.

Parameter: 
`-HideOnedrive`

Registry files:

- **Apply:** [Hide_Onedrive_Folder.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Hide_Onedrive_Folder.reg)
- **Undo:** [Show_Onedrive_Folder.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Undo/Show_Onedrive_Folder.reg)

*Requires Windows build <= 21999*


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


## Multi-tasking

### Disable window snapping

Disabling this will turn off the ability to snap windows to the sides or corners of the screen.

Parameter: 
`-DisableWindowSnapping`

Registry files:

- **Apply:** [Disable_Window_Snapping.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Disable_Window_Snapping.reg)
- **Undo:** [Enable_Window_Snapping.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Undo/Enable_Window_Snapping.reg)


### Disable showing app suggestions when snapping windows

Disabling this will turn off app suggestions when you snap windows to the sides or corners of the screen.

Parameter: 
`-DisableSnapAssist`

Registry files:

- **Apply:** [Disable_Snap_Assist.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Disable_Snap_Assist.reg)
- **Undo:** [Enable_Snap_Assist.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Undo/Enable_Snap_Assist.reg)

*Requires Windows build >= 22000*


### Hide snap layout flyout at top of screen and on maximize button

Disabling this will turn off the snap layout flyout that appears when you hover over the maximize button or drag windows to the top of the screen.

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

- **Don't show tabs**: [Hide_Tabs_In_Alt_Tab.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Hide_Tabs_In_Alt_Tab.reg)
- **Show 3 most recent tabs**: [Show_3_Tabs_In_Alt_Tab.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Show_3_Tabs_In_Alt_Tab.reg)
- **Show 5 most recent tabs**: [Show_5_Tabs_In_Alt_Tab.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Show_5_Tabs_In_Alt_Tab.reg)
- **Show 20 most recent tabs**: [Show_20_Tabs_In_Alt_Tab.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Show_20_Tabs_In_Alt_Tab.reg)

## Gaming

### Disable Xbox game/screen recording

Disabling this will turn off the Xbox game/screen recording features included with the Game Bar app.

Parameter: 
`-DisableDVR`

Registry files:

- **Apply:** [Disable_DVR.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Disable_DVR.reg)
- **Undo:** [Enable_DVR.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Undo/Enable_DVR.reg)


### Disable Game Bar integration

Disabling this will turn off the Game Bar integration features such as the Game Bar overlay that appears when pressing Win+G.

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


### Disable bloat in Brave browser (AI, Crypto, etc.)

Disabling this will turn off Brave's built-in AI features, Crypto wallet, News, Rewards, Talk and VPN.

Parameter: 
`-DisableBraveBloat`

Registry files:

- **Apply:** [Disable_Brave_Bloat.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Disable_Brave_Bloat.reg)
- **Undo:** [Enable_Brave_Bloat.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Undo/Enable_Brave_Bloat.reg)


