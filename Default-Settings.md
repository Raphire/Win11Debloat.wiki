Win11Debloat's default mode allows you to quickly and easily apply the changes that are recommended for most people. This includes uninstalling apps that most would consider bloatware, removing many annoying distractions and disabling telemetry and tracking. To apply the default settings, launch the script as you normally would and select option `1` in the script menu. Alternatively, you can launch the script with the `-RunDefaults` parameter to immediately run the defaults without going through the menu. Example:

```Powershell
& ([scriptblock]::Create((irm "https://debloat.raphi.re/"))) -RunDefaults
```
  
## Changes included in the default mode
- Remove the default selection of bloatware apps. (See below for full list)
- Disable telemetry, diagnostic data, activity history, app-launch tracking & targeted ads.
- Disable tips, tricks, suggestions and ads in start, settings, notifications, File Explorer, and on the lockscreen.
- Disable ads, suggestions and the MSN news feed in Microsoft Edge.
- Disable & remove Bing web search, Bing AI and Cortana from Windows search.
- Disable & remove Microsoft Copilot. (W11 only)
- Disable Windows Recall snapshots. (W11 only)
- Disable Fast Start-up to ensure a full shutdown.
- Disable network connectivity during Modern Standby to reduce battery drain. (W11 only)
- Show file extensions for known file types.
- Hide the 3D objects folder under 'This pc' from File Explorer. (W10 only)
- Disable widgets on the taskbar & lockscreen.
- Hide the Chat (meet now) icon from the taskbar.

## Apps that are removed as part of the default mode

### Microsoft apps
- Clipchamp.Clipchamp  
- Microsoft.3DBuilder  
- Microsoft.549981C3F5F10 (Cortana app)
- Microsoft.BingFinance  
- Microsoft.BingFoodAndDrink 
- Microsoft.BingHealthAndFitness
- Microsoft.BingNews  
- Microsoft.BingSearch<sup>1</sup> (Bing web search in Windows)
- Microsoft.BingSports  
- Microsoft.BingTranslator  
- Microsoft.BingTravel   
- Microsoft.BingWeather  
- Microsoft.Copilot
- Microsoft.Getstarted (Cannot be uninstalled in Windows 11)
- Microsoft.Messaging  
- Microsoft.Microsoft3DViewer  
- Microsoft.MicrosoftJournal
- Microsoft.MicrosoftOfficeHub  
- Microsoft.MicrosoftPowerBIForWindows  
- Microsoft.MicrosoftSolitaireCollection  
- Microsoft.MicrosoftStickyNotes  
- Microsoft.MixedReality.Portal  
- Microsoft.NetworkSpeedTest  
- Microsoft.News  
- Microsoft.Office.OneNote (Discontinued UWP version only, does not remove new MS365 versions)
- Microsoft.Office.Sway  
- Microsoft.OneConnect  
- Microsoft.Print3D  
- Microsoft.StartExperiencesApp<sup>2</sup> (Widgets app)
- Microsoft.SkypeApp  
- Microsoft.Todos  
- Microsoft.WindowsAlarms  
- Microsoft.WindowsFeedbackHub  
- Microsoft.WindowsMaps  
- Microsoft.WindowsSoundRecorder  
- Microsoft.XboxApp (Old Xbox Console Companion App, no longer supported)
- Microsoft.ZuneVideo  
- MicrosoftCorporationII.MicrosoftFamily (Microsoft Family Safety)
- MicrosoftCorporationII.QuickAssist (Remote assistance tool)
- MicrosoftTeams (Old personal version of MS Teams from the MS Store)
- MSTeams (New MS Teams app)

### Third party apps
- ACGMediaPlayer  
- ActiproSoftwareLLC  
- AdobeSystemsIncorporated.AdobePhotoshopExpress  
- Amazon.com.Amazon  
- AmazonVideo.PrimeVideo
- Asphalt8Airborne   
- AutodeskSketchBook  
- CaesarsSlotsFreeCasino  
- COOKINGFEVER  
- CyberLinkMediaSuiteEssentials  
- DisneyMagicKingdoms  
- Disney 
- DrawboardPDF  
- Duolingo-LearnLanguagesforFree  
- EclipseManager  
- Facebook  
- FarmVille2CountryEscape  
- fitbit  
- Flipboard  
- HiddenCity  
- HULULLC.HULUPLUS  
- iHeartRadio  
- Instagram
- king.com.BubbleWitch3Saga  
- king.com.CandyCrushSaga  
- king.com.CandyCrushSodaSaga  
- LinkedInforWindows  
- MarchofEmpires  
- Netflix  
- NYTCrossword  
- OneCalendar  
- PandoraMediaInc  
- PhototasticCollage  
- PicsArt-PhotoStudio  
- Plex  
- PolarrPhotoEditorAcademicEdition  
- Royal Revolt  
- Shazam  
- Sidia.LiveWallpaper  
- SlingTV  
- Spotify  
- TikTok
- TuneInRadio  
- Twitter  
- Viber  
- WinZipUniversal  
- Wunderlist  
- XING

<sup>1</sup> Removed when disabling Bing web search, Bing AI and Cortana from Windows search<br>
<sup>2</sup> Removed when disabling widgets on the taskbar & lockscreen