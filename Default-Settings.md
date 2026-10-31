Win11Debloat's **Default Mode** allows you to quickly and easily apply the changes that are recommended for most people. This includes removing many annoying distractions, disabling telemetry and tracking and optionally uninstalling a wide range of apps.

You can apply the default settings quickly by selecting **Default Mode** in the menu, or in the **Custom Setup** by ticking the **Default apps** and **Default settings** options under the **Quick Select** menu. You can even bypass the graphical interface all together by running the script with either the `-RunDefaults` or `-RunDefaultsLite` parameter. Using the `-RunDefaults` parameter will apply the default settings and remove the default selection of apps. While using the `-RunDefaultsLite` parameter will apply the default settings without removing any apps. Example:
```Powershell
& ([scriptblock]::Create((irm "https://debloat.raphi.re/"))) -RunDefaults
```
  
## Default tweaks

> [!TIP]
> You can modify the default settings by editing the `DefaultSettings.json` in the `Config` folder. Click [here](https://github.com/Raphire/Win11Debloat/wiki/Default-Settings#changing-the-default-settings) for more info.

- Disable telemetry, diagnostic data, activity history, app-launch tracking & targeted ads.
- Disable tips, tricks, suggestions & ads across Windows.
- Disable ads, suggestions and the MSN news feed in Microsoft Edge.
- Disable & remove Bing web search, Bing AI and Cortana from Windows search.
- Disable Microsoft Store app suggestions in Windows search. (W11 only)
- Disable & remove Microsoft Copilot.
- Disable Windows Recall. (W11 only)
- Disable Click to Do, AI text & image analysis tool. (W11 only)
- Prevent AI service (WSAIFabricSvc) from starting automatically. (W11 only)
- Disable widgets on the taskbar & lockscreen.
- Hide the Chat (meet now) icon from the taskbar. (W10 only)
- Disable the Drag Tray for sharing & moving files. (W11 only)
- Show file extensions for known file types.
- Hide the 3D objects folder under 'This pc' from File Explorer. (W10 only)
- Disable network connectivity during Modern Standby to reduce battery drain, if supported. (W11 only)

## Default app selection

> [!TIP]
> You can change Win11Debloat's default app selection by modifying the `Apps.json` file. Click [here](https://github.com/Raphire/Win11Debloat/wiki/Default-Settings#changing-the-default-app-selection) for more details.

### Microsoft Apps

| Name | Description | App ID |
| --- | --- | --- |
| Clipchamp.Clipchamp |  | Clipchamp.Clipchamp |
| Microsoft.3DBuilder |  | Microsoft.3DBuilder |
| Microsoft.549981C3F5F10 |  | Microsoft.549981C3F5F10 |
| Microsoft.BingFinance |  | Microsoft.BingFinance |
| Microsoft.BingFoodAndDrink |  | Microsoft.BingFoodAndDrink |
| Microsoft.BingHealthAndFitness |  | Microsoft.BingHealthAndFitness |
| Microsoft.BingNews |  | Microsoft.BingNews |
| Microsoft.BingSports |  | Microsoft.BingSports |
| Microsoft.BingTranslator |  | Microsoft.BingTranslator |
| Microsoft.BingTravel |  | Microsoft.BingTravel |
| Microsoft.BingWeather |  | Microsoft.BingWeather |
| Microsoft.Getstarted |  | Microsoft.Getstarted |
| Microsoft.Messaging |  | Microsoft.Messaging |
| Microsoft.Microsoft3DViewer |  | Microsoft.Microsoft3DViewer |
| Microsoft.MicrosoftJournal |  | Microsoft.MicrosoftJournal |
| Microsoft.MicrosoftOfficeHub |  | Microsoft.MicrosoftOfficeHub |
| Microsoft.MicrosoftPowerBIForWindows |  | Microsoft.MicrosoftPowerBIForWindows |
| Microsoft.MicrosoftSolitaireCollection |  | Microsoft.MicrosoftSolitaireCollection |
| Microsoft.MicrosoftStickyNotes |  | Microsoft.MicrosoftStickyNotes |
| Microsoft.MixedReality.Portal |  | Microsoft.MixedReality.Portal |
| Microsoft.NetworkSpeedTest |  | Microsoft.NetworkSpeedTest |
| Microsoft.Office.OneNote |  | Microsoft.Office.OneNote |
| Microsoft.Office.Sway |  | Microsoft.Office.Sway |
| Microsoft.OneConnect |  | Microsoft.OneConnect |
| Microsoft.PCManager, Microsoft.MicrosoftPCManager |  | Microsoft.PCManager, Microsoft.MicrosoftPCManager |
| Microsoft.PowerAutomateDesktop |  | Microsoft.PowerAutomateDesktop |
| Microsoft.Print3D |  | Microsoft.Print3D |
| Microsoft.SkypeApp |  | Microsoft.SkypeApp |
| Microsoft.Todos |  | Microsoft.Todos |
| Microsoft.Windows.AIHub |  | Microsoft.Windows.AIHub |
| Microsoft.Windows.DevHome |  | Microsoft.Windows.DevHome |
| Microsoft.WindowsAlarms |  | Microsoft.WindowsAlarms |
| Microsoft.WindowsFeedbackHub |  | Microsoft.WindowsFeedbackHub |
| Microsoft.WindowsMaps |  | Microsoft.WindowsMaps |
| Microsoft.WindowsSoundRecorder |  | Microsoft.WindowsSoundRecorder |
| Microsoft.XboxApp |  | Microsoft.XboxApp |
| Microsoft.ZuneVideo |  | Microsoft.ZuneVideo |
| MicrosoftCorporationII.MicrosoftFamily |  | MicrosoftCorporationII.MicrosoftFamily |
| MicrosoftCorporationII.QuickAssist |  | MicrosoftCorporationII.QuickAssist |
| MicrosoftTeams |  | MicrosoftTeams |
| MSTeams |  | MSTeams |

### Third-party Apps

| Name | Description | App ID |
| --- | --- | --- |
| 4DF9E0F8.Netflix |  | 4DF9E0F8.Netflix |
| ACGMediaPlayer |  | ACGMediaPlayer |
| ActiproSoftwareLLC |  | ActiproSoftwareLLC |
| AdobeSystemsIncorporated.AdobePhotoshopExpress |  | AdobeSystemsIncorporated.AdobePhotoshopExpress |
| Amazon.com.Amazon |  | Amazon.com.Amazon |
| AmazonVideo.PrimeVideo |  | AmazonVideo.PrimeVideo |
| Asphalt8Airborne |  | Asphalt8Airborne |
| AutodeskSketchBook |  | AutodeskSketchBook |
| BytedancePte.Ltd.TikTok |  | BytedancePte.Ltd.TikTok |
| CaesarsSlotsFreeCasino |  | CaesarsSlotsFreeCasino |
| COOKINGFEVER |  | COOKINGFEVER |
| CyberLinkMediaSuiteEssentials |  | CyberLinkMediaSuiteEssentials |
| Disney.37853FC22B2CE |  | Disney.37853FC22B2CE |
| DisneyMagicKingdoms |  | DisneyMagicKingdoms |
| DrawboardPDF |  | DrawboardPDF |
| Duolingo-LearnLanguagesforFree |  | Duolingo-LearnLanguagesforFree |
| FACEBOOK.FACEBOOK |  | FACEBOOK.FACEBOOK |
| Facebook.Instagram |  | Facebook.Instagram |
| FarmVille2CountryEscape |  | FarmVille2CountryEscape |
| flaregamesGmbH.RoyalRevolt |  | flaregamesGmbH.RoyalRevolt |
| Flipboard |  | Flipboard |
| HiddenCity |  | HiddenCity |
| HULULLC.HULUPLUS |  | HULULLC.HULUPLUS |
| iHeartRadio |  | iHeartRadio |
| king.com.BubbleWitch3Saga |  | king.com.BubbleWitch3Saga |
| king.com.CandyCrushSaga |  | king.com.CandyCrushSaga |
| king.com.CandyCrushSodaSaga |  | king.com.CandyCrushSodaSaga |
| LinkedInforWindows |  | LinkedInforWindows |
| MarchofEmpires |  | MarchofEmpires |
| NYTCrossword |  | NYTCrossword |
| OneCalendar |  | OneCalendar |
| PandoraMediaInc |  | PandoraMediaInc |
| PhototasticCollage |  | PhototasticCollage |
| PicsArt-PhotoStudio |  | PicsArt-PhotoStudio |
| PolarrPhotoEditorAcademicEdition |  | PolarrPhotoEditorAcademicEdition |
| Sidia.LiveWallpaper |  | Sidia.LiveWallpaper |
| SlingTV |  | SlingTV |
| SpotifyAB.SpotifyMusic |  | SpotifyAB.SpotifyMusic |
| TuneInRadio |  | TuneInRadio |
| WinZipUniversal |  | WinZipUniversal |
| XP9CXNGPPJ97XX |  | XP9CXNGPPJ97XX |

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

For a full list of all supported settings, please refer to the `Features.json` file found [here](https://github.com/Raphire/Win11Debloat/blob/master/Assets/Features.json). 

## Changing the default app selection

> [!IMPORTANT]
> Editing the `Apps.json` file requires that you have the script downloaded locally. This method will not work if you use the [quick method](https://github.com/Raphire/Win11Debloat#quick-method) to automatically download & launch the script for you.

The `Apps.json` file, which can be found in the `Config` folder, is used by Win11Debloat to determine what apps it can remove and which of those apps are removed by default.

To change what apps are removed as part of the default selection simply open the `Apps.json` file in a program like Notepad or Notepad++. Then look for the app(s) that you wish to change. If you want the app to be removed as part of the default, ensure that the `SelectedByDefault` field has a value of `true`. If you don't want the app to be removed by default, set the value of the `SelectedByDefault` field to `false` instead.
