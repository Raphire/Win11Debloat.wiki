Welcome to the Win11Debloat wiki. Please choose your topic from the sidebar on the right.

## About Win11Debloat

Win11Debloat is a lightweight, easy to use PowerShell script that allows you to quickly declutter and improve your Windows experience. It can remove pre-installed bloatware apps, disable telemetry, remove intrusive interface elements and much more. The script also includes many features that system administrators and power users will enjoy. Such as support for Windows Audit mode, the option to make changes to other Windows users and the ability to access all of Win11Debloat's features right from the command-line.

<img width="937" height="585" alt="wiki" src="https://github.com/user-attachments/assets/396d879d-1d2b-45d6-b05f-d187935fc9b9" />
<img width="1218" height="585" alt="menu" src="https://github.com/user-attachments/assets/f51255df-4b92-44df-be47-23a8787b5e03" />

## Frequently Asked Questions

### Which versions of Windows are supported?

Win11Debloat works for both Windows 10 and Windows 11. However, some features may be limited to specific Windows versions.

### What changes are included as part of the default mode?

On [this page](https://github.com/Raphire/Win11Debloat/wiki/Default-Settings) you can find a full list of all changes included in the default mode.

### Can I undo changes made by Win11Debloat?

All of the changes made by Win11Debloat can easily be reverted and almost all of the apps can be reinstalled through the Microsoft Store. A full guide on how to revert changes can be found [here](https://github.com/Raphire/Win11Debloat/wiki/Reverting-Changes).

### Why do some settings say "managed by your organization"?

Unlike what the message may suggest, your machine/browser is not actually managed by any organization. This message shows up because Win11Debloat uses local machine policies to change certain settings in Windows and Microsoft Edge. Policies are normally used by organisations to change and lock certain settings, which is why the message shows up. We try to avoid using policies as much as possible, but for some settings it's the only way to apply the respective changes. If you wish, you can remove the message by [reverting the changes](https://github.com/Raphire/Win11Debloat/wiki/Reverting-Changes) made by the script.

