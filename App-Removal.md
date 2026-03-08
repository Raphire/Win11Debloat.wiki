Win11Debloat can remove a wide variety of applications from your PC, be it apps from Microsoft, OEMs such as HP, or third parties such as TikTok. The script uses Windows' built-in package management tools [Appx](https://learn.microsoft.com/en-us/powershell/module/appx/) and [WinGet](https://learn.microsoft.com/en-us/windows/package-manager/winget/) for app removal.

## Supported apps

Below is a list of all applications that can be removed by Win11Debloat. Please visit [this page](https://github.com/Raphire/Win11Debloat/wiki/Default-Settings#default-app-selection) to see which of these apps are selected as part of the default.

| Name | Description | App ID | Selected by default |
| --- | --- | --- | --- |
| 3D Builder | Basic 3D modeling software | Microsoft.3DBuilder | Yes |
| 3D Viewer | Viewer for 3D models | Microsoft.Microsoft3DViewer | Yes |
| ACG Media Player | Media player app | ACGMediaPlayer | Yes |
| Actipro Software | Potentially UI controls or software components, often bundled by OEMs | ActiproSoftwareLLC | Yes |
| Adobe Photoshop Express | Basic photo editing app from Adobe | AdobeSystemsIncorporated.AdobePhotoshopExpress | Yes |
| Alarms & Clock | Alarms & Clock app | Microsoft.WindowsAlarms | Yes |
| Amazon | Amazon shopping app | Amazon.com.Amazon | Yes |
| Asphalt 8 | Racing game | Asphalt8Airborne | Yes |
| Autodesk SketchBook | Digital drawing and sketching app | AutodeskSketchBook | Yes |
| Bing Finance | Finance news and tracking via Bing (Discontinued) | Microsoft.BingFinance | Yes |
| Bing Food And Drink | Recipes and food news via Bing (Discontinued) | Microsoft.BingFoodAndDrink | Yes |
| Bing Health And Fitness | Health and fitness tracking/news via Bing (Discontinued) | Microsoft.BingHealthAndFitness | Yes |
| Bing News | News aggregator via Bing (Replaced by Microsoft News/Start) | Microsoft.BingNews | Yes |
| Bing Search | Web Search from Microsoft Bing (Integrates into Windows Search) | Microsoft.BingSearch | No |
| Bing Sports | Sports news and scores via Bing (Discontinued) | Microsoft.BingSports | Yes |
| Bing Translator | Translation service via Bing | Microsoft.BingTranslator | Yes |
| Bing Travel | Travel planning and news via Bing (Discontinued) | Microsoft.BingTravel | Yes |
| Bing Weather | Weather forecast via Bing | Microsoft.BingWeather | Yes |
| Bubble Witch 3 | Puzzle game from King | king.com.BubbleWitch3Saga | Yes |
| Caesars Slots | Casino slot machine game | CaesarsSlotsFreeCasino | Yes |
| Calculator | Calculator app | Microsoft.WindowsCalculator | No |
| Camera | Camera app for using built-in or connected cameras | Microsoft.WindowsCamera | No |
| Candy Crush Saga | Puzzle game from King | king.com.CandyCrushSaga | Yes |
| Candy Crush Soda | Puzzle game from King | king.com.CandyCrushSodaSaga | Yes |
| Clipchamp | Video editor from Microsoft | Clipchamp.Clipchamp | Yes |
| Cooking Fever | Restaurant simulation game | COOKINGFEVER | Yes |
| Copilot | AI assistant integrated into Windows | Microsoft.Copilot | Yes |
| Copilot+ AI Hub | Copilot+ AI Hub app (Windows 11 24H2+) | Microsoft.Windows.AIHub | Yes |
| Cortana | Microsoft Cortana voice assistant (Discontinued) | Microsoft.549981C3F5F10 | Yes |
| Cross Device Experience | Phone integration within File Explorer, Camera and more (Part of Phone Link features) | MicrosoftWindows.CrossDevice | No |
| CyberLink Media Suite | Multimedia software suite (often preinstalled by OEMs) | CyberLinkMediaSuiteEssentials | Yes |
| Dell Digital Delivery Services | Dell OEM software for delivering pre-purchased software | DellInc.DellDigitalDelivery | No |
| Dell Mobile Connect | Dell OEM app for linking Android/iOS phone to PC (superseded by Phone Link) | DellInc.DellMobileConnect | No |
| Dell SupportAssist | Dell OEM support, diagnostic, and update tool | DellInc.DellSupportAssistforPCs | No |
| Dev Home | Developer dashboard and tool configuration utility (Discontinued) | Microsoft.Windows.DevHome | Yes |
| Disney | General Disney content app (may vary by region/OEM, often Disney+) | Disney | Yes |
| Disney Magic Kingdoms | Disney theme park building game | DisneyMagicKingdoms | Yes |
| Drawboard PDF | PDF viewing and annotation app, often focused on pen input | DrawboardPDF | Yes |
| Duolingo | Language learning app | Duolingo-LearnLanguagesforFree | Yes |
| Eclipse Manager | Often related to specific OEM software or utilities (e.g., for managing screen settings) | EclipseManager | Yes |
| Facebook | Facebook social media app | Facebook | Yes |
| Family Safety | Family Safety App for managing family accounts and settings | MicrosoftCorporationII.MicrosoftFamily | Yes |
| FarmVille 2 | Farming simulation game | FarmVille2CountryEscape | Yes |
| Feedback Hub | App for providing feedback to Microsoft on Windows | Microsoft.WindowsFeedbackHub | Yes |
| Fitbit | Fitbit activity tracker companion app | fitbit | Yes |
| Flipboard | News and social network aggregator styled as a magazine | Flipboard | Yes |
| Get Help | Required for some Windows 11 Troubleshooters and support interactions | Microsoft.GetHelp | No |
| Get Started | Tips and introductory guide for Windows (Cannot be uninstalled in Windows 11) | Microsoft.Getstarted | Yes |
| Hidden City | Hidden object puzzle adventure game | HiddenCity | Yes |
| HP AI Experience Center | HP OEM software, AI-enhanced features and support | AD2F1837.HPAIExperienceCenter | No |
| HP Connected Music | HP OEM software for music (Potentially discontinued) | AD2F1837.HPConnectedMusic | No |
| HP Connected Photo | HP OEM software for photos, integrated with Snapfish (Potentially discontinued) | AD2F1837.HPConnectedPhotopoweredbySnapfish | No |
| HP Desktop Support Utilities | HP OEM software providing desktop support tools | AD2F1837.HPDesktopSupportUtilities | No |
| HP Easy Clean | HP OEM software for system cleaning or optimization | AD2F1837.HPEasyClean | No |
| HP File Viewer | HP OEM software for viewing specific file types | AD2F1837.HPFileViewer | No |
| HP JumpStarts | HP OEM software for tutorials, app discovery, or quick access to HP features | AD2F1837.HPJumpStarts | No |
| HP PC Hardware Diagnostics | HP OEM software for PC hardware diagnostics | AD2F1837.HPPCHardwareDiagnosticsWindows | No |
| HP Power Manager | HP OEM software for managing power settings and battery | AD2F1837.HPPowerManager | No |
| HP Printer Control | HP OEM software for managing HP printers | AD2F1837.HPPrinterControl | No |
| HP Privacy Settings | HP OEM software for managing privacy settings | AD2F1837.HPPrivacySettings | No |
| HP QuickDrop | HP OEM software for quick file transfer between devices | AD2F1837.HPQuickDrop | No |
| HP QuickTouch | HP OEM software, possibly for touch-specific shortcuts or controls | AD2F1837.HPQuickTouch | No |
| HP Registration | HP OEM software for product registration | AD2F1837.HPRegistration | No |
| HP Support Assistant | HP OEM software for support, updates, and troubleshooting | AD2F1837.HPSupportAssistant | No |
| HP Sure Shield AI | HP OEM security software, likely AI-based threat protection | AD2F1837.HPSureShieldAI | No |
| HP System Information | HP OEM software for displaying system information | AD2F1837.HPSystemInformation | No |
| HP Welcome | HP OEM software providing a welcome experience or initial setup help | AD2F1837.HPWelcome | No |
| HP WorkWell | HP OEM software focused on well-being, possibly with break reminders or ergonomic tips | AD2F1837.HPWorkWell | No |
| Hulu | Hulu streaming service app | HULULLC.HULUPLUS | Yes |
| iHeartRadio | Internet radio streaming app | iHeartRadio | Yes |
| Instagram | Instagram social media app | Instagram | Yes |
| Lenovo Vantage | Lenovo OEM hub app for device settings, updates, and support | E046963F.LenovoCompanion | No |
| Lenovo Vantage Service | Background service component for Lenovo Vantage | LenovoCompanyLimited.LenovoVantageService | No |
| LinkedIn | LinkedIn professional networking app | LinkedInforWindows | Yes |
| Live Wallpaper | Live wallpaper app | Sidia.LiveWallpaper | Yes |
| Mail & Calendar | Mail & Calendar app suite (Discontinued) | Microsoft.windowscommunicationsapps | No |
| March of Empires | Strategy game | MarchofEmpires | Yes |
| Media Player | Modern Media Player (Replaced Groove Music, plays local audio/video) | Microsoft.ZuneMusic | No |
| Messaging | Messaging app, often integrates with Skype (Largely deprecated) | Microsoft.Messaging | Yes |
| Microsoft 365 Companions | Microsoft 365 (Business) Calendar, Files and People mini-apps, these apps may be reinstalled if enabled by your Microsoft 365 admin | Microsoft.M365Companions | No |
| Microsoft Edge | Windows' default browser. WARNING: Removing this app also removes the only browser from Windows Sandbox and could affect other apps. | Microsoft.Edge | No |
| Microsoft Journal | Digital note-taking app optimized for pen input | Microsoft.MicrosoftJournal | Yes |
| Microsoft News | News aggregator (Replaced Bing News, now part of Microsoft Start) | Microsoft.News | Yes |
| Microsoft PC Manager | Microsoft PC Manager system cleanup and optimization tool (often preinstalled) | Microsoft.PCManager | Yes |
| Microsoft Store | Microsoft Store, WARNING: This app cannot be reinstalled easily if removed! | Microsoft.WindowsStore | No |
| Microsoft Teams (New) | New Microsoft Teams app (Work/School or Personal) | MSTeams | Yes |
| Microsoft Teams (Old) | Old Microsoft Teams personal (MS Store version) | MicrosoftTeams | Yes |
| Microsoft To Do | To-do list and task management app | Microsoft.Todos | Yes |
| Mixed Reality Portal | Portal for Windows Mixed Reality headsets | Microsoft.MixedReality.Portal | Yes |
| Movies & TV | Movies & TV app for renting/buying/playing video content (Rebranded as "Films & TV") | Microsoft.ZuneVideo | Yes |
| myHP | HP OEM central hub app for device info, support, and services | AD2F1837.myHP | No |
| Netflix | Netflix streaming service app | Netflix | Yes |
| Network Speed Test | Internet connection speed test utility | Microsoft.NetworkSpeedTest | Yes |
| Notepad | Notepad text editor app | Microsoft.WindowsNotepad | No |
| NYT Crossword | New York Times crossword puzzle app | NYTCrossword | Yes |
| Office Hub | Hub to access Microsoft Office apps and documents (Precursor to Microsoft 365 app) | Microsoft.MicrosoftOfficeHub | Yes |
| One Calendar | Calendar aggregation app | OneCalendar | Yes |
| One Connect | Mobile Operator management app (Replaced by Mobile Plans) | Microsoft.OneConnect | Yes |
| OneDrive | OneDrive consumer cloud storage client | Microsoft.OneDrive | No |
| OneNote | Digital note-taking app (Universal Windows Platform version) | Microsoft.Office.OneNote | Yes |
| Outlook for Windows | New Outlook for Windows mail client | Microsoft.OutlookForWindows | No |
| Paint | Classic Paint (Traditional 2D paint application) | Microsoft.Paint | No |
| Paint 3D | Paint 3D (Modern paint application with 3D features) | Microsoft.MSPaint | No |
| Pandora | Pandora music streaming app | PandoraMediaInc | Yes |
| People | Required for & included with Mail & Calendar (Contacts management) | Microsoft.People | No |
| Phone Link | Phone link (Connects Android/iOS phone to PC) | Microsoft.YourPhone | No |
| Photos | Default photo viewing and basic editing app | Microsoft.Windows.Photos | No |
| Phototastic Collage | Photo collage creation app | PhototasticCollage | Yes |
| PicsArt | Photo editing and creative app | PicsArt-PhotoStudio | Yes |
| Plex | Media server and player app | Plex | Yes |
| Polarr Photo Editor | Photo editing app (Academic Edition) | PolarrPhotoEditorAcademicEdition | Yes |
| Power Automate | Desktop automation tool (RPA) | Microsoft.PowerAutomateDesktop | Yes |
| Power BI | Business analytics service client | Microsoft.MicrosoftPowerBIForWindows | Yes |
| Prime Video | Amazon Prime Video streaming service app | AmazonVideo.PrimeVideo | Yes |
| Print 3D | 3D printing preparation software | Microsoft.Print3D | Yes |
| Quick Assist | Remote assistance tool | MicrosoftCorporationII.QuickAssist | Yes |
| Remote Desktop | Remote Desktop client app | Microsoft.RemoteDesktop | No |
| Royal Revolt | Tower defense / strategy game | Royal Revolt | Yes |
| Shazam | Music identification app | Shazam | Yes |
| Skype (UWP) | Skype communication app, Universal Windows Platform version (Discontinued) | Microsoft.SkypeApp | Yes |
| Sling TV | Live TV streaming service app | SlingTV | Yes |
| Snipping Tool | Snipping Tool (Screenshot and annotation tool) | Microsoft.ScreenSketch | No |
| Solitaire Collection | Collection of solitaire card games | Microsoft.MicrosoftSolitaireCollection | Yes |
| Sound Recorder | Basic audio recording app | Microsoft.WindowsSoundRecorder | Yes |
| Spotify | Spotify music streaming app | Spotify | Yes |
| Sticky Notes | Digital sticky notes app (Deprecated & replaced by OneNote) | Microsoft.MicrosoftStickyNotes | Yes |
| Sway | Presentation and storytelling app | Microsoft.Office.Sway | Yes |
| TikTok | TikTok short-form video app | TikTok | Yes |
| TuneIn Radio | Internet radio streaming app | TuneInRadio | Yes |
| Twitter | Twitter (now X) social media app | Twitter | Yes |
| Viber | Messaging and calling app | Viber | Yes |
| Whiteboard | Digital collaborative whiteboard app | Microsoft.Whiteboard | No |
| Widgets Experience | This app powers Windows Widgets My Feed | Microsoft.StartExperiencesApp | No |
| Windows Maps | Mapping and navigation app | Microsoft.WindowsMaps | Yes |
| Windows Terminal | Default terminal app in windows 11 (Command Prompt, PowerShell, WSL) | Microsoft.WindowsTerminal | No |
| WinZip | File compression and extraction utility (Universal Windows Platform version) | WinZipUniversal | Yes |
| Wunderlist | To-do list app (Acquired by Microsoft, functionality moved to Microsoft To Do) | Wunderlist | Yes |
| Xbox Console Companion | Old Xbox Console Companion App (Discontinued) | Microsoft.XboxApp | Yes |
| Xbox Game Overlay | Game overlay, required/useful for some games (Part of Xbox Game Bar) | Microsoft.XboxGameOverlay | No |
| Xbox Gaming App | Modern Xbox Gaming App, required for installing some PC games | Microsoft.GamingApp | No |
| Xbox Gaming Overlay | Game overlay, required/useful for some games (Part of Xbox Game Bar) | Microsoft.XboxGamingOverlay | No |
| Xbox Identity Provider | Xbox sign-in framework, required for some games and Xbox services | Microsoft.XboxIdentityProvider | No |
| Xbox Speech To Text | Accessibility feature required for some games, WARNING: This app cannot be reinstalled easily! | Microsoft.XboxSpeechToTextOverlay | No |
| Xbox TCUI Framework | UI framework, seems to be required for Microsoft Store, photos and certain games | Microsoft.Xbox.TCUI | No |
| XING | Professional networking platform popular in German-speaking countries | XING | Yes |

## App Removal via CLI

Win11Debloat includes the option to remove apps through the command-line, instead of going through the normal user interface. For example, you can quickly remove specific apps by launching the script with the `-RemoveApps` parameter and supplying a comma separated list of apps to remove with the `-Apps` parameter. The default selection of apps, as defined in the `Apps.json` file, will be removed if you omit the `-Apps` parameter entirely.

> [!IMPORTANT]
> Please note that the app names supplied with the `-Apps` have to match the `AppId` of the app as it's written in the `Apps.json` file. Any apps that are not found in the `Apps.json` file will not be uninstalled, to prevent accidental removal of the wrong app.

Example of removing the `Phone Link` and `Cross Device Experience` apps: 
```Powershell
& ([scriptblock]::Create((irm "https://debloat.raphi.re/"))) -RemoveApps -Apps "Microsoft.YourPhone,MicrosoftWindows.CrossDevice"
```

It's also possible to remove certain subsets of apps, such as removing gaming-related apps and HP specific apps. 

Example of removing gaming-related apps: 
```Powershell
& ([scriptblock]::Create((irm "https://debloat.raphi.re/"))) -RemoveGamingApps
```

By default, Win11Debloat will remove apps for all users. It is however possible to only remove apps for a specific user by providing the username (or `CurrentUser`) with the `-AppRemovalTarget` parameter. Example:
```Powershell
& ([scriptblock]::Create((irm "https://debloat.raphi.re/"))) -RemoveApps -AppRemovalTarget "Raphire"
```

Below is a table with all parameters related to app removal that are supported by the script. On [this page](https://github.com/Raphire/Win11Debloat/wiki/Command%E2%80%90line-Interface#parameters) you can find a complete list of all supported parameters.

|          Parameter           | Description                                                                                                                                                                                                                                                                                                                                  |
| :--------------------------: | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
|       -AppRemovalTarget `<USERNAME>`       | This allows you specify for which user(s) apps are removed. It's also possible to enter `AllUsers` or `CurrentUser` to remove apps for all users or the current user respectively. If this parameter is omitted, apps will be removed for all users. If you specify a specific user, the user must have logged on at least once.                                   |
|         -RemoveApps          | Remove the apps specified with the `-Apps` parameter. If the `-Apps` parameter is omitted the default selection of apps is removed.                                                                                                                                                                                                          |
|        -Apps `<APPS>`        | The selection of apps to remove, specified as a comma separated list. If the `-Apps` parameter is omitted the default selection of apps is removed. Example usage: `-RemoveApps -Apps "Microsoft.OneDrive,Microsoft.Whiteboard"`                                                                                                             |
| <pre>-RemoveAppsCustom</pre> | Remove all apps specified in the `CustomAppsList` file. No apps will be removed if this file does not exist. IMPORTANT: You can generate your custom apps list by running the script with the `-RunAppsListGenerator` parameter as explained [here](https://github.com/Raphire/Win11Debloat/wiki/App-Removal#generating-a-custom-apps-list). |
|       -RemoveCommApps        | Remove the Mail, Calendar, and People apps.                                                                                                                                                                                                                                                                                                  |
|      -RemoveW11Outlook       | Remove the new Outlook for Windows app.                                                                                                                                                                                                                                                                                                      |
|      -RemoveGamingApps       | Remove the Xbox App and Xbox Gamebar.                                                                                                                                                                                                                                                                                                        |
|        -RemoveHPApps         | Remove preinstalled HP apps.                                                                                                                                                                                                                                                                                                                 |

**Gaming apps**

<details>
  <summary>Click to see what apps are removed when using the `-RemoveGamingApps` parameter</summary>
  <blockquote>

    - Microsoft.GamingApp (Modern Xbox Gaming App, required for installing some games)
    - Microsoft.XboxGameOverlay (Game overlay, required for some games)
    - Microsoft.XboxGamingOverlay (Game overlay, required for some games)
</blockquote>
</details>

<b id="hp-apps">HP apps</b>

<details>
  <summary>Click to see what apps are removed when using the `-RemoveHPApps` parameter</summary>
  <blockquote>

    - AD2F1837.HPAIExperienceCenter
    - AD2F1837.HPConnectedMusic
    - AD2F1837.HPConnectedPhotopoweredbySnapfish
    - AD2F1837.HPDesktopSupportUtilities
    - AD2F1837.HPEasyClean
    - AD2F1837.HPFileViewer
    - AD2F1837.HPJumpStarts
    - AD2F1837.HPPCHardwareDiagnosticsWindows
    - AD2F1837.HPPowerManager
    - AD2F1837.HPPrinterControl
    - AD2F1837.HPPrivacySettings
    - AD2F1837.HPQuickDrop
    - AD2F1837.HPQuickTouch
    - AD2F1837.HPRegistration
    - AD2F1837.HPSupportAssistant
    - AD2F1837.HPSureShieldAI
    - AD2F1837.HPSystemInformation
    - AD2F1837.HPWelcome
    - AD2F1837.HPWorkWell
    - AD2F1837.myHP
</blockquote>
</details>

### App Selection Interface

When running the script in CLI mode (e.g. launching the script with `-CLI` parameter) you have the option to select what apps to remove via the app selection interface. As shown below, you'll be greeted with an interface where you can select any apps that you want to remove. All apps that the script would normally remove are selected by default, but you can easily select/deselect all with the tickbox at the top. If you only want to see apps that are installed, you can tick the option `Only show installed apps` in the bottom right.

<img alt="image" src="https://github.com/user-attachments/assets/d14f073b-8966-47c6-a142-ec5ffe33d0d2" />

#### Generating a custom apps list

Any time you use the app selection interface, the script will generate a `CustomAppsList` file. Win11Debloat can use this file the next time you run the script to remove the same set of apps without needing to select them again. This makes it easy to apply your preferred app removals consistently across multiple machines. It’s also handy if you want to run the script regularly to keep your system clean.

> [!NOTE]
> The `CustomAppsList` file is saved to the root folder of the script. If you used the Quick method to launch the script, this file can be found at `%temp%\Win11Debloat`

If you wish to generate your `CustomAppsList` file without actually removing any apps, you can simply launch the script with the `-RunAppsListGenerator` parameter.

Example: 
```Powershell
& ([scriptblock]::Create((irm "https://debloat.raphi.re/"))) -RunAppsListGenerator
```

#### Using your custom apps list

To remove your custom selection of apps (again) you can run the script with the `-RemoveAppsCustom` parameter. 

Example:
```Powershell
& ([scriptblock]::Create((irm "https://debloat.raphi.re/"))) -RemoveAppsCustom
```

Please refer to the [section above](#app-removal-via-cli) for more information about using parameters.