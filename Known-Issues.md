These are elements within SignalCheck which do not work as well as they should, but the cause is out of our hands at the moment; Google or a device manufacturer needs to fix the issue. Some issues impact all users, some impact only certain Android versions, and some impact only certain devices.

### Android OS issues
Please help raise awareness of these bugs to Google and the developers that maintain the Android operating system by adding an upvote ("**+1**") to each of the following entries on the official Android Issue Tracker. This only requires a click of the <img src="https://user-images.githubusercontent.com/7396888/207666885-e4421708-4293-48f7-880b-5cb16a4e0917.png" width="36" alt="+1"> icon on the top right of each issue page. This will increase the visibility of the bug report, which increases the likelihood of a faster resolution.

[**Issue 253539094**](https://issuetracker.google.com/issues/253539094) causes improper 5G-NR bands to be reported to SignalCheck.
_The Android development team reported this was fixed in August 2023, but the problem continues to persist on nearly all devices. Please continue to upvote and provide feedback on the issue tracker in an attempt to get it investigated further._

[**Issue 198678685**](https://issuetracker.google.com/issues/198678685) prevents SignalCheck from obtaining 5G-NR bandwidth information.

[**Issue 188565322**](https://issuetracker.google.com/issues/188565322) limits carrier aggregation information available to SignalCheck.

[**Issue 175741235**](https://issuetracker.google.com/issues/175741235) limits mobile cell information available to SignalCheck.

[**Issue 244063666**](https://issuetracker.google.com/issues/244063666) breaks several of the SignalCheck status bar icons on Android 13+, including the popular "Network Type and Signal Strength" icon. _The Android development team reported this was fixed in October 2024, and it was confirmed to be included in the public March 2025 Android update. As devices receive updates that include this update, the issue will resolve itself._

### Manufacturer-specific issues

Users on some **OnePlus** devices and other users with **third-party launchers** including some versions of **Nova Launcher** report that the SignalCheck notification icon(s) remain white even when a light background color is present on the status bar on some OS versions. This is controlled by the launcher and will need to be fixed by OnePlus or the launcher developer(s). The SignalCheck icons are designed in accordance with Android developer guidelines.

Most, if not all, **Huawei** devices do not report signal information to the Android OS, therefore SignalCheck (and other similar apps) cannot obtain any useful data. Please feel free to submit diagnostic reports from within the app (_Help_ > _Send Diagnostics_); perhaps some valid data may appear in future device updates.