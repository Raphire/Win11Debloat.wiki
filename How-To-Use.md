## Launching the script

> [!Warning]
> Great care went into making sure this script does not unintentionally break any OS functionality, but use at your own risk! If you run into any issues, please report them [here](https://github.com/Raphire/Win11Debloat/issues).

### Quick method

Download & run the script automatically via PowerShell. When using this method, any files will be downloaded to `%temp%/Win11Debloat`. These files will be automatically cleaned up once the script is done.

1. Open PowerShell or Terminal, preferably as an administrator.
2. Copy and paste the command below into PowerShell:

```PowerShell
& ([scriptblock]::Create((irm "https://debloat.raphi.re/")))
```

3. Wait for the script to automatically download Win11Debloat.
4. Carefully read through and follow the on-screen instructions.

This method supports command-line parameters to customize the behaviour of the script. Please click [here](https://github.com/Raphire/Win11Debloat/wiki/Command%E2%80%90line-Interface#parameters) for more information.

### Traditional method

Manually download & run the script.

1. [Download the latest version of the script](https://github.com/Raphire/Win11Debloat/releases/latest), and extract the .ZIP file to your desired location.
2. Navigate to the Win11Debloat folder
3. Double click the `Run.bat` file to start the script. NOTE: If the console window immediately closes and nothing happens, try the advanced method below.
4. Accept the Windows UAC prompt to run the script as administrator, this is required for the script to function.
5. Carefully read through and follow the on-screen instructions.

### Advanced method

Manually download the script & run the script via PowerShell. Recommended for advanced users.

1. [Download the latest version of the script](https://github.com/Raphire/Win11Debloat/releases/latest), and extract the .ZIP file to your desired location.
2. Open PowerShell or Terminal as an administrator.
3. Temporarily enable PowerShell execution by entering the following command:

```PowerShell
  Set-ExecutionPolicy Unrestricted -Scope Process -Force
```

4. In PowerShell, navigate to the directory where the files were extracted. Example: `cd c:\Win11Debloat`
5. Now run the script by entering the following command:

```PowerShell
  .\Win11Debloat.ps1
```

6. Carefully read through and follow the on-screen instructions.

This method supports command-line parameters to customize the behaviour of the script. Please click [here](https://github.com/Raphire/Win11Debloat/wiki/Command%E2%80%90line-Interface#parameters) for more information.

## Usage

Win11Debloat provides a user-friendly graphical interface as well as a powerful command-line interface (CLI).

### Graphical Interface

By default, Win11Debloat launches an interactive setup wizard designed to walk you through the entire customization process step by step. Here you can select applications for removal, toggle system settings, and choose the user account that you want to apply the changes to. After selecting your desired changes you will be able review all pending changes and choose to create a system restore point. After confirmation, Win11Debloat will automatically apply your selected changes.

<img alt="win11debloat tweaks interface" src="https://github.com/user-attachments/assets/e2d033e8-a20d-4477-aee5-6f13e3ab1b44" />

### Command-line Interface

Win11Debloat's powerful command-line interface (CLI) allows you to apply changes directly from the terminal. Click [here](https://github.com/Raphire/Win11Debloat/wiki/Command%E2%80%90line-Interface) for more information.

<img alt="command-line interface" src="https://github.com/user-attachments/assets/001394b6-6406-4c6e-9f39-e304e6674684" />

