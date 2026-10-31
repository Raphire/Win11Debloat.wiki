Win11Debloat's **Default Mode** allows you to quickly and easily apply the changes that are recommended for most people. This includes removing many annoying distractions, disabling telemetry and tracking and optionally uninstalling a wide range of apps.

You can apply the default settings quickly by selecting **Default Mode** in the menu, or in the **Custom Setup** by ticking the **Default apps** and **Default settings** options under the **Quick Select** menu. You can even bypass the graphical interface all together by running the script with either the `-RunDefaults` or `-RunDefaultsLite` parameter. Using the `-RunDefaults` parameter will apply the default settings and remove the default selection of apps. While using the `-RunDefaultsLite` parameter will apply the default settings without removing any apps. Example:
```Powershell
& ([scriptblock]::Create((irm "https://debloat.raphi.re/"))) -RunDefaults
```

## Default tweaks

> [!TIP]
> You can modify the default settings by editing the `DefaultSettings.json` in the `Config` folder. Click [here](https://github.com/Raphire/Win11Debloat/wiki/Default-Settings#changing-the-default-settings) for more info.

- Create a system restore point
- Disable telemetry, tracking & targeted ads
- Disable tips, tricks & suggested content throughout Windows
- Disable ads, suggestions and newsfeed in Edge
- Disable tips & tricks on the lock screen
- Disable Bing web search & Copilot integration in search
- Disable Microsoft Store app suggestions in search (Requires Windows build >= 22621)
- Disable Microsoft Copilot (Requires Windows build >= 22621)
- Disable Windows Recall (Requires Windows build >= 22621)
- Disable Click To Do, AI text & image analysis (Requires Windows build >= 22621)
- Prevent AI service from starting automatically (Requires Windows build >= 22621)
- Disable widgets on the taskbar & lock screen
- Hide Chat (meet now) icon on the taskbar (Requires Windows build <= 22621)
- Show file extensions for known file types
- Hide '3D objects' folder under 'This PC' (Requires Windows build <= 21999)
- Disable Modern Standby network connectivity (Requires Windows build >= 22000)

## Default app selection

> [!TIP]
> You can change Win11Debloat's default app selection by modifying the `Apps.json` file. Click [here](https://github.com/Raphire/Win11Debloat/wiki/Default-Settings#changing-the-default-app-selection) for more details.

### Microsoft Apps

| Name | Description | App ID |
| --- | --- | --- |
| 3D Builder | Basic 3D modeling software (discontinued) | Microsoft.3DBuilder |
| 3D Viewer | Viewer for 3D models (discontinued) | Microsoft.Microsoft3DViewer |
| Clock | App for alarms, timers, stopwatch, and focus sessions | Microsoft.WindowsAlarms |
| Copilot+ AI Hub | Explore AI features and apps for Copilot+ PCs | Microsoft.Windows.AIHub |
| Cortana | Microsoft Cortana voice assistant (discontinued) | Microsoft.549981C3F5F10 |
| Dev Home | Developer dashboard and tool configuration utility (discontinued) | Microsoft.Windows.DevHome |
| Family | App for managing family screen time, content filters, and activity reports | MicrosoftCorporationII.MicrosoftFamily |
| Feedback Hub | App for providing feedback to Microsoft on Windows | Microsoft.WindowsFeedbackHub |
| Journal | Take handwritten notes and draw sketches with a digital pen | Microsoft.MicrosoftJournal |
| Maps | Maps and navigation app (discontinued) | Microsoft.WindowsMaps |
| Microsoft 365 Copilot | AI chat, content creation, file search, and access to Microsoft 365 apps | Microsoft.MicrosoftOfficeHub |
| Microsoft Clipchamp | Create and edit videos with trimming, captions, and audio | Clipchamp.Clipchamp |
| Microsoft Teams (New) | Chat, calls, and meetings for work, school, and personal accounts | MSTeams |
| Microsoft Teams (Old) | Legacy Teams client for personal chats and calls | MicrosoftTeams |
| Microsoft To Do | To-do list and task management app | Microsoft.Todos |
| Microsoft Translator | Translation app from Microsoft (discontinued) | Microsoft.BingTranslator |
| Mixed Reality Portal | Portal for Windows Mixed Reality headsets (deprecated) | Microsoft.MixedReality.Portal |
| Mobile Plans | Choose a mobile data plan for a compatible PC with a supported SIM | Microsoft.OneConnect |
| Money | Finance news and tracking app from Microsoft | Microsoft.BingFinance |
| Movies & TV | App for playing purchased video content (new rentals and purchases have been discontinued) | Microsoft.ZuneVideo |
| MSN Food & Drink | Recipes and food news (discontinued) | Microsoft.BingFoodAndDrink |
| MSN Health & Fitness | Health and fitness tracking/news (discontinued) | Microsoft.BingHealthAndFitness |
| MSN Sports | Sports news and scores (discontinued) | Microsoft.BingSports |
| MSN Travel | Travel planning and news (discontinued) | Microsoft.BingTravel |
| Network Speed Test | Measure download and upload speeds and network latency | Microsoft.NetworkSpeedTest |
| News | Personalized news feeds and breaking-news alerts | Microsoft.BingNews |
| OneNote for Windows 10 | Digital note-taking app (Universal Windows Platform version; discontinued) | Microsoft.Office.OneNote |
| Operator messages | Receive data-plan and billing SMS on cellular-capable PCs; cannot send messages | Microsoft.Messaging |
| PC Manager | Microsoft PC Manager system cleanup and optimization tool (often preinstalled) | Microsoft.PCManager, Microsoft.MicrosoftPCManager |
| Power Automate | Automate repetitive PC tasks with desktop workflows | Microsoft.PowerAutomateDesktop |
| Power BI | Business analytics service client (discontinued) | Microsoft.MicrosoftPowerBIForWindows |
| Print 3D | Prepare 3D models for printing (deprecated) | Microsoft.Print3D |
| Quick Assist | Screen sharing and remote control for PC troubleshooting | MicrosoftCorporationII.QuickAssist |
| Skype | Skype communication app, Universal Windows Platform version (discontinued) | Microsoft.SkypeApp |
| Solitaire & Casual Games | Collection of solitaire card games | Microsoft.MicrosoftSolitaireCollection |
| Sound Recorder | Record and play audio from a microphone | Microsoft.WindowsSoundRecorder |
| Sticky Notes | Create desktop notes and sync them across devices | Microsoft.MicrosoftStickyNotes |
| Sway | Create and share interactive presentations, reports, and stories | Microsoft.Office.Sway |
| Tips | Tips and guides for using Windows features (deprecated) | Microsoft.Getstarted |
| Weather | Weather forecast app from Microsoft | Microsoft.BingWeather |
| Xbox Console Companion | Old Xbox Console Companion App (discontinued) | Microsoft.XboxApp |

### Third-party Apps

| Name | Description | App ID |
| --- | --- | --- |
| ACG Player | Play local audio and video with subtitles and DLNA streaming | ACGMediaPlayer |
| Actipro apps (Code Writer) | Actipro apps, including the Code Writer text and code editor | ActiproSoftwareLLC |
| Adobe Express Photos | Edit photos, remove objects and backgrounds, and annotate screenshots | AdobeSystemsIncorporated.AdobePhotoshopExpress |
| Amazon | Amazon shopping app | Amazon.com.Amazon |
| Asphalt 8: Airborne | Arcade racing with cars, motorcycles, and multiplayer races | Asphalt8Airborne |
| Autodesk SketchBook | Legacy Autodesk drawing and sketching app (discontinued) | AutodeskSketchBook |
| Bubble Witch 3 Saga | Bubble-shooting puzzle game with magical challenges | king.com.BubbleWitch3Saga |
| Caesars Casino - Casino Slots Game | Casino slot machine game | CaesarsSlotsFreeCasino |
| Candy Crush Saga | Match-three candy puzzle game | king.com.CandyCrushSaga |
| Candy Crush Soda Saga | Match-three candy puzzles with soda-themed levels and game modes | king.com.CandyCrushSodaSaga |
| Cooking Fever | Cooking and restaurant time-management game | COOKINGFEVER |
| CyberLink Media Suite | Multimedia software suite (often preinstalled by OEMs) | CyberLinkMediaSuiteEssentials |
| Disney Magic Kingdoms | Disney theme park building game | DisneyMagicKingdoms |
| Disney+ | Disney+ streaming service app | Disney.37853FC22B2CE |
| Drawboard PDF | View, edit, and annotate PDF documents with a pen, touch, or mouse | DrawboardPDF |
| Duolingo | Language learning app | Duolingo-LearnLanguagesforFree |
| Facebook | Facebook social media app | FACEBOOK.FACEBOOK |
| FarmVille 2: Country Escape | Farming simulation game | FarmVille2CountryEscape |
| Flipboard | News and social network aggregator styled as a magazine | Flipboard |
| Hidden City: Hidden Object Adventure | Hidden object puzzle adventure game | HiddenCity |
| Hulu | Hulu streaming service app | HULULLC.HULUPLUS |
| iHeart: Radio, Music, Podcasts | Stream live radio, music, and podcasts | iHeartRadio |
| Instagram | Instagram social media app | Facebook.Instagram |
| LinkedIn | LinkedIn professional networking app | LinkedInforWindows |
| March of Empires | Strategy game | MarchofEmpires |
| Microsoft Copilot | AI assistant for answering questions, drafting text, and generating images | XP9CXNGPPJ97XX |
| Netflix | Netflix streaming service app | 4DF9E0F8.Netflix |
| NYT Crossword | New York Times crossword puzzle app | NYTCrossword |
| One Calendar | View and manage calendars from multiple accounts in one place | OneCalendar |
| Pandora | Pandora music streaming app | PandoraMediaInc |
| Phototastic Collage | Photo collage creation app | PhototasticCollage |
| Picsart - Photo Studio | Photo editing and creative app | PicsArt-PhotoStudio |
| Polarr Pro Photo Editor | Edit photos with filters, color adjustments, and selective masks | PolarrPhotoEditorAcademicEdition |
| Prime Video | Amazon Prime Video streaming service app | AmazonVideo.PrimeVideo |
| Royal Revolt! / Royal Revolt 2 | Lead troops and cast spells to conquer castles in action strategy battles | flaregamesGmbH.RoyalRevolt |
| Samsung Live Wallpaper | Static and animated wallpapers for Samsung Galaxy Books | Sidia.LiveWallpaper |
| Sling TV | Live TV streaming service app | SlingTV |
| Spotify | Stream music and podcasts and manage playlists | SpotifyAB.SpotifyMusic |
| TikTok | TikTok short-form video app | BytedancePte.Ltd.TikTok |
| TuneIn Radio | Stream live radio, sports, news, and podcasts | TuneInRadio |
| WinZip Universal | File compression and extraction utility (Universal Windows Platform version) | WinZipUniversal |

## Changing the default settings

> [!IMPORTANT]
> Editing the `DefaultSettings.json` file requires that you have the script downloaded locally. This method will not work if you use the [quick method](https://github.com/Raphire/Win11Debloat#quick-method) to automatically download & launch the script for you.

The default settings used by the script are defined in the `DefaultSettings.json` file that is found in the `Config` folder. You can edit what features are included by editing the `Value` that corresponds with the setting you want to change. A value of `true` means the setting will be applied, a value of `false` ensures that setting will NOT be applied.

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

For a full list of all supported settings, please refer to the `Features.json` file found [here](https://github.com/Raphire/Win11Debloat/blob/master/Config/Features.json).

## Changing the default app selection

> [!IMPORTANT]
> Editing the `Apps.json` file requires that you have the script downloaded locally. This method will not work if you use the [quick method](https://github.com/Raphire/Win11Debloat#quick-method) to automatically download & launch the script for you.

The `Apps.json` file, which can be found in the `Config` folder, is used by Win11Debloat to determine what apps it can remove and which of those apps are removed by default.

To change what apps are removed as part of the default selection simply open the `Apps.json` file in a program like Notepad or Notepad++. Then look for the app(s) that you wish to change. If you want the app to be removed as part of the default, ensure that the `SelectedByDefault` field has a value of `true`. If you don't want the app to be removed by default, set the value of the `SelectedByDefault` field to `false` instead.
