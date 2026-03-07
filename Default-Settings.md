Win11Debloat's default settings allow you to quickly and easily apply the changes that are recommended for most people. This includes removing many annoying distractions, disabling telemetry and tracking and optionally uninstalling a wide range of apps.

To quickly apply the default settings, you can launch the script with either the `-RunDefaults` or `-RunDefaultsLite` parameter. Using the `-RunDefaults` parameter will apply the default settings and remove the default selection of apps. While using the `-RunDefaultsLite` parameter will apply the default settings without removing any apps. Example:
```Powershell
& ([scriptblock]::Create((irm "https://debloat.raphi.re/"))) -RunDefaults
```
  
## Default settings

> [!TIP]
> You can modify the default settings by editing the `DefaultSettings.json` in the script root folder. Click [here](https://github.com/Raphire/Win11Debloat/wiki/Default-Settings#changing-the-default-settings) for more info.

- Disable telemetry, diagnostic data, activity history, app-launch tracking & targeted ads.
- Disable tips, tricks, suggestions & ads across Windows.
- Disable ads, suggestions and the MSN news feed in Microsoft Edge.
- Disable & remove Bing web search, Bing AI and Cortana from Windows search.
- Disable Microsoft Store app suggestions in Windows search. (W11 only)
- Disable Search Highlights (dynamic/branded content) in the taskbar search box. (W11 only)
- Disable & remove Microsoft Copilot.
- Disable Windows Recall. (W11 only)
- Disable Click to Do, AI text & image analysis tool. (W11 only)
- Prevent AI service (WSAIFabricSvc) from starting automatically. (W11 only)
- Disable widgets on the taskbar & lockscreen.
- Hide the Chat (meet now) icon from the taskbar. (W10 only)
- Disable the Drag Tray for sharing & moving files. (W11 only)
- Show file extensions for known file types.
- Disable Fast Start-up to ensure a full shutdown.
- Hide the 3D objects folder under 'This pc' from File Explorer. (W10 only)
- Disable network connectivity during Modern Standby to reduce battery drain, if supported. (W11 only)

## Default app selection

> [!TIP]
> You can change Win11Debloat's default app selection by modifying the `Apps.json` file. Click [here](https://github.com/Raphire/Win11Debloat/wiki/Default-Settings#changing-the-default-app-selection) for more details.

### Microsoft Apps

| Name | Description | App ID |
| --- | --- | --- |
| 3D Builder | Basic 3D modeling software | Microsoft.3DBuilder |
| 3D Viewer | Viewer for 3D models | Microsoft.Microsoft3DViewer |
| Alarms & Clock | Alarms & Clock app | Microsoft.WindowsAlarms |
| Bing Finance | Finance news and tracking via Bing (Discontinued) | Microsoft.BingFinance |
| Bing Food And Drink | Recipes and food news via Bing (Discontinued) | Microsoft.BingFoodAndDrink |
| Bing Health And Fitness | Health and fitness tracking/news via Bing (Discontinued) | Microsoft.BingHealthAndFitness |
| Bing News | News aggregator via Bing (Replaced by Microsoft News/Start) | Microsoft.BingNews |
| Bing Sports | Sports news and scores via Bing (Discontinued) | Microsoft.BingSports |
| Bing Translator | Translation service via Bing | Microsoft.BingTranslator |
| Bing Travel | Travel planning and news via Bing (Discontinued) | Microsoft.BingTravel |
| Bing Weather | Weather forecast via Bing | Microsoft.BingWeather |
| Clipchamp | Video editor from Microsoft | Clipchamp.Clipchamp |
| Copilot | AI assistant integrated into Windows | Microsoft.Copilot |
| Copilot+ AI Hub | Copilot+ AI Hub app (Windows 11 24H2+) | Microsoft.Windows.AIHub |
| Cortana | Microsoft Cortana voice assistant (Discontinued) | Microsoft.549981C3F5F10 |
| Dev Home | Developer dashboard and tool configuration utility (Discontinued) | Microsoft.Windows.DevHome |
| Family Safety | Family Safety App for managing family accounts and settings | MicrosoftCorporationII.MicrosoftFamily |
| Feedback Hub | App for providing feedback to Microsoft on Windows | Microsoft.WindowsFeedbackHub |
| Get Started | Tips and introductory guide for Windows (Cannot be uninstalled in Windows 11) | Microsoft.Getstarted |
| Messaging | Messaging app, often integrates with Skype (Largely deprecated) | Microsoft.Messaging |
| Microsoft Journal | Digital note-taking app optimized for pen input | Microsoft.MicrosoftJournal |
| Microsoft News | News aggregator (Replaced Bing News, now part of Microsoft Start) | Microsoft.News |
| Microsoft PC Manager | Microsoft PC Manager system cleanup and optimization tool (often preinstalled) | Microsoft.PCManager |
| Microsoft Teams (New) | New Microsoft Teams app (Work/School or Personal) | MSTeams |
| Microsoft Teams (Old) | Old Microsoft Teams personal (MS Store version) | MicrosoftTeams |
| Microsoft To Do | To-do list and task management app | Microsoft.Todos |
| Mixed Reality Portal | Portal for Windows Mixed Reality headsets | Microsoft.MixedReality.Portal |
| Movies & TV | Movies & TV app for renting/buying/playing video content (Rebranded as "Films & TV") | Microsoft.ZuneVideo |
| Network Speed Test | Internet connection speed test utility | Microsoft.NetworkSpeedTest |
| Office Hub | Hub to access Microsoft Office apps and documents (Precursor to Microsoft 365 app) | Microsoft.MicrosoftOfficeHub |
| One Connect | Mobile Operator management app (Replaced by Mobile Plans) | Microsoft.OneConnect |
| OneNote | Digital note-taking app (Universal Windows Platform version) | Microsoft.Office.OneNote |
| Power Automate | Desktop automation tool (RPA) | Microsoft.PowerAutomateDesktop |
| Power BI | Business analytics service client | Microsoft.MicrosoftPowerBIForWindows |
| Print 3D | 3D printing preparation software | Microsoft.Print3D |
| Quick Assist | Remote assistance tool | MicrosoftCorporationII.QuickAssist |
| Skype (UWP) | Skype communication app, Universal Windows Platform version (Discontinued) | Microsoft.SkypeApp |
| Solitaire Collection | Collection of solitaire card games | Microsoft.MicrosoftSolitaireCollection |
| Sound Recorder | Basic audio recording app | Microsoft.WindowsSoundRecorder |
| Sticky Notes | Digital sticky notes app (Deprecated & replaced by OneNote) | Microsoft.MicrosoftStickyNotes |
| Sway | Presentation and storytelling app | Microsoft.Office.Sway |
| Windows Maps | Mapping and navigation app | Microsoft.WindowsMaps |
| Xbox Console Companion | Old Xbox Console Companion App (Discontinued) | Microsoft.XboxApp |

### Third-party Apps

| Name | Description | App ID |
| --- | --- | --- |
| ACG Media Player | Media player app | ACGMediaPlayer |
| Actipro Software | Potentially UI controls or software components, often bundled by OEMs | ActiproSoftwareLLC |
| Adobe Photoshop Express | Basic photo editing app from Adobe | AdobeSystemsIncorporated.AdobePhotoshopExpress |
| Amazon | Amazon shopping app | Amazon.com.Amazon |
| Asphalt 8 | Racing game | Asphalt8Airborne |
| Autodesk SketchBook | Digital drawing and sketching app | AutodeskSketchBook |
| Bubble Witch 3 | Puzzle game from King | king.com.BubbleWitch3Saga |
| Caesars Slots | Casino slot machine game | CaesarsSlotsFreeCasino |
| Candy Crush Saga | Puzzle game from King | king.com.CandyCrushSaga |
| Candy Crush Soda | Puzzle game from King | king.com.CandyCrushSodaSaga |
| Cooking Fever | Restaurant simulation game | COOKINGFEVER |
| CyberLink Media Suite | Multimedia software suite (often preinstalled by OEMs) | CyberLinkMediaSuiteEssentials |
| Disney | General Disney content app (may vary by region/OEM, often Disney+) | Disney |
| Disney Magic Kingdoms | Disney theme park building game | DisneyMagicKingdoms |
| Drawboard PDF | PDF viewing and annotation app, often focused on pen input | DrawboardPDF |
| Duolingo | Language learning app | Duolingo-LearnLanguagesforFree |
| Eclipse Manager | Often related to specific OEM software or utilities (e.g., for managing screen settings) | EclipseManager |
| Facebook | Facebook social media app | Facebook |
| FarmVille 2 | Farming simulation game | FarmVille2CountryEscape |
| Fitbit | Fitbit activity tracker companion app | fitbit |
| Flipboard | News and social network aggregator styled as a magazine | Flipboard |
| Hidden City | Hidden object puzzle adventure game | HiddenCity |
| Hulu | Hulu streaming service app | HULULLC.HULUPLUS |
| iHeartRadio | Internet radio streaming app | iHeartRadio |
| Instagram | Instagram social media app | Instagram |
| LinkedIn | LinkedIn professional networking app | LinkedInforWindows |
| Live Wallpaper | Live wallpaper app | Sidia.LiveWallpaper |
| March of Empires | Strategy game | MarchofEmpires |
| Netflix | Netflix streaming service app | Netflix |
| NYT Crossword | New York Times crossword puzzle app | NYTCrossword |
| One Calendar | Calendar aggregation app | OneCalendar |
| Pandora | Pandora music streaming app | PandoraMediaInc |
| Phototastic Collage | Photo collage creation app | PhototasticCollage |
| PicsArt | Photo editing and creative app | PicsArt-PhotoStudio |
| Plex | Media server and player app | Plex |
| Polarr Photo Editor | Photo editing app (Academic Edition) | PolarrPhotoEditorAcademicEdition |
| Prime Video | Amazon Prime Video streaming service app | AmazonVideo.PrimeVideo |
| Royal Revolt | Tower defense / strategy game | Royal Revolt |
| Shazam | Music identification app | Shazam |
| Sling TV | Live TV streaming service app | SlingTV |
| Spotify | Spotify music streaming app | Spotify |
| TikTok | TikTok short-form video app | TikTok |
| TuneIn Radio | Internet radio streaming app | TuneInRadio |
| Twitter | Twitter (now X) social media app | Twitter |
| Viber | Messaging and calling app | Viber |
| WinZip | File compression and extraction utility (Universal Windows Platform version) | WinZipUniversal |
| Wunderlist | To-do list app (Acquired by Microsoft, functionality moved to Microsoft To Do) | Wunderlist |
| XING | Professional networking platform popular in German-speaking countries | XING |

## Changing the default settings

> [!IMPORTANT]
> Editing the `DefaultSettings.json` file requires that you have the script downloaded locally. This method will not work if you use the [quick method](https://github.com/Raphire/Win11Debloat#quick-method) to automatically download & launch the script for you.

The default settings used by the script are defined in the `DefaultSettings.json` file that is found in the root folder of the script. You can edit what features are included by editing the `Value` that corresponds with the setting you want to change. A value of `true` means the setting will be applied, a value of `false` ensures that setting will NOT be applied.

For example, if you wish to add the settings for aligning the taskbar to the left and enable dark mode, you add the `TaskbarAlignLeft` and `EnableDarkMode` settings to the `DefaultSettings.json` file, with a value of `true`.

This would look something like this:
```
{
    "Version": "1.0",
    "Settings": [
			...
			{
				"Name": "TaskbarAlignLeft",
				"Value": true
			},
			...
			{
				"Name": "EnableDarkMode",
				"Value": true
			}
			...
		]
}
```

For a full list of all supported settings, please refer to the `Features.json` file found [here](https://github.com/Raphire/Win11Debloat/blob/master/Assets/Features.json). 

## Changing the default app selection

> [!IMPORTANT]
> Editing the `Apps.json` file requires that you have the script downloaded locally. This method will not work if you use the [quick method](https://github.com/Raphire/Win11Debloat#quick-method) to automatically download & launch the script for you.

The `Apps.json` file, which can be found in the root directory of the script, is used by Win11Debloat to determine what apps it can remove and which of those apps are removed by default.

To change what apps are removed as part of the default selection simply open the `Apps.json` file in a program like Notepad or Notepad++. Then look for the app(s) that you wish to change. If you want the app to be removed as part of the default, ensure that the `SelectedByDefault` field has a value of `true`. If you don't want the app to be removed by default, set the value of the `SelectedByDefault` field to `false` instead.
