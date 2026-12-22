Welcome to the Win11Debloat wiki. Please choose your topic from the sidebar on the right.

## About Win11Debloat

Win11Debloat is a lightweight, easy to use PowerShell script that allows you to quickly declutter and customize your Windows experience. It can remove pre-installed bloatware apps, disable telemetry, remove intrusive interface elements and much more. The script also includes many features that system administrators and power users will enjoy. Such as a powerful command-line interface, support for Windows Audit mode and the option to make changes to other Windows users.

<img alt="win11debloat" src="https://github.com/user-attachments/assets/a285a7f3-4edc-442b-8100-8bbe3664594e" />

## Frequently Asked Questions

### Which versions of Windows are supported?

Win11Debloat works for both Windows 10 and Windows 11. However, some features may be limited to specific Windows versions.

### What do the default settings change?

The default settings are designed to improve your everyday Windows experience while minimizing compatibility issues. They remove selected preinstalled apps and disable telemetry, ads, suggestions, widgets, Copilot, and Recall. [See the full list of default changes](https://github.com/Raphire/Win11Debloat/wiki/Default-Settings).

### Can I undo changes made by Win11Debloat?

Most changes can be undone by running the script again and unchecking the tweaks you want to undo. You can also restore a registry backup to undo all registry changes made by the script. Almost all removed apps can be reinstalled from the Microsoft Store. [Learn how to undo changes](https://github.com/Raphire/Win11Debloat/wiki/Reverting-Changes).

### Will my changes survive Windows updates?

Usually, but major updates can reset some settings or bring back removed apps. If that happens, run the script again.

### Why do some settings say "managed by your organization"?

Unlike what the message may suggest, your machine/browser is not actually managed by any organization. This message shows up because Win11Debloat uses local machine policies to change certain settings in Windows and Microsoft Edge. Policies are normally used by organisations to change and lock certain settings, which is why the message shows up. We try to avoid using policies as much as possible, but for some settings it's the only way to apply the respective changes. If you wish, you can remove the message by [reverting the changes](https://github.com/Raphire/Win11Debloat/wiki/Reverting-Changes) made by the script.

### Why does my antivirus flag Win11Debloat?

Win11Debloat removes apps and changes system settings, which antivirus software can mistake for malware. The code is open source, so you can review it yourself. You can add an exception for the flagged file, but first make sure you got the script from the [official releases page](https://github.com/Raphire/Win11Debloat/releases).

### Why do some Windows troubleshooters no longer work?

Microsoft has moved some of the previously built-in troubleshooters to a separate `Get Help` app. If you removed this application you can reinstall it [here](https://apps.microsoft.com/detail/9pkdzbmv1h3t).