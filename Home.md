Welcome to the Win11Debloat wiki. Please choose your topic from the sidebar on the right.

## About Win11Debloat

Win11Debloat is a lightweight and easy to use PowerShell script that allows you to quickly declutter and improve your Windows experience. It can remove pre-installed bloatware apps, disable telemetry, remove intrusive interface elements and much more.

![image](https://github.com/user-attachments/assets/b28d4479-6362-4b82-93cb-463db2a8d6a8)

## Frequently Asked Questions

### Which versions of Windows are supported?

Win11Debloat works for both Windows 10 and Windows 11. However, some features may be limited to specific Windows versions.

### What changes are included as part of the default mode?

On [this page](https://github.com/Raphire/Win11Debloat/wiki/Default-Settings) you can find a full list of all changes included in the default mode.

### Can I undo changes made by Win11Debloat?

All of the changes made by Win11Debloat can easily be reverted and almost all of the apps can be reinstalled through the Microsoft Store. A full guide on how to revert changes can be found [here](https://github.com/Raphire/Win11Debloat/wiki/Reverting-Changes).

### Why do some settings say "managed by your organization"?

Unlike what the message may suggest, your machine/browser is not actually managed by any organization. This message shows up because Win11Debloat uses local machine policies to change certain settings in Windows and Microsoft Edge. Policies are normally used by organisations to lock certain settings to prevent users from changing them, which is why the message shows up. We try to avoid using policies as much as possible, but for some settings it's the only way to apply the respective changes. You can refer to [this](https://github.com/Raphire/Win11Debloat/wiki/Reverting-Changes) page if you want more information on how to revert changes made by the script, this will also remove this message.

