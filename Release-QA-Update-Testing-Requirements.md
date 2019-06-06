## Coverage Requirements
### Release
<table>
<tr>
<td><b>Channels</b></td>
<td>release-localtest, release-cdntest, release</td>
</tr>
<tr>
<td><b>Locales</b></td>
<td>ar, de, en-US, es-ES, fr, ja, ja-JP-mac, ko, pl, pt-PT, ru, tr, vi, zh-CN</td>
</tr>
<tr>
<td><b>Versions</b></td>
<td><= 55.* ⭢ 56.0 ⭢ latest on Windows<br><= 55.* ⭢ 57.0.4 ⭢ latest on Mac OS and Linux<br>>= 56.* ⭢ latest on all platforms</td>
</tr>
<tr>
<td><b>Platforms</b></td>
<td>Windows 10<br>Windows 7<br>Mac OS 10.13<br>Ubuntu 16.04 LTS</td>
</tr>
<tr>
<td><b>Tests</b></td>
<td>manual update<br>background update<br>what's new page</td>
</tr>
</table>

### Beta
<table>
<tr>
<td><b>Channels</b></td>
<td>beta-cdntest, beta</td>
</tr>
<tr>
<td><b>Locales</b></td>
<td>ar, de, en-US, es-ES, fr, ja, ja-JP-mac, ko, pl, pt-PT, ru, tr, vi, zh-CN</td>
</tr>
<tr>
<td><b>Versions</b></td>
<td><= 56.0b2 ⭢ 56.0b3 ⭢ latest<br>>= 56.0b3 ⭢ latest</td>
</tr>
<tr>
<td><b>Platforms</b></td>
<td>Windows 10<br>Windows 7<br>Mac OS 10.13<br>Ubuntu 16.04 LTS</td>
</tr>
<tr>
<td><b>Tests</b></td>
<td>manual update<br>background update</td>
</tr>
</table>

### Developer Edition
<table>
<tr>
<td><b>Channels</b></td>
<td>aurora-cdntest, aurora</td>
</tr>
<tr>
<td><b>Locales</b></td>
<td>ar, de, en-US, es-ES, fr, ja, ja-JP-mac, ko, pl, pt-PT, ru, tr, vi, zh-CN</td>
</tr>
<tr>
<td><b>Versions</b></td>
<td><= 56.0b2 ⭢ 56.0b3 ⭢ latest<br>>= 56.0b3 ⭢ latest</td>
</tr>
<tr>
<td><b>Platforms</b></td>
<td>Windows 10<br>Windows 7<br>Mac OS 10.13<br>Ubuntu 16.04 LTS</td>
</tr>
<tr>
<td><b>Tests</b></td>
<td>manual update<br>background update</td>
</tr>
</table>

### ESR
<table>
<tr>
<td><b>Channels</b></td>
<td>esr-localtest, esr-cdntest, esr</td>
</tr>
<tr>
<td><b>Locales</b></td>
<td>ar, de, en-US, es-ES, fr, ja, ja-JP-mac, ko, pl, pt-PT, ru, tr, vi, zh-CN</td>
</tr>
<tr>
<td><b>Versions</b></td>
<td><= ESR 45 ⭢ ESR 52 ⭢ latest<br><= ESR 45 ⭢ ESR 52 (Windows XP/Vista only)<br>>= ESR 52 ⭢ latest</td>
</tr>
<tr>
<td><b>Platforms</b></td>
<td>Windows 10<br>Windows 7<br>Mac OS 10.13<br>Ubuntu 16.04 LTS<br>Windows XP/Vista (ESR <=52 only)</td>
</tr>
<tr>
<td><b>Tests</b></td>
<td>manual update<br>background update<br>Windows XP/Vista EOL</td>
</tr>
</table>

### Nightly
Updates for Nightly are not currently tested on a regular basis.

## Windows XP/Vista EOL
Firefox ESR 52 is the end of the line for users on Windows XP and Windows Vista.
* ESR <= 45 should update to ESR 52 and present the Windows XP/Vista EOL [KB article](https://support.mozilla.org/en-US/kb/end-support-windows-xp-and-vista)
* ESR 52 should not update further on Windows XP and Vista

## Whats New Page
Any given release may receive a Whats New Page as defined in a release-specific bugzilla report and must be tested for the following conditions. Builds/locales not specified must also be tested to ensure the What's New Page does not appear.

| Firefox Account | Build | Sync'd Mobile Device | Send-to Widget Support¹ | What's New Page² |
|-----------------|-------|----------------------|------------------------|-----------------|
| Signed Out | en-US | n/a | n/a | [Pocket signup page](https://user-images.githubusercontent.com/205591/44817612-dadc8b00-ab9a-11e8-9256-80174a3c640c.png) |
| Signed Out | localized | n/a | n/a | [Firefox Account signup page](https://user-images.githubusercontent.com/205591/44820933-fe5a0280-aba7-11e8-9bf5-e766df722c42.png) |
| Signed In | all | ✘ | ✘ | [QR code page](https://user-images.githubusercontent.com/205591/44810489-af4fa580-ab86-11e8-9ff5-bb7454231323.png) |
| Signed In | all | ✘ | ✔ | [Send To widget page](https://user-images.githubusercontent.com/205591/44810476-a232b680-ab86-11e8-82d3-05b059780332.png) |
| Signed In | all | ✔ | ✘ | [QR code page](https://user-images.githubusercontent.com/205591/44810489-af4fa580-ab86-11e8-9ff5-bb7454231323.png) |
| Signed In | all | ✔ | ✔ | [Send To widget page](https://user-images.githubusercontent.com/205591/44810476-a232b680-ab86-11e8-82d3-05b059780332.png) |

¹ *Send-to Widget support varies release to release as defined in [bedrock/settings/base.py](https://github.com/mozilla/bedrock/blob/master/bedrock/settings/base.py#L1214)*<br>
² *What's New Page support varies release to release as defined in a release-specific bug*

**Note**: Not all releases have a WNP, this may need to be subject to manual testing in the short term

## Reporting
Once update tests are completed a sign-off email is sent to the release sign-off team using one of these [templates](https://wiki.mozilla.org/QA/Ondemand_Update_Tests#Reporting).

For more information on the update testing sign-off workflow please see the [Build Updates Sign-off Flows](https://docs.google.com/document/d/1t1ttKtQWYveFv1tdNTrkonL4tr3wa67GiCUOw7Q5iks/edit) document.

## Functional Tests used for Manual Testing
* Media playback & support
* New Tab page / Activity Stream
* Plugin compatibility & support
* Crash reporting
* Session restore
* Printing
* Graphics compatibility & support
* Download manager
* Search
* Build installation & uninstallation
* Awesomebar & indicators
* Profile support & compatibility
* WebExtensions compatibility & support
* Content scroll, zoom & drag support
* Safe browsing
* Private browsing
* Geolocation
* In-browser PDF support
* Image compatibility & support
* Default & custom theme support
* File system interaction
* Data migration
* Privacy
* Bookmarks
* Browsing History
* Password manager & form autofill
* Toolbars & window controls

